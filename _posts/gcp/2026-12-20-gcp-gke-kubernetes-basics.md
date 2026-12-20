---
title: "[GCP GKE 1] GKE와 Kubernetes 시작 — 핵심 구조와 Deployment"
date: 2026-12-20 11:30:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "deployment", "pod", "autopilot", "ace"]
media_subpath: /assets/img/posts/gcp-gke-kubernetes-basics/
---

> GCP GKE 노트 1편. Compute Engine 다음으로 GKE를 공부하면서 정리한 내용이다.
{: .prompt-info }

## 1. GKE와 Kubernetes는 무엇인가?

Kubernetes(k8s)는 컨테이너를 배포하고, 실행 상태를 유지하고, 확장해 주는 오케스트레이션 플랫폼이다.
GKE는 이 Kubernetes 클러스터를 Google Cloud가 대신 구축하고 운영해 주는 서비스다.

Spring Boot 애플리케이션을 띄운다고 생각하고 지난번에 본 Compute Engine과 나란히 놓아 보면 차이가 잘 보인다.

| 구분 | Compute Engine | GKE |
|---|---|---|
| 배포 대상 | VM에 JAR 또는 컨테이너 | 컨테이너 이미지 |
| 서버 관리 | 직접 VM 관리 | Kubernetes와 GKE가 관리 |
| 장애 복구 | VM 재시작, MIG 등 | Pod 재생성 등 |
| 확장 | VM 수 증가 | Pod 수 및 Node 수 증가 |
| 대표 사용 | 개별 서버·전용 환경 | 컨테이너 기반 서비스 |

여기서 놓치기 쉬운 점이 있다. GKE도 결국 어딘가에서 돌아가야 하니 컴퓨팅 자원이 필요하다.
Standard 모드에서는 Node가 바로 Compute Engine VM이고, Autopilot 모드에서는 이 워커 인프라를 Google이 관리한다.

## 2. Kubernetes 핵심 구조

![GKE Cluster 안에 Google이 운영하는 Control Plane이 있고, 그 아래 Node 1·Node 2에서 각각 Spring Boot 컨테이너를 담은 Pod가 실행되는 구조](M84-20261218T052818.png)

그림을 위에서부터 읽으면 된다.
클러스터(Cluster)는 Kubernetes가 관리하는 전체 환경이고, 그 안에서 Control Plane이 배포·스케줄링·상태 관리를 맡는 두뇌 역할을 한다.
실제 컨테이너는 Node라는 서버 위에서 실행되는데, 이때 Kubernetes가 다루는 최소 배포 단위가 Pod다.
그리고 Pod를 원하는 개수만큼 유지하고 업데이트하는 것이 Deployment다.

정리하면 Node는 서버(VM)이고, Pod는 그 서버 위에서 돌아가는 컨테이너의 단위다.
Pod 하나에 컨테이너를 여러 개 넣을 수도 있지만, Spring Boot 앱은 보통 컨테이너 하나를 담은 Pod로 배포한다.

## 3. Deployment는 왜 필요한가?

Deployment는 애플리케이션을 어떤 상태로 실행할지 선언하고 관리하는 리소스다.
`deployment.yml`에 Pod 개수, 컨테이너 이미지, 실행 설정 같은 것을 적어 두면 Kubernetes가 그 상태를 계속 유지해 준다.

예를 들어 board-api라는 Spring Boot 애플리케이션을 3개 띄우고 싶다면 "board-api를 3개 실행해라"라고 선언만 하면 된다.
그러면 Deployment가 관리하는 ReplicaSet이 Pod 3개를 유지한다.

![Deployment replicas: 3으로 Pod 1·2·3이 Spring Boot를 실행하고, Pod 하나가 사라지면 새 Pod를 생성](M84-20261218T053033.png)

여기서 중요한 개념이 Desired State(원하는 상태)다.
Kubernetes는 현재 상태와 원하는 상태를 계속 비교하다가 차이가 생기면 그 차이를 메우려고 한다. Pod 하나가 죽으면 새로 만드는 식이다.
Compute Engine에서 MIG가 VM 개수를 유지했던 것처럼, Deployment는 Pod 개수를 유지한다고 생각하면 이해가 쉽다.

### 3.1 Deployment가 해 주는 일

Deployment는 ReplicaSet을 통해 지정한 개수의 Pod를 만들고 유지한다.
Pod가 삭제되거나 사라지면 새 Pod를 만들어 스스로 복구(Self-healing)하고, `replicas` 값만 바꾸면 Pod 개수가 늘거나 줄어든다.

배포할 때도 역할이 크다. 새 버전을 올릴 때 Pod를 조금씩 교체하는 롤링 업데이트로 서비스 중단을 줄이고, 문제가 생기면 이전 버전으로 롤백할 수 있다.
결국 이 모든 동작은 "선언한 상태와 현재 상태를 맞춘다"는 하나의 원리에서 나온다.

### 3.2 Deployment YAML에서 자주 보는 설정

