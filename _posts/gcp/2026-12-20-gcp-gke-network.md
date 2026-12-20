---
title: "[GCP GKE 03] Kubernetes 네트워크"
date: 2026-12-20 11:08:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "service", "ingress", "neg", "load balancer"]
---

## 1. Service — Pod에 접근하는 방법

Pod는 언제든 삭제되거나 교체될 수 있으니 IP가 그대로 유지된다는 보장이 없다.
Service는 이런 Pod들을 Label로 골라 묶고, 바뀌지 않는 접근 지점을 제공하는 리소스다.

본격적으로 들어가기 전에 실무 구성도를 한 장 보고 가자. 이 장의 나머지는 이 그림의 각 부분을 하나씩 따라가는 내용이다.

![GKE 서비스 구성도(실무 기준): 사내 시스템 → 사내 DNS → 내부 HTTPS L7 LB(gce-internal Ingress) → NEG → ClusterIP Service → Deployment의 Pod, 그리고 BackendConfig·HPA·Node Pool과 Service 타입 요약](/assets/img/posts/gcp-gke-deployment-and-service/M84-20261220T023032.jpg)

Service의 기본 동작은 단순하다. Label Selector로 Pod를 찾아 연결하고, 일반적으로 준비 상태(Ready)인 Pod에만 트래픽을 보낸다.

![Service board-api가 변하지 않는 서비스 이름과 ClusterIP를 제공하고, app=board-api Label을 가진 Pod 1·2·3과 연결](/assets/img/posts/gcp-gke-deployment-and-service/M84-20261218T063554.png)

### 1.1 Service가 필요한 이유

Pod는 재시작, 장애, 배포 등으로 IP가 계속 바뀐다. Service가 있으면 Pod IP가 바뀌어도 같은 주소로 접근할 수 있다.
Service는 `selector`로 대상 Pod를 고르고, 여러 Pod로 트래픽을 나눠 보낸다. 그리고 Service 타입에 따라 클러스터 내부에서만 접근할지, 외부에서도 접근할지가 정해진다.

```text
클라이언트
    │
    ▼
Service (고정된 접근 주소)
    │
    ├── Pod 1 → Spring Boot
    ├── Pod 2 → Spring Boot
    └── Pod 3 → Spring Boot
```

Deployment가 Pod를 만들고 유지한다면, Service는 그 Pod까지 가는 네트워크 경로를 만든다고 보면 된다.

### 1.2 Service 타입 세 가지

| 유형 | 접근 범위 | 사용 목적 |
|---|---|---|
| ClusterIP | 클러스터 내부 | 서비스 간 내부 통신 |
| NodePort | Node IP + 지정 포트 | 노드 포트를 통한 접근 |
| LoadBalancer | 클라우드 LB를 통해 접근 | 외부 또는 내부 LB 구성 |

## 2. ClusterIP

ClusterIP는 클러스터 내부에서 Pod끼리 통신할 때 쓰는 기본 Service 타입이다.

ClusterIP Service를 만들면 클러스터 안에서만 쓰는 가상 IP가 하나 생기고, Kubernetes DNS를 통해 Service 이름으로도 접근할 수 있다.
Pod가 다시 만들어져 IP가 바뀌어도 Service 주소는 그대로다.
반대로 클러스터 바깥의 일반 클라이언트는 ClusterIP로 직접 들어올 수 없다. 외부나 사내망에서 접근시키려면 Ingress 같은 별도의 진입점을 둬야 한다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: board-api-service
  namespace: board
  annotations:
    cloud.google.com/neg: '{"ingress": true}'
    cloud.google.com/backend-config: '{"default": "board-api-backend-config"}'
spec:
  type: ClusterIP
  selector:
    app: board-api
  ports:
    - name: http-port
      protocol: TCP
      port: 80
      targetPort: 8092
```

`port: 80`은 Service가 열어 두는 포트이고, `targetPort: 8092`는 Pod 안에서 Spring Boot가 실제로 듣고 있는 포트다.
annotation 두 줄은 뒤에서 볼 Ingress + NEG 구성을 위한 설정인데, 일단은 "LB가 Pod로 바로 붙을 수 있게 해 준다" 정도로만 알고 넘어가자.

클러스터 안에서는 이 Service를 다음 주소로 호출할 수 있다.

```text
http://board-api-service.board.svc.cluster.local:80
```

예를 들어 같은 GKE 클러스터에 있는 order-api가 board-api를 호출한다면 흐름은 이렇게 된다.

```text
order-api Pod
    ↓
board-api-service:80
    ↓
