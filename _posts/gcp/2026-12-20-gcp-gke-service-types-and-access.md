---
title: "[GCP GKE 2] Service — ClusterIP·LoadBalancer·Ingress와 접근 범위"
date: 2026-12-20 10:40:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "service", "clusterip", "load balancer", "ingress", "ace"]
mermaid: true
---

> Google Cloud **Associate Cloud Engineer(ACE)** 준비하면서 정리한 GKE 노트 2편이다.
> 2편에서는 Service가 무엇인지, 타입별로 어디까지 접근할 수 있는지, 외부에는 어떻게 여는지 정리한다.
{: .prompt-info }

## 1. Service란?

[1편](/posts/gcp-gke-pod-basics/)에서 본 것처럼 Pod는 일회용이라 IP가 계속 바뀐다. 그래서 Pod에 직접 접속하지 않고 **Service**를 둔다.

**Service**는 여러 Pod를 하나의 논리적인 서비스로 묶고, **고정된 IP·DNS 이름·포트**로 접근하게 해 주는 네트워크 리소스다.

여기에 두 가지를 더 기억해 두면 된다.

1. **Pod를 묶는 기준은 라벨이다.** `app: board` 같은 라벨 셀렉터로 Pod를 고른다. Pod가 죽고 새로 떠도 라벨이 같으면 자동으로 다시 묶인다.
2. **요청을 나눠 준다.** 묶인 Pod들에 요청을 고르게 보낸다(로드밸런싱).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: board-service      # DNS 이름: board-service
spec:
  selector:
    app: board             # 이 라벨이 붙은 Pod들을 묶음
  ports:
    - port: 80             # Service가 받는 포트
      targetPort: 8080     # Pod(Spring Boot)가 받는 포트
```

## 2. Service 타입

| 타입 | 접근 범위 | 특징 |
|---|---|---|
| ClusterIP (기본값) | 같은 클러스터 안의 Pod | 가장 좁게 연다 |
| NodePort | 모든 노드의 같은 포트(30000~32767) | 실무에서는 잘 쓰지 않는다 |
| LoadBalancer (내부용) | 같은 VPC와 그 VPC에 연결된 네트워크 | `networking.gke.io/load-balancer-type: "Internal"` 어노테이션 |
| LoadBalancer (외부용) | 인터넷 | 공인 IP가 생긴다 |

**Ingress**는 Service 타입이 아니라 Service **앞에 놓이는 별도 리소스**다. URL 경로나 도메인에 따라 HTTP 요청을 여러 Service로 나눈다. GKE에서는 Ingress를 만들면 Application Load Balancer가 만들어진다.

## 3. ClusterIP의 접근 범위 — 프로젝트가 아니라 클러스터

ClusterIP는 **그 클러스터 하나** 안에서만 접근할 수 있다. 같은 프로젝트여도 아래에서는 접근할 수 없다.

- 같은 프로젝트의 다른 GKE 클러스터
- 같은 VPC에 있는 VM(Compute Engine)
- Cloud Run 같은 다른 서비스
- 사내 서버(온프레미스)

ClusterIP도 클러스터의 VPC에서 받은 IP이긴 하다. 하지만 그 IP로 온 요청을 처리하는 것은 클러스터 노드뿐이라, 클러스터 밖에서 보내면 닿지 않는다.

같은 클러스터 안이라면 네임스페이스가 달라도 `서비스명.네임스페이스` 형식으로 부를 수 있다.

> 네트워크로 어디까지 닿는지는 **프로젝트가 아니라 VPC**가 정한다. 프로젝트는 리소스·결제·권한(IAM)을 묶는 단위다.
> 프로젝트가 달라도 Shared VPC로 같은 VPC를 쓰면 내부 LB에 접근할 수 있고, 같은 프로젝트여도 VPC가 다르면 피어링이나 VPN으로 연결해야 한다.
{: .prompt-warning }

## 4. 외부(웹)에서 접근하려면

ClusterIP뿐이면 사용자가 `https://클러스터IP:8092/...`로 요청해도 닿지 않는다. Service 앞에 출입구를 하나 달아야 한다.

### 4.1 Ingress — 웹 서비스를 열 때 가장 많이 쓰는 방식

```mermaid
flowchart LR
  U["사용자 브라우저<br/>https://board.example.com/posts"] --> L["외부 로드밸런서<br/>Ingress가 생성 · 공인 IP · HTTPS 인증서"]
  L --> S["Service<br/>ClusterIP"]
  S --> P["Pod<br/>Spring Boot :8080"]
```

