---
title: "[GCP Compute Engine 1] VM 기본 개념 — Region·Machine Type·Boot Disk"
date: 2026-12-05 09:30:00 +0900
categories: [GCP, Compute Engine]
tags: ["gcp", "compute engine", "vm", "machine type", "boot disk", "ace"]
media_subpath: /assets/img/posts/gcp-compute-engine-vm-basics/
---

> Google Cloud **Associate Cloud Engineer(ACE)** 준비하면서 정리한 Compute Engine 노트 1편이다.
> 1편에서는 VM이 무엇이고, VM을 만들 때 무엇을 결정하는지 정리한다.
{: .prompt-info }

## 1. VM의 개요

**Compute Engine**은 Google Cloud에서 가상 서버(Virtual Machine, VM)를 생성하고 운영하는 서비스이다.

예를 들어 Java Spring Boot 애플리케이션을 운영한다고 해 보자.

- **온프레미스**: 물리 서버를 준비하고, Linux를 설치한 뒤, Java를 설치해서 애플리케이션을 실행한다.
- **Compute Engine**: 물리 서버를 직접 준비하지 않는다. Google이 관리하는 인프라에서 원하는 CPU, 메모리, 디스크, OS를 선택해 VM을 생성한다.

![Google 물리 인프라 위 가상화 계층에서 vCPU·RAM·Boot Disk·NIC로 구성되는 Compute Engine VM](M82-20261205T092752.png)

VM을 생성한다는 것은 단순히 Linux를 설치하는 것이 아니다. **CPU, 메모리, 부팅 디스크, 네트워크 등을 구성해 하나의 가상 서버를 만드는 것**이다.

## 2. VM을 결정하는 여섯 가지

Compute Engine 인스턴스 생성 화면에서 실제로 지정하는 항목은 아래 여섯 가지다.

| 항목 | 결정하는 것 | 예시 |
|---|---|---|
| Region / Zone | VM을 어디에 둘 것인가 | `us-central1-a` |
| Machine Type | CPU와 메모리를 얼마나 쓸 것인가 | `e2-standard-2` |
| OS Image | 어떤 운영체제를 설치하는가 | Debian 12 |
| Boot Disk | OS와 파일을 저장할 디스크 | Balanced Persistent Disk |
| Network | 어떤 VPC와 IP를 쓸 것인가 | Internal IP / External IP |
| Service Account | VM의 앱이 어떤 신원으로 API를 호출하는가 | `board-app-sa` |

### 2.1 Region / Zone

VM은 일반적으로 **Zonal Resource**, 즉 특정 Zone에 위치하는 리소스이다.

```text
Google Cloud
└── us-central1 (Region)
    ├── us-central1-a (Zone)
    │   └── gcp-study-vm
    ├── us-central1-b
    └── us-central1-c
```

리소스마다 속하는 범위가 다르다.

```text
Project: gcp-study
│
├── Global Resource
│   └── VPC
│
├── Regional Resource
│   └── Subnet (asia-northeast3)
│
└── Zonal Resource
    ├── VM-01 (asia-northeast3-a)
    └── VM-02 (asia-northeast3-b)
```

> **고가용성(HA)**은 여러 Zone에 걸쳐 리소스를 배치해서, 한 Zone에 문제가 생겨도 서비스를 이어 가는 것을 말한다.
{: .prompt-tip }

## 3. Machine Type — VM의 CPU와 메모리

Machine Type은 VM의 컴퓨팅 사양을 결정하는 설정이다.

| Machine Type | vCPU | Memory |
|---|---|---|
| `e2-micro` | 공유 코어 | 1 GiB |
| `e2-standard-2` | 2 | 8 GiB |
| `e2-standard-4` | 4 | 16 GiB |
| `e2-highmem-2` | 2 | 16 GiB |

`e2-standard-2`를 해석해 보면 다음과 같다.

![e2-standard-2 = E2 머신 시리즈 / 표준 CPU·RAM 비율 / vCPU 2개](M82-20261205T093922.png)

백엔드 개발자 입장에서는 이렇게 생각하면 쉽다.