board-api Pod:8092
```

> Namespace는 리소스 이름을 구분하는 논리적인 공간일 뿐, 기본적으로 통신을 막아 주지 않는다. Pod 간 접근을 제한하려면 NetworkPolicy 같은 별도 정책이 필요하다.
{: .prompt-tip }

## 3. LoadBalancer

LoadBalancer 타입은 클라우드 로드밸런서를 만들어서 Service를 외부나 내부 네트워크에 노출한다.
GKE에서 `type: LoadBalancer`를 쓰면 보통 L4 Network Load Balancer가 생긴다.

L4는 TCP/UDP 같은 전송 계층 정보만 보고 트래픽을 나눈다. HTTP 도메인이나 URL 경로를 보고 라우팅하지는 않는다.
내부 IP로도, 외부 IP로도 서비스를 열 수 있고 헬스체크도 지원한다.
일반적인 패스스루 L4 구성에서는 LB가 TLS를 풀어 주지 않기 때문에, HTTPS가 필요하면 애플리케이션이나 별도 프록시가 처리해야 한다.

사내망에서만 접근하는 내부 LB는 annotation 하나로 만들 수 있다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: board-api-internal-lb
  namespace: board
  annotations:
    networking.gke.io/load-balancer-type: "Internal"
spec:
  type: LoadBalancer
  selector:
    app: board-api
  ports:
    - port: 80
      targetPort: 8092
      protocol: TCP
```

```text
사내 시스템
    ↓
내부 L4 Load Balancer IP
    ↓
Kubernetes Service 백엔드 처리
    ↓
board-api Pod:8092
```

HTTP Host나 경로를 볼 필요 없는 TCP/UDP 서비스, 애플리케이션이 TLS를 직접 처리하는 구성 같은 경우에 어울린다.
참고로 로드밸런서를 쓰려고 꼭 LoadBalancer Service를 만들어야 하는 것은 아니다. Ingress나 Gateway를 이용하면 L7 로드밸런서를 따로 구성할 수 있다.

## 4. NodePort

NodePort는 GKE Node(VM)의 IP와 지정한 포트로 Pod에 접근하게 해 주는 타입이다.
클러스터의 모든 Node에 같은 포트가 열리고, 포트 범위는 기본적으로 `30000~32767`이다.

```yaml
spec:
  type: NodePort
  selector:
    app: board-api
  ports:
    - port: 80
      targetPort: 8092
      nodePort: 30092
```

```text
클라이언트
    ↓
Node IP:30092
    ↓
Service
    ↓
board-api Pod:8092
```

Node IP까지 가는 네트워크 경로와 방화벽 허용이 따로 필요하다.
요즘 GKE에서는 LB가 Pod를 직접 백엔드로 붙이는 NEG와 Ingress를 많이 쓰기 때문에 NodePort를 직접 쓸 일은 드물다.

## 5. 실무에서 많이 쓰는 GKE 서비스 구성

Spring Boot처럼 HTTP/HTTPS API를 운영한다면, 앞에서 본 구성도처럼 Ingress(L7 LB) + NEG + ClusterIP Service 조합을 기본으로 생각해 볼 수 있다.
이때 NEG(Network Endpoint Group)는 Pod의 `IP:Port`를 LB 백엔드로 직접 등록해 주는 역할을 한다. 그래서 트래픽이 Node를 한 번 더 거치지 않고 LB에서 Pod로 바로 간다(Container-native Load Balancing).

### 5.1 사내망 전용 서비스

사내에서만 쓰는 API라면 ClusterIP Service에 Internal Ingress(`gce-internal`)와 NEG를 붙인다.

```text
사내 시스템
    ↓
사내 DNS
    ↓
Internal HTTPS L7 Load Balancer
    ↓
NEG
    ↓
Spring Boot Pod
```

| 구성 | 역할 |
|---|---|
| ClusterIP Service | Pod 선택 및 클러스터 내부 주소 제공 |
| Ingress (`gce-internal`) | 내부 HTTPS L7 로드밸런서 구성 |
| NEG | Pod IP:Port를 LB 백엔드로 등록 |
| BackendConfig | LB 헬스체크·타임아웃 등 설정 |
| DNS | 서비스 도메인을 내부 LB IP로 연결 |

물론 사내망에서 접근하려면 GCP VPC와 사내망 사이의 네트워크 경로, 라우팅, 접근 제어가 먼저 갖춰져 있어야 한다.

### 5.2 인터넷에 공개하는 서비스