실무 Deployment에서 자주 보는 설정을 예시 값과 함께 정리했다.

| YAML 설정 | 역할 | 예시 값 |
|---|---|---|
| `apiVersion` | Kubernetes API 버전 | `apps/v1` |
| `kind` | 리소스 종류 | `Deployment` |
| `metadata.name` | Deployment 이름 | `board-api-deployment` |
| `metadata.namespace` | 배포할 Namespace | `board` |
| `spec.replicas` | 유지할 Pod 개수 | 생략 (HPA가 관리) |
| `spec.selector.matchLabels` | 관리할 Pod 식별 | `app: board-api` |
| `spec.template` | 생성할 Pod의 명세 | Pod 설정 |
| `spec.strategy` | 배포 업데이트 방식 | `RollingUpdate` |
| `spec.revisionHistoryLimit` | 롤백용으로 보관할 이전 ReplicaSet 수 | `5` |
| `spec.progressDeadlineSeconds` | 배포 진행 제한 시간 | `300`초 |

`replicas`를 생략한 이유는 HPA(Horizontal Pod Autoscaler)가 부하에 따라 Pod 수를 조절하기 때문이다.
HPA를 쓰는데 `replicas`까지 적어 두면 배포할 때마다 HPA가 맞춰 둔 값이 덮어써질 수 있다.

## 4. GKE Autopilot vs Standard

GKE 클러스터는 두 가지 모드로 만들 수 있다.

| 구분 | Autopilot | Standard |
|---|---|---|
| Control Plane | Google 관리 | Google 관리 |
| Node 관리 | Google 관리 | 사용자가 Node Pool 구성·관리 |
| Node 확장 | GKE가 자동 관리 | Cluster Autoscaler 등 설정 |
| VM 사양 제어 | 워크로드 요구사항 중심 | Machine Type 직접 설정 가능 |
| 적합한 상황 | 인프라 관리 최소화 | 세부 인프라 제어 필요 |

Control Plane은 어느 쪽이든 Google이 관리하고, 차이는 Node를 누가 관리하느냐에 있다.
Google은 특별히 인프라를 세밀하게 제어해야 하는 이유가 없다면 Autopilot을 권장한다. 요즘은 Standard 클러스터에서도 일부 워크로드를 Autopilot 방식으로 실행할 수 있다.

## 5. 실제 애플리케이션 배포 흐름

Spring Boot 프로젝트가 GKE에서 실행되기까지의 흐름은 다음과 같다.

```text
Spring Boot 소스
    ↓
JAR 빌드
    ↓
Dockerfile
    ↓
컨테이너 이미지 빌드
    ↓
Artifact Registry에 Push
    ↓
GKE Deployment
    ↓
Pod에서 컨테이너 실행
    ↓
Service로 접근
```

Compute Engine에서는 VM에 JAR를 올려 실행하기도 했지만, GKE에는 JAR를 직접 넘기지 않는다.
JAR를 담은 컨테이너 이미지를 만들어 레지스트리에 올리고, Deployment가 그 이미지를 가져다 Pod로 실행한다.

이 흐름을 `deployment.yml`로 쓰면 다음과 같다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: board-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: board-api
  template:
    metadata:
      labels:
        app: board-api
    spec:
      containers:
        - name: board-api
          image: us-central1-docker.pkg.dev/PROJECT_ID/REPOSITORY/board-api:v1
          ports:
            - containerPort: 8080
```

이미지 주소는 예시이고, 실제로 배포하려면 Artifact Registry 저장소와 이미지가 먼저 준비되어 있어야 한다.
이렇게 Deployment가 Pod를 실행하고 유지하면, 그 Pod들에 안정적으로 접근하는 길은 Service가 열어 준다. Service는 다음 편에서 자세히 다룬다.

## 6. IAM과 GKE 연결

앞에서 배운 Service Account 개념은 GKE에서도 그대로 쓰인다.

예를 들어 Pod에서 돌아가는 Java 애플리케이션이 Cloud Storage에 접근해야 한다고 하자.
예전처럼 서비스 계정 JSON 키를 컨테이너에 넣을 수도 있지만, 키가 유출될 위험이 있고 관리도 번거롭다.
이럴 때 Workload Identity Federation for GKE를 쓰면 Pod의 워크로드 신원에 필요한 IAM 권한을 부여하는 것만으로 Google Cloud API에 접근할 수 있다. 장기 키를 컨테이너에 넣을 필요가 없어진다.

---

다음 편에서는 이렇게 배포한 애플리케이션이 사용자 요청을 받기까지, ReplicaSet과 Service를 중심으로 배포와 네트워크 흐름을 따라가 본다.

### GCP GKE 시리즈

1. **GKE와 Kubernetes 시작 — 핵심 구조와 Deployment** ← 지금 글
2. [Kubernetes 배포와 네트워크 — ReplicaSet·Deployment·Service](/posts/gcp-gke-deployment-and-service/)