- Ingress 컨트롤러가 로드밸런서를 대신 만들어 준다. 가상 IP, 포워딩 규칙, 헬스 체크, 방화벽 규칙까지 포함한다.
- HTTPS 인증서는 로드밸런서에 붙이고, 도메인·경로에 따라 요청을 여러 Service로 나눈다.
- 뒤의 Service는 ClusterIP로 둬도 된다. VPC-native 클러스터에서는 로드밸런서가 Pod로 직접 트래픽을 보내는 **컨테이너 네이티브 로드밸런싱**(NEG)을 쓰기 때문이다. Shared VPC 같은 일부 환경에서는 Service에 NEG 어노테이션을 직접 붙여야 한다.

### 4.2 LoadBalancer Service (외부용)

- 리전 단위의 외부 **패스스루** 네트워크 로드밸런서가 만들어지고, 공인 IP로 바로 접근한다. (`http://공인IP:8092/...`)
- 패스스루 방식이라 로드밸런서가 HTTPS를 처리하지 않는다. 인증서는 앱이 직접 처리해야 한다.

### 4.3 실무에서 보이는 모습

사용자는 보통 `https://도메인/경로`로 들어온다. URL에 8092 같은 포트 번호는 보이지 않는다. 로드밸런서가 443(HTTPS)으로 요청을 받아서 안쪽 Service 포트로 넘긴다.

## 5. 처음부터 전부 LoadBalancer로 만들면 안 될까?

사내 DNS로 클러스터 밖에서 불러야 하는 서비스라면 처음부터 **내부 LoadBalancer**로 만드는 것이 맞다.

그리고 LoadBalancer는 ClusterIP를 대신하는 것이 아니라 **ClusterIP 위에 덧붙는 구조**다. LoadBalancer Service도 ClusterIP를 함께 가지기 때문에, 클러스터 안에서는 여전히 서비스 이름으로 부를 수 있다.

그래도 모든 서비스를 LB로 만들지 않는 이유가 있다.

| 이유 | 설명 |
|---|---|
| 비용 | LoadBalancer Service마다 Google Cloud 로드밸런서가 하나씩 생기고, 각각 요금이 붙는다. |
| 노출 범위 | Redis, 내부 배치처럼 클러스터 안에서만 쓰는 서비스까지 사내망 전체에 열 필요는 없다. 적게 열수록 안전하다. |
| IP·할당량 | 내부 LB 하나마다 VPC 서브넷 IP 하나와 할당량(quota)을 하나씩 쓴다. |

HTTP API가 여러 개라면 서비스마다 LB를 만들지 않고, **내부 Application Load Balancer용 Ingress(또는 Gateway) 하나**로 묶는다. 사내 DNS의 여러 도메인이 같은 내부 LB IP 하나를 가리키고, LB가 도메인 이름을 보고 해당 Service로 보낸다.

```mermaid
flowchart LR
  D1["api-a.사내도메인"] --> L["내부 LB 1개<br/>Ingress"]
  D2["api-b.사내도메인"] --> L
  D3["api-c.사내도메인"] --> L
  L --> SA["Service A"] --> PA["Pod"]
  L --> SB["Service B"] --> PB["Pod"]
  L --> SC["Service C"] --> PC["Pod"]
```

> **고르는 기준**
> - 클러스터 안에서만 쓴다 → ClusterIP
> - 사내망에서 불러야 한다 → 내부 LoadBalancer. 서비스가 많으면 내부 Ingress나 Gateway 하나로 묶는다
> - 인터넷에 공개한다 → 외부 Ingress
{: .prompt-tip }

## 6. 로컬에서 ClusterIP 서비스 테스트하기

내 PC에서 ClusterIP 서비스를 잠깐 확인할 때는 port-forward를 쓴다.

```bash
kubectl port-forward svc/board-service 8080:80
# 이제 http://localhost:8080 으로 접속한다
```

## 7. ACE 시험 포인트

- 외부 HTTPS, 경로별 라우팅, 인증서가 필요하다 → **Ingress**
- TCP 연결을 그대로 공인 IP로 열면 된다 → **LoadBalancer Service**
- 같은 VPC의 VM이나 온프레미스에서 내부 IP로 호출해야 한다 → **내부 LoadBalancer** (`networking.gke.io/load-balancer-type: "Internal"`)
- 클러스터 안의 서비스끼리만 통신한다 → **ClusterIP**

> **한 줄 요약**: Service는 라벨로 고른 Pod들에 고정 IP·DNS 이름·포트를 주고 요청을 나누는 네트워크 리소스다. 타입에 따라 클러스터 안 → VPC → 인터넷으로 접근 범위가 넓어진다.
{: .prompt-info }

---

### GCP GKE 시리즈

1. [Pod — 쿠버네티스가 실행하는 가장 작은 단위](/posts/gcp-gke-pod-basics/)
2. **Service — ClusterIP·LoadBalancer·Ingress와 접근 범위** ← 지금 글
