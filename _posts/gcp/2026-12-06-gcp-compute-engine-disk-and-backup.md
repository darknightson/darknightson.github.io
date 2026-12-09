---
title: "[GCP Compute Engine 2] 디스크와 백업 — PD·Hyperdisk·Local SSD·Snapshot·Image"
date: 2026-12-06 01:00:00 +0900
categories: [GCP, Compute Engine]
tags: ["gcp", "compute engine", "persistent disk", "hyperdisk", "snapshot", "ace"]
media_subpath: /assets/img/posts/gcp-compute-engine-disk-and-backup/
---

> GCP Compute Engine 노트 2편. VM에 붙는 디스크의 종류와, 디스크·VM을 백업하고 복제하는 방법을 정리한다.
{: .prompt-info }

## 1. 구조 이해

Compute Engine의 저장 관련 기술은 크게 두 묶음으로 나뉜다.

**실제 데이터를 저장하는 디스크**
- Persistent Disk
- Hyperdisk
- Local SSD

**디스크나 VM의 상태를 보관·복구·복제하는 수단**
- Snapshot
- Custom Image
- Machine Image

가장 중요한 차이는 이것이다. **디스크는 지금 데이터를 읽고 쓰는 저장 공간이고, Snapshot과 Image는 특정 시점의 상태를 재사용하거나 복구하기 위한 수단이다.**

![디스크와 백업·복제 수단의 관계](M82-20261205T104648.png)

## 2. Persistent Disk — 일반적인 영구 디스크

- **Persistent Disk(PD)**는 Compute Engine VM에서 쓰는 **네트워크 연결형 영구 블록 스토리지**이다.
- VM에서는 하드디스크처럼 보이지만, 실제 데이터는 Google Cloud의 분산 스토리지 인프라에 저장된다.
- Persistent(지속)라는 이름처럼 VM을 중지하거나 재시작해도 디스크 데이터가 유지된다.
- 다만 VM을 삭제할 때 디스크도 자동 삭제되도록 설정되어 있으면 함께 삭제된다. "영구 디스크"가 절대 삭제되지 않는다는 뜻은 아니다.

```text
gcp-study-vm
  └── Boot Disk (Persistent Disk)
       ├── Linux OS
       ├── Java 17
       ├── /home/.../board.jar
       └── 애플리케이션 설정 파일
```

### 2.1 Persistent Disk의 종류

| 유형 | 특징 | 적합한 작업 |
|---|---|---|
| `pd-standard` | HDD 기반, 저렴함 | I/O 요구가 낮은 데이터 저장 |
| `pd-balanced` | SSD 기반, 비용과 성능의 균형 | 일반 웹 서버, Spring Boot 애플리케이션 |
| `pd-ssd` | SSD 기반 고성능 | I/O가 많은 애플리케이션 |
| `pd-extreme` | 높은 IOPS용 | 지원되는 고성능 DB 워크로드 |

### 2.2 Zonal PD와 Regional PD

Persistent Disk는 데이터를 어디까지 복제하느냐에 따라서도 나뉜다.

![Zonal PD와 Regional PD의 복제 범위 비교](M82-20261205T110055.png)

- **Regional PD**는 Boot Disk나 Data Disk의 데이터를 **같은 Region의 두 Zone에 동기식으로 복제**해 고가용성(HA)을 지원한다.
- 한 Zone에 장애가 나도 다른 Zone에서 디스크 데이터를 활용하는 HA 구성을 설계할 수 있다.

> 디스크가 두 Zone에 복제된다고 **VM까지 자동으로 이중화되는 것은 아니다.** 다른 Zone에서 VM이 실행되도록 하는 복구·전환 구성이 따로 필요하다.
{: .prompt-warning }

## 3. Hyperdisk — 성능을 세밀하게 조절하는 영구 디스크

Hyperdisk도 Persistent Disk처럼 데이터를 계속 보관하는 네트워크 연결형 블록 스토리지이다. 차이는 **성능을 구성하는 방식**이다.

### 3.1 Persistent Disk와의 가장 큰 차이

- Hyperdisk는 **저장 용량과 IOPS·Throughput을 더 독립적으로 설정**할 수 있다.
- 예를 들어 저장 공간은 100 GiB면 되지만 읽기·쓰기 요청이 매우 많다면, Hyperdisk에서는 지원 범위 안에서 용량은 그대로 두고 성능만 올릴 수 있다.

성능 지표 세 가지도 같이 정리해 둔다.