외부에 여는 서비스라면 External Ingress(`gce`)를 쓰고, 그 앞단에 Cloud Armor를 붙이는 구성을 많이 쓴다.

```text
인터넷 사용자
    ↓
공인 DNS
    ↓
External HTTPS L7 Load Balancer
    │
    ├── HTTPS 인증서
    ├── Cloud Armor 보안 정책
    └── 도메인/URL 라우팅
    ↓
NEG
    ↓
Spring Boot Pod
```

외부 서비스는 신경 쓸 것이 더 많다. HTTPS 인증서 관리, Cloud Armor를 통한 WAF와 접근 제어, 애플리케이션 인증·인가, 관리용 URL 보호, 로깅·모니터링, 필요하면 Rate Limiting까지 챙겨야 한다.
Cloud Armor가 기술적으로 필수는 아니지만, 인터넷에 공개하는 서비스라면 적용하는 편이 좋다.

### 5.3 L4와 L7, 무엇을 고를까

| 구분 | L4 (Service LoadBalancer) | L7 (Ingress / Gateway) |
|---|---|---|
| 주요 처리 | TCP/UDP 연결 | HTTP/HTTPS 요청 |
| Host 기반 라우팅 | X | O |
| URL 경로 라우팅 | X | O |
| LB에서 HTTPS 종료 | 일반적인 패스스루 구성은 X | O |
| 내부 서비스 구성 | 가능 | 가능 |
| 외부 서비스 구성 | 가능 | 가능 |
| 대표 용도 | TCP/UDP 서비스 | REST API, 웹 서비스 |

HTTP/HTTPS API라면 L7을 먼저 검토하고, TCP/UDP 중심 서비스라면 L4를 검토하면 된다.

## 6. 예시로 보는 사내 API 구성

마지막으로 지금까지 나온 내용을 사내망 전용 API 하나에 대입해 보자. 이름과 IP는 모두 예시 값이다.

| 항목 | 구성 |
|---|---|
| GKE 모드 | Standard |
| Deployment | `board-api-deployment` |
| HPA | 최소 4개 ~ 최대 6개, CPU 목표 60% |
| Service | `board-api-service` (ClusterIP, `80` → `8092`) |
| Ingress | `gce-internal` (내부 HTTPS L7 LB) |
| 백엔드 방식 | NEG (Container-native Load Balancing) |
| BackendConfig | `board-api-backend-config` (헬스체크·타임아웃) |
| DNS | `board-api.internal.example.com` → 내부 LB IP |

이 서비스로 들어오는 길은 두 가지다.

사내 시스템에서 호출할 때는 사내 DNS가 도메인을 내부 LB IP로 바꿔 주고, LB가 NEG를 통해 Pod로 바로 요청을 보낸다.

```text
board-api.internal.example.com
    ↓
Internal HTTPS L7 LB
    ↓
NEG
    ↓
board-api Pod:8092
```

같은 클러스터 안의 다른 Pod에서 호출할 때는 LB를 거칠 필요가 없다. Kubernetes DNS로 Service 이름을 찾아 ClusterIP로 호출하면 된다.

```text
order-api Pod
    ↓
board-api-service.board.svc.cluster.local:80
    ↓
ClusterIP Service
    ↓
board-api Pod:8092
```

같은 Pod를 두고도 밖에서 들어올 때는 Ingress와 NEG를, 안에서 부를 때는 ClusterIP를 쓴다.
NEG를 쓰는 외부 경로에서는 실제 데이터 트래픽이 Service의 ClusterIP를 거치지 않는다는 점도 기억해 두면 좋다. Service는 대상 Pod를 고르는 기준과 Ingress 백엔드 정의 역할을 하고, 패킷은 LB에서 Pod로 바로 간다.

---

### GCP GKE 시리즈

1. [GKE 구조와 클러스터 구성](/posts/gcp-gke-kubernetes-basics/)
2. [Kubernetes 배포](/posts/gcp-gke-deployment/)
3. [Kubernetes 네트워크](/posts/gcp-gke-network/)
4. [무중단 배포](/posts/gcp-gke-zero-downtime-deploy/)
5. [자원과 자동 확장](/posts/gcp-gke-resources-autoscaling/)
6. [설정과 인증](/posts/gcp-gke-config-and-auth/)
7. [보안과 접근 제어](/posts/gcp-gke-security/)
8. [장애 대응 및 운영](/posts/gcp-gke-operations/)
9. [배치와 스토리지](/posts/gcp-gke-batch-and-storage/)
10. [Terraform + GKE 실무 프로젝트](/posts/gcp-gke-terraform-project/)
