---
title: "[GCP Compute Engine 3] Instance Template·MIG·Autoscaling"
date: 2026-12-06 01:40:00 +0900
last_modified_at: 2026-12-09 08:56:00 +0900
categories: [GCP, Compute Engine]
tags: ["gcp", "compute engine", "mig", "autoscaling", "instance template", "ace"]
media_subpath: /assets/img/posts/gcp-compute-engine-instance-template-mig-autoscaling/
---

> GCP Compute Engine 노트 3편. Compute Engine 운영에서 가장 중요한 기술인 Instance Template, MIG, Autoscaling을 정리한다.
{: .prompt-info }

## 왜 필요한가?

2편까지는 VM 한 대를 구성하고, 디스크를 백업하거나 이미지로 만드는 방법을 봤다. 그런데 실제 서비스에서는 이런 문제가 생긴다.

- 사용자가 갑자기 늘면 VM 한 대로 감당하기 어렵다.
- VM에 장애가 나면 서비스를 다시 띄워야 한다.
- 서버를 10대 만들 때마다 Linux, Java, Spring Boot를 반복해서 설정하기 번거롭다.
- 새 버전을 배포할 때 모든 VM을 한꺼번에 멈추고 싶지 않다.

이 문제를 푸는 것이 **Instance Template + Managed Instance Group(MIG) + Autoscaling**이다.

## 1. 전체 관계

![Instance Template로 MIG의 VM들을 만들고, Autoscaling이 부하에 따라 VM 수를 조절하는 관계](M82-20261206T013945.png)

| 기술 | 역할 |
|---|---|
| Instance Template | VM 생성 설정을 저장한 설계도 |
| MIG | 설계도로 만든 VM들을 하나의 그룹으로 관리 |
| Autoscaling | 그룹 안의 VM 개수를 부하에 따라 자동 조절 |
| Autohealing | 비정상 VM을 감지하고 재생성 |
| Rolling Update | VM들을 순차적으로 새 버전으로 교체 |

## 2. Instance Template — VM을 만드는 설계도

Instance Template은 **VM 생성에 필요한 구성 정보를 저장하는 리소스**다. VM을 만들 때 입력하던 설정을 저장해 두고 재사용한다고 생각하면 된다.

### 2.1 Instance Template에 들어가는 정보

`board-app-template-v1`이라는 템플릿을 만든다고 해 보자.

| 설정 항목 | 예시 |
|---|---|
| Machine Type | `e2-standard-2` |
| Boot Disk Image | Java 17이 설치된 Custom Image |
| Disk Type | `pd-balanced` |
| VPC / Subnet | 애플리케이션이 사용할 네트워크 |
| Service Account | `board-app-sa` |
| Network Tags | `allow-app-traffic` |
| Startup Script | Spring Boot 애플리케이션 실행 |
| Labels | `app=board`, `env=dev` |

Instance Template은 실제로 실행되는 서버가 아니라 **VM 생성 설정을 저장한 설계도**다.

![board-app-template-v1으로 board-vm-1, 2, 3을 각각 생성](M82-20261206T014719.png)

새 VM을 만들 때마다 템플릿을 참고해 각 VM의 디스크와 구성이 만들어지는 것이지, 모든 VM이 템플릿 자체를 실행하는 것은 아니다.

### 2.2 Instance Template은 수정할 수 없다

> **Instance templates are immutable.** 만든 뒤에 내용을 직접 수정할 수 없다.
{: .prompt-warning }

설정을 바꾸고 싶다면 새 템플릿을 만들고, MIG가 새 템플릿을 쓰도록 업데이트해야 한다.

```text
board-app-template-v1  →  board-app-template-v2
  ├── e2-standard-2           ├── e2-standard-2
  └── board.jar v1            └── board.jar v2
```

## 3. Managed Instance Group(MIG) — 여러 VM을 하나로 관리

- MIG는 **같은 Instance Template으로 만든 여러 VM을 그룹 단위로 관리**하는 서비스다.
- 일반 VM은 서버 한 대 한 대를 따로 관리하지만, MIG는 여러 대를 **하나의 운영 단위**로 관리한다.

Spring Boot 앱 3대를 운영한다고 해 보자.

![목표 VM 수 3대인 board-app-mig에서 VM 3대가 RUNNING 상태로 유지](M82-20261209T084018.png)

- MIG의 목표 인스턴스 수가 3이면, 그룹은 기본적으로 VM 3대를 유지하려고 한다.
- 그중 한 대에 장애가 나면, 정상 상태를 되찾기 위해 VM을 다시 만들 수 있다.
- 이것이 VM을 개별로 운영하는 방식과 다른 점이다.

### 3.1 Managed와 Unmanaged의 차이

Compute Engine에는 두 가지 Instance Group이 있다.

![Managed Instance Group과 Unmanaged Instance Group 비교표](M82-20261209T084214.png)

## 4. Zonal MIG와 Regional MIG

1편에서 본 Region·Zone 개념을 쓰면 쉽게 이해된다.

### 4.1 Zonal MIG

하나의 Zone 안에서 여러 VM을 관리한다.

![us-central1-a 한 Zone에 VM 3대를 운영하는 Zonal MIG](M82-20261209T084449.png)