| 지표 | 의미 | 쉽게 말하면 |
|---|---|---|
| IOPS | 초당 처리할 수 있는 I/O 작업 수 | 초당 몇 번 읽고 쓰는가 |
| Throughput | 초당 전송하는 데이터 양 | 초당 몇 MB를 옮기는가 |
| Latency | 요청 하나가 끝날 때까지 걸리는 시간 | 한 번 읽는 데 얼마나 걸리는가 |

음원 파일 처리 작업으로 예를 들면:

- 작은 메타데이터 파일을 수없이 읽는다면 → **IOPS**
- 큰 음원 파일을 계속 전송한다면 → **Throughput**
- 파일 하나하나를 읽는 반응 속도가 중요하다면 → **Latency**

### 3.2 Hyperdisk 유형

| 유형 | 용도 |
|---|---|
| Hyperdisk Balanced | 일반 애플리케이션·DB용 균형형 |
| Hyperdisk Extreme | 매우 높은 IOPS가 필요한 작업 |
| Hyperdisk Throughput | 순차적 대용량 데이터 처리 |
| Hyperdisk Balanced High Availability | 같은 Region의 두 Zone에 동기 복제 |
| Hyperdisk ML | 높은 처리량이 필요한 ML 워크로드 |

> Google은 지원되는 최신 머신 시리즈에서 Hyperdisk 사용을 권장한다. 실제로 쓸 수 있는 유형은 머신 시리즈와 디스크 역할에 따라 다르다.
{: .prompt-tip }

## 4. Local SSD — 빠르지만 임시적인 저장 공간

- Local SSD는 **VM이 실행되는 물리 서버에 직접 연결된 고속 임시 저장소**이다.
- 네트워크로 연결되는 PD·Hyperdisk와 달리 호스트에 바로 붙어 있어서 지연 시간이 매우 낮고 성능이 높다.
- 대신 **데이터의 영구 보관을 보장하지 않는다**는 큰 단점이 있다.

### 4.1 언제 쓸까?

음원 분석 작업을 예로 들면 이런 흐름에 잘 맞는다.

1. 원본 음원은 Cloud Storage에 저장한다.
2. 분석을 위해 원본을 임시 디스크로 가져온다.
3. 빠른 처리를 위해 Local SSD에 임시 작업 파일을 둔다.
4. 최종 결과만 영구 저장소에 기록한다.

반대로 **유일한 원본 음원이나 중요한 DB 데이터를 Local SSD에만 두는 것은 위험**하다.

### 4.2 VM을 중지하면 Local SSD 데이터는?

- 일반적으로 Local SSD는 VM을 중지·일시중지하면 **데이터를 버리는 임시 저장소**로 이해해야 한다.
- 다만 예외가 있다. 일부 지원 VM에서는 Stop/Suspend 때 Local SSD 데이터를 보존하는 미리보기 기능이 있고, 게스트 OS 재부팅이나 Live Migration처럼 데이터가 유지되는 상황도 있다.
- 그래서 "재시작하면 무조건 삭제"라고 외우면 안 된다.

## 5. 세 가지 디스크 비교

![Persistent Disk, Hyperdisk, Local SSD 구조 비교](M82-20261205T112444.png)

> - **Persistent Disk** = 일반적인 영구 디스크
> - **Hyperdisk** = 성능을 세밀하게 조절하는 영구 디스크
> - **Local SSD** = 빠르지만 데이터 보존을 보장하지 않는 임시 디스크
{: .prompt-tip }

## 6. Snapshot — 디스크 백업

Snapshot은 **Boot Disk와 Data Disk의 백업**이다. Cloud Storage나 Cloud SQL 같은 서비스는 각자의 백업 정책을 따로 봐야 한다.

![12월 5일 Boot Disk로 만든 Snapshot A로, 12월 6일 실수로 지운 파일을 새 디스크로 복구하는 흐름](M82-20261206T010208.png)

- Snapshot은 VM의 메모리 상태나 VM 설정까지 저장하지 않는다. **디스크 데이터의 백업**이라고 보면 된다.
- 일반적으로 **증분(incremental) 방식**을 쓴다. 첫 Snapshot 이후에는 이전 Snapshot과 비교해 **바뀐 데이터 블록만** 저장한다.

### 6.1 Snapshot으로 복구하는 흐름