- CPU 사용률이 계속 높다면 → CPU 성능이나 개수를 검토
- Java Heap이 부족하다면 → 메모리가 큰 Machine Type을 검토
- 테스트용 작은 서버라면 → `e2` 같은 비용 효율적인 유형을 검토

## 4. OS Image와 Boot Disk

- **OS Image**는 운영체제의 원본이고, **Boot Disk**는 그 이미지로 만들어져 VM이 실제로 사용하는 디스크이다.
- Boot Disk는 VM의 HDD/SSD 역할을 하는 가상 드라이브라고 보면 된다. (Windows의 `C:` 드라이브 같은 것)
- Google은 이 가상 디스크를 자체 분산 스토리지 위에 만들어 VM에 연결한다.
- 여기에 실제 OS(Debian 12), Java, 애플리케이션 등이 설치된다.

![OS Image로 Boot Disk를 만들고 VM이 부팅되는 구조](M82-20261205T095746.png)

### 4.1 실제 흐름

1. GCP에서 OS Image로 Debian 12를 선택한다.
2. Google Cloud가 해당 이미지로 Boot Disk를 생성한다.
3. VM을 시작하면 Boot Disk에서 Linux가 부팅된다.
4. SSH로 접속해 Java를 설치한다.
5. 애플리케이션 JAR를 복사하고 실행한다.

### 4.2 VM을 중지하면 설치한 Java와 JAR는 사라질까?

아니다. 일반적으로 **영구 부팅 디스크(Persistent Disk)를 사용하면 Stop을 해도 디스크의 파일은 유지된다.**

### 4.3 Stop / Suspend / Reset / Delete의 차이

| 동작 | 의미 | 결과 |
|---|---|---|
| Stop | VM 종료 | 디스크 유지, 실행 중이던 메모리 내용은 사라짐 |
| Suspend | 일시중지 | VM 메모리 상태를 저장해 두었다가 그대로 재개 |
| Reset | 강제 재시작 | 실행 중 상태가 사라질 수 있음 |
| Delete | VM 리소스 삭제 | 연결된 디스크는 삭제 설정에 따라 처리 |

Compute Engine VM의 주요 상태와 과금은 다음과 같다.

| 상태 | 의미 | 과금 |
|---|---|---|
| `PROVISIONING` | 생성에 필요한 리소스 준비 중 | 리소스에 따라 다름 |
| `STAGING` | 부팅 준비 중 | 리소스에 따라 다름 |
| `RUNNING` | 실행 중 | CPU·메모리·디스크 과금 |
| `STOPPING` | 중지 처리 중 | 리소스에 따라 다름 |
| `TERMINATED` | 중지 상태 | CPU·메모리 과금 중단, 디스크 과금 유지 |
| `SUSPENDED` | 일시중지 | CPU 과금 중단, 보존된 메모리 상태와 디스크 비용 발생 |

> 시험 포인트: **Stop(TERMINATED)해도 디스크 비용은 계속 나간다.** 비용을 완전히 없애려면 디스크까지 삭제해야 한다.
{: .prompt-warning }

## 5. OS Image / Snapshot / Machine Image의 차이

앞으로 계속 등장하므로 여기서 명확하게 구분해 둔다.

| 기술 | 무엇을 저장하는가 | 주된 목적 |
|---|---|---|
| OS Image | OS 또는 사전 구성된 디스크 내용 | VM 생성 |
| Custom Image | 직접 구성한 디스크의 소프트웨어 환경 | 같은 환경의 VM을 반복 생성 |
| Snapshot | 특정 시점의 디스크 데이터 | 디스크 백업·복구 |
| Machine Image | VM 구성 정보와 여러 디스크 데이터 | VM 전체에 가까운 백업·복제 |

자세한 내용은 2편에서 다룬다.

---

### GCP Compute Engine 시리즈

1. **VM 기본 개념** ← 지금 글
2. [디스크와 백업 — PD·Hyperdisk·Local SSD·Snapshot·Image](/posts/gcp-compute-engine-disk-and-backup/)
3. [Instance Template·MIG·Autoscaling](/posts/gcp-compute-engine-instance-template-mig-autoscaling/)
4. [VM 고가용성과 장애 대응](/posts/gcp-compute-engine-high-availability/)