- Zone 안에서 VM 한 대가 고장 나면 MIG가 복구를 시도할 수 있다.
- 하지만 **Zone 전체에 장애가 나면 복구할 수 없다.**

### 4.2 Regional MIG

같은 Region 안의 여러 Zone에 VM을 분산한다.

![Zone A에 장애가 나도 Zone B, C의 VM이 계속 서비스하는 Regional MIG](M82-20261209T084645.png)

- Google은 가용성이 중요한 애플리케이션에 **Regional MIG를 권장**한다.
- 다만 Regional MIG를 쓴다고 모든 Zone 장애에서 처리 용량이 자동으로 보장되지는 않는다. 남은 VM의 처리 용량과 Autoscaling 설정도 중요하다.

> MIG는 **VM 중심**, Regional PD는 **디스크 중심**의 고가용성 기술이다.
{: .prompt-tip }

## 5. Autoscaling — VM 수를 자동 조절

Autoscaling은 **애플리케이션 부하에 따라 MIG 안의 VM 개수를 자동으로 늘리거나 줄이는** 기능이다.

![평상시 VM 2대에서 부하가 늘면 4대로 Scale Out, 부하가 줄면 2대로 Scale In](M82-20261209T084918.png)

| 용어 | 의미 |
|---|---|
| Scale Out | VM 개수 증가 |
| Scale In | VM 개수 감소 |
| Scale Up | 기존 VM의 CPU·메모리 사양 증설 |
| Scale Down | 기존 VM의 CPU·메모리 사양 축소 |

> Autoscaling은 **Scale Out / Scale In**(대수 조절)이다. 사양을 바꾸는 Scale Up / Down과 헷갈리지 말자.
{: .prompt-tip }

## 6. Autohealing — 장애가 난 VM을 복구

- **Autoscaling**은 VM 개수를 조절하고,
- **Autohealing**은 비정상 VM을 복구한다.

```text
board-app-mig
 ├── VM 1: 정상
 ├── VM 2: Spring Boot 장애
 └── VM 3: 정상
```

- VM 2에서 Spring Boot 프로세스가 죽었어도 VM 자체는 `RUNNING`일 수 있다.
- 이럴 때 **애플리케이션 기반 Health Check**를 설정해 두면 MIG가 비정상 상태를 감지하고 VM을 재생성한다.
- 이때 "고친다"기보다 **기존 VM을 삭제하고 새로 만든다.**

![HTTP Health Check(GET /actuator/health)로 Healthy면 계속 운영하고 Unhealthy면 VM을 재생성](M82-20261209T085218.png)

## 7. Rolling Update — VM을 순차적으로 교체

Spring Boot를 VM 5대에서 운영하는데, 애플리케이션 버전이 바뀌었다고 해 보자.

- 기존: `board.jar v1`
- 신규: `board.jar v2`

MIG에서는 새 Instance Template을 만든 뒤 **Rolling Update**로 VM들을 순차적으로 업데이트할 수 있다.

![v1 VM들이 하나씩 v2로 교체되어 모두 v2가 되는 Rolling Update](M82-20261209T085443.png)

업데이트할 때 조절하는 두 가지 설정이 있다.

| 설정 | 의미 |
|---|---|
| Max Surge | 업데이트 중 일시적으로 **더 만들 수 있는** VM 수 |
| Max Unavailable | 업데이트 중 **동시에 사용할 수 없어도 되는** VM 수 |

- 서비스 중단을 최소화하고 싶다면 새 VM을 먼저 확보한 뒤 기존 VM을 순차적으로 바꾸는 방식을 쓸 수 있다.
- 단, 무중단을 보장하려면 충분한 처리 용량, Health Check, 올바른 업데이트 정책이 함께 필요하다.

## 8. Load Balancer와 MIG의 관계

MIG가 VM을 자동으로 관리한다고 해서 **사용자 요청을 여러 VM에 알아서 나눠 주지는 않는다.** 요청을 여러 백엔드 VM으로 분산하려면 Load Balancer 구성이 필요하다.

![사용자 요청을 Load Balancer가 Regional MIG의 Zone A, B, C 백엔드 VM으로 분산](M82-20261209T085617.png)

| 구성 요소 | 역할 |
|---|---|
| Load Balancer | 사용자 요청을 적절한 VM으로 분배 |
| MIG | VM들을 그룹으로 생성·관리·복구 |
| Autoscaling | 요청량 등 부하에 따라 VM 수 조절 |

> - Load Balancer를 추가했다고 Autoscaling이 자동으로 켜지지는 않는다.
> - 반대로 MIG에 Autoscaling이 있어도 Load Balancer를 쓸지는 따로 결정한다.
{: .prompt-tip }

---

### GCP Compute Engine 시리즈

1. [VM 기본 개념](/posts/gcp-compute-engine-vm-basics/)
2. [디스크와 백업 — PD·Hyperdisk·Local SSD·Snapshot·Image](/posts/gcp-compute-engine-disk-and-backup/)
3. **Instance Template·MIG·Autoscaling** ← 지금 글
4. [VM 고가용성과 장애 대응](/posts/gcp-compute-engine-high-availability/)
