---
title: "[GCP GKE 02] Kubernetes 배포"
date: 2026-12-20 11:04:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "deployment", "replicaset", "rolling update"]
---

## 1. 전체 구조

![사용자 요청 → Service → Deployment(ReplicaSet) → Pod](/assets/img/posts/gcp-gke-deployment-and-service/M84-20261218T061828.png)

| 구성 요소 | 역할 |
|---|---|
| Pod | 실제 컨테이너 실행 단위 |
| ReplicaSet | 지정한 수의 Pod 유지 |
| Deployment | ReplicaSet을 관리하며 배포·업데이트 수행 |
| Service | Pod들을 묶어 안정적인 네트워크 접근 제공 (03편에서 다룬다) |

Deployment를 만들면 Kubernetes가 ReplicaSet을 자동으로 만들고, ReplicaSet이 Pod를 관리한다.

## 2. Pod — 애플리케이션이 실제로 실행되는 곳

```text
Spring Boot 프로젝트
  ↓
Gradle / Maven Build
  ↓
board.jar
  ↓
Docker Image 생성
  ↓
Artifact Registry Push
  ↓
GKE Pod
  └── Container
       └── java -jar board.jar
```

Pod는 컨테이너를 하나 이상 실행하는 Kubernetes의 최소 배포 단위다.

```text
Pod: board-api-abc123
 ├── IP: 10.20.1.5
 └── Container
      └── Spring Boot :8080
```

Pod에도 IP가 붙지만, Pod가 다시 만들어지면 IP가 바뀔 수 있다. 그래서 Pod IP를 저장해 두고 직접 호출하면 안 되고, 이 문제를 Service가 풀어 준다.

## 3. ReplicaSet — Pod 개수를 유지한다

`replicas: 3`이라고 원하는 상태를 선언하면 ReplicaSet이 Pod 수를 3개로 맞추려고 한다.

![Pod 2가 삭제되자 ReplicaSet이 새 Pod 2를 생성](/assets/img/posts/gcp-gke-deployment-and-service/M84-20261218T062527.png)

다만 Pod를 만들려고 시도하는 것과 실제로 정상 실행되는 것은 다른 문제다. Node 자원이 부족하거나 이미지 경로가 잘못되어 있으면 Pod가 뜨지 못할 수도 있다.

| ReplicaSet | Deployment |
|---|---|
| Pod 개수 유지 | ReplicaSet 관리 |
| 원하는 Replica 수 관리 | 버전 업데이트·롤백 지원 |
| 직접 생성할 수도 있음 | 일반적인 애플리케이션 배포에 권장 |

ReplicaSet을 직접 만들 일은 거의 없다. Deployment를 작성하면 ReplicaSet과 Pod는 Kubernetes가 알아서 관리한다.

## 4. Deployment — 원하는 상태를 선언한다

Deployment는 애플리케이션을 어떤 상태로 실행할지 선언하고 관리하는 리소스다.
Pod 개수, 컨테이너 이미지, 실행 설정을 적어 두면 Kubernetes가 그 상태를 계속 유지해 준다.

![Deployment replicas: 3, Pod 하나가 사라지면 새 Pod 생성](/assets/img/posts/gcp-gke-kubernetes-basics/M84-20261218T053033.png)

핵심은 Desired State(원하는 상태)다. Kubernetes는 현재 상태와 원하는 상태를 계속 비교하다가 차이가 생기면 메우려고 한다.
Compute Engine에서 MIG가 VM 개수를 유지했던 것처럼, Deployment는 Pod 개수를 유지한다.

Deployment는 ReplicaSet을 통해 Pod를 만들고 유지하고, Pod가 사라지면 새로 만들어 스스로 복구(Self-healing)한다. `replicas` 값만 바꾸면 Pod 개수가 늘거나 줄고, 새 버전을 올릴 때는 롤링 업데이트로, 문제가 생기면 롤백으로 대응한다.

```yaml
apiVersion: apps/v1
kind: Deployment            # Deployment 리소스 생성
metadata:
  name: board-api           # Deployment 이름
spec:
  replicas: 3               # Pod 3개 유지
  selector:
    matchLabels:            # 관리할 Pod를 식별하는 기준
      app: board-api
  template:                 # Pod 생성 설계도
    metadata:
      labels:
        app: board-api
    spec:
      containers:
        - name: board-api
          image: us-central1-docker.pkg.dev/PROJECT_ID/REPO/board-api:v1
          ports:
            - containerPort: 8080
```

`selector`와 `labels`는 서로 맞아야 한다. 그래야 Deployment가 그 Pod를 자기 것으로 인식한다.

### 실무 Deployment에서 자주 보는 설정

| YAML 설정 | 역할 | 예시 값 |
|---|---|---|
| `metadata.namespace` | 배포할 Namespace | `board` |
| `spec.replicas` | 유지할 Pod 개수 | 생략 (HPA가 관리) |
| `spec.strategy` | 배포 업데이트 방식 | `RollingUpdate` |
| `spec.revisionHistoryLimit` | 롤백용으로 보관할 이전 ReplicaSet 수 | `5` |
| `spec.progressDeadlineSeconds` | 배포 진행 제한 시간 | `300`초 |

HPA를 쓰면서 `replicas`까지 적어 두면 배포할 때마다 HPA가 맞춰 둔 값이 덮어써질 수 있어서 생략한다.

## 5. Rolling Update와 Rollback

`image: .../board-api:v1`을 `v2`로 바꿔 적용하면 Deployment는 새 ReplicaSet을 만들고 Pod를 조금씩 새 버전으로 교체한다. 이것이 Rolling Update다.
이전 ReplicaSet은 `revisionHistoryLimit`만큼 남아 있어서, 문제가 생기면 이전 버전으로 되돌릴 수 있다(Rollback).
Compute Engine의 MIG Rolling Update와 흐름은 비슷하고, 교체 대상이 VM이 아니라 Pod라는 점이 다르다.

## 6. 배포 흐름 정리

```text
Spring Boot 소스 → JAR 빌드 → Dockerfile → 컨테이너 이미지 빌드
→ Artifact Registry Push → GKE Deployment → Pod에서 컨테이너 실행 → Service로 접근
```

GKE에는 JAR를 직접 넘기지 않는다. JAR를 담은 컨테이너 이미지를 레지스트리에 올리고, Deployment가 그 이미지를 가져다 Pod로 실행한다.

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
