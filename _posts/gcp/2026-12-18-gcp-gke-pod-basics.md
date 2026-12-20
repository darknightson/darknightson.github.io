---
title: "[GCP GKE 1] Pod — 쿠버네티스가 실행하는 가장 작은 단위"
date: 2026-12-18 14:10:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "pod", "deployment", "ace"]
mermaid: true
---

> Google Cloud **Associate Cloud Engineer(ACE)** 준비하면서 정리한 GKE 노트 1편이다.
> 1편에서는 쿠버네티스의 가장 기본 단위인 Pod가 무엇이고, Docker 컨테이너와 무엇이 다른지 정리한다.
{: .prompt-info }

## 1. Pod란?

**Pod**는 쿠버네티스가 배포하고 실행하는 **가장 작은 단위**다. 쿠버네티스는 컨테이너를 직접 띄우지 않고, 컨테이너를 Pod라는 껍데기에 넣어서 실행한다.

```mermaid
flowchart TB
  subgraph C["클러스터"]
    subgraph N["노드 (VM)"]
      subgraph P["Pod — IP 1개, 볼륨 공유"]
        A["앱 컨테이너<br/>(예: board-app)"]
        S["사이드카 컨테이너<br/>(선택)"]
      end
    end
  end
```

| 계층 | 의미 |
|---|---|
| 클러스터 | 노드 여러 대와 이를 관리하는 컨트롤 플레인의 묶음 |
| 노드 | Pod가 실제로 실행되는 서버. GKE에서는 Compute Engine VM이다 |
| Pod | 컨테이너를 감싸는 실행 단위. IP를 하나 가진다 |
| 컨테이너 | Docker 이미지로 만든 실제 애플리케이션 |

## 2. Pod의 핵심 특징

### 2.1 보통 Pod 하나에 컨테이너 하나

대부분은 Pod 하나에 애플리케이션 컨테이너 하나를 넣는다. 컨테이너를 여러 개 넣는 경우는 로그 수집기나 프록시처럼 **앱을 돕는 보조 컨테이너**(사이드카)를 붙일 때다.

### 2.2 Pod 안의 컨테이너는 네트워크와 볼륨을 공유한다

- 같은 Pod 안의 컨테이너는 **같은 IP**를 쓰고, `localhost`로 서로 통신한다.
- 볼륨(디스크)도 함께 쓸 수 있다.
- 항상 **같은 노드**에 함께 배치된다.

### 2.3 Pod는 일회용이다

- Pod가 삭제되거나 노드가 죽으면 그 Pod는 되살아나지 않는다. Deployment 같은 관리 리소스가 **새 Pod를 만들고, 새 Pod는 IP가 바뀐다.**
- 컨테이너만 죽은 경우에는 같은 Pod 안에서 컨테이너가 재시작된다.

### 2.4 복제 단위는 Pod다

트래픽이 늘면 컨테이너가 아니라 **Pod 개수를 늘린다.**

## 3. Docker로 비유하면

로컬 PC에서 Spring Boot 게시판과 다른 앱을 각각 Docker 컨테이너로 띄운 상황에 비유하면 이렇다.

| 로컬 PC (Docker) | 쿠버네티스 |
|---|---|
| 내 PC | 노드 |
| 게시판 컨테이너 | Pod1 (안에 게시판 컨테이너) |
| 앱 컨테이너 | Pod2 (안에 앱 컨테이너) |
| `docker run`을 직접 치는 나 | 컨트롤 플레인 (어느 노드에 띄울지 정하고 계속 관리) |

다만 비유와 달라지는 점이 네 가지 있다.

1. **IP가 Pod에 붙는다.** Docker는 컨테이너마다 IP가 있다. 쿠버네티스는 Pod에 IP가 하나 있다. 게시판에 로그 수집 컨테이너를 붙이면 Docker에서는 별도 컨테이너가 하나 더 생기지만, 쿠버네티스에서는 같은 Pod 안에 들어가 `localhost`로 통신한다.
2. **죽으면 자동으로 다시 뜬다.** Docker 컨테이너는 재시작 옵션을 주지 않으면 죽은 채로 남는다. 쿠버네티스는 Deployment가 새 Pod를 만든다.
3. **접속 주소가 다르다.** Docker는 `-p 8080:8080`으로 포트를 열고 localhost로 접속한다. 쿠버네티스는 Service가 고정 주소를 준다. 앱(Pod2)이 게시판(Pod1)을 부를 때는 `http://board-service:8080`처럼 Service 이름으로 부른다.
4. **노드가 여러 대다.** 게시판 Pod는 노드 A에, 앱 Pod는 노드 B에 뜰 수도 있다. 어디에 띄울지는 쿠버네티스가 정한다.

> [Docker Compose](/posts/docker-compose/)로 서비스 2개를 띄운 상태가 쿠버네티스의 **Deployment 2개 + Service 2개**와 가장 비슷하다.
{: .prompt-tip }

## 4. 그래서 Pod는 직접 만들지 않는다

Pod는 일회용이고 IP도 바뀌기 때문에, 실무에서는 Pod를 직접 만들지 않고 아래 리소스로 관리한다.

| 리소스 | 역할 |
|---|---|
| Deployment | "Pod 3개 유지"처럼 정한 개수를 지킨다. Pod가 죽으면 새로 만들고, 새 버전은 Pod를 하나씩 바꿔 끼운다(롤링 업데이트). |
| Service | 계속 바뀌는 Pod IP 대신 고정 주소를 주고, 요청을 여러 Pod에 나눈다. (2편에서 정리) |

## 5. 로그 보기 — docker logs와 kubectl logs

```bash
# Docker: 마지막 1000줄부터 실시간으로 보기
docker logs -f --tail 1000 컨테이너명

# 쿠버네티스: Pod 단위로 보기
kubectl logs -f --tail=1000 파드명
```

> `docker logs` 출력을 grep으로 거를 때는 `2>&1`을 붙여야 stderr로 나온 로그까지 걸러진다.
> `docker logs --tail 1000 컨테이너명 2>&1 | grep ERROR`
{: .prompt-tip }

## 6. ACE 시험 포인트

- Pod 개수를 자동으로 늘리고 줄이는 것은 **HPA(Horizontal Pod Autoscaler)**, 노드 개수를 자동으로 늘리고 줄이는 것은 **Cluster Autoscaler**다. 둘을 구분하는 것이 핵심이다.
- Pod가 `Pending`에서 멈춰 있으면 대개 노드 자원이 부족한 것이다. 노드를 늘리거나 Cluster Autoscaler로 해결한다.
- 상태 확인 명령어

```bash
kubectl get pods
kubectl describe pod 파드명
kubectl logs 파드명
```

> **한 줄 요약**: Pod는 컨테이너를 감싸는 쿠버네티스의 최소 실행 단위다. 안의 컨테이너는 IP 하나를 공유하고, Pod는 일회용이라 Deployment와 Service로 관리한다.
{: .prompt-info }

---

### GCP GKE 시리즈

1. **Pod — 쿠버네티스가 실행하는 가장 작은 단위** ← 지금 글
2. [Service — ClusterIP·LoadBalancer·Ingress와 접근 범위](/posts/gcp-gke-service-types-and-access/)