1. 복구할 Snapshot을 고른다.
2. 그 Snapshot으로 **새 디스크**를 만든다.
3. 새 디스크를 VM에 연결한다.
4. 필요한 파일을 복원하거나 Boot Disk를 교체한다.

핵심은 VM 자체를 바꾸는 것이 아니라, **Snapshot으로 디스크를 새로 만들어 기존 VM에 연결**한다는 점이다.

```text
VM-A
│
├── 기존 Boot Disk (장애 발생)
│
└── Snapshot-01
        ↓
   새로운 Boot Disk 생성
        ↓
   기존 Boot Disk 교체
        ↓
   VM-A 재부팅
```

### 6.2 Snapshot의 세 가지 유형

| 유형 | 특징 | 용도 |
|---|---|---|
| Standard | 원본 디스크와 별도로 보관하는 일반 백업 | 주기적인 백업, 장애 복구 |
| Archive | 장기 보관 비용에 최적화, 복구는 상대적으로 느림 | 장기 보존, 감사 |
| Instant | 원본 디스크와 같은 위치에서 빠르게 복구 | 변경 직전 상태로 빠른 복구 |

> **Instant Snapshot은 원본 디스크를 삭제하면 함께 삭제된다.** Standard·Archive Snapshot은 원본 디스크가 삭제되어도 따로 남는다.
{: .prompt-warning }

### 6.3 백업 방식

Snapshot은 실제로 백업 방식을 정해서 운영해야 한다.

- **수동 Snapshot**: 필요할 때 직접 생성
- **Snapshot Schedule**: 매일·매주 등 일정에 따라 자동 생성
- **Backup and DR**: 정책 기반의 별도 백업 관리 서비스

중요한 서버라면 보통 이렇게 구성한다.

```text
Boot Disk
   │
   └── Snapshot Schedule
         ├── 매일 백업
         ├── 보관 기간 설정
         └── 보관 기간이 끝나면 정책에 따라 삭제
```

## 7. Custom Image — 같은 서버 환경을 반복 생성

Custom Image는 **내가 구성한 디스크의 OS·소프트웨어 상태를 새 VM에서 재사용**하기 위한 이미지다.

예를 들어 같은 애플리케이션이 도는 서버를 10대 만들어야 한다면, 매번 아래 과정을 반복하는 대신 한 번 구성한 디스크를 이미지로 만든다.

```text
VM 생성
 → Linux 설치·설정
 → Java 17 설치
 → 라이브러리 설치
 → board.jar 배치
 → 환경 설정
```

![구성한 디스크로 Custom Image를 만들어 여러 VM을 생성하는 흐름](M82-20261206T012102.png)

- 기본 환경을 **표준화**할 수 있다는 것이 장점이다.
- Machine Image와 달리 **디스크 하나를 이미지로 만든다**고 생각하면 된다.

## 8. Machine Image — VM 전체에 가까운 백업·복제

Machine Image는 **VM 설정 정보와 연결된 영구 디스크의 데이터까지 함께 보관**하는 리소스다.

```text
music-api-vm
├── Machine Type: e2-standard-2
├── OS: Linux
├── Boot Disk: OS + Java + JAR
├── Data Disk: 파일 및 애플리케이션 데이터
├── Network 설정
├── Metadata
└── Labels / Network Tags
```

이 VM으로 Machine Image를 만들면, VM을 복원하거나 복제하는 데 필요한 대부분의 인스턴스 설정과 영구 디스크 데이터가 보관된다.

![Machine Image에 포함되는 VM 설정과 디스크](M82-20261206T012601.png)

- 다만 **RAM 데이터와 Local SSD의 파일은 포함되지 않는다.**
- 원본 VM의 이름, IP처럼 고유한 속성도 새 VM에 그대로 유지되지 않는다.

![Snapshot, Custom Image, Machine Image 비교](M82-20261206T012739.png)

> - **Snapshot** = 디스크를 되돌리고 싶을 때
> - **Custom Image** = 똑같은 기본 서버를 여러 대 만들고 싶을 때
> - **Machine Image** = VM 설정과 여러 디스크를 함께 복원하고 싶을 때
{: .prompt-tip }

---

### GCP Compute Engine 시리즈

1. [VM 기본 개념](/posts/gcp-compute-engine-vm-basics/)
2. **디스크와 백업** ← 지금 글
3. [Instance Template·MIG·Autoscaling](/posts/gcp-compute-engine-instance-template-mig-autoscaling/)
4. [VM 고가용성과 장애 대응](/posts/gcp-compute-engine-high-availability/)
