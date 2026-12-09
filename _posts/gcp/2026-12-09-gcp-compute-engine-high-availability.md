---
title: "[GCP Compute Engine 4] VM 고가용성과 장애 대응"
date: 2026-12-09 09:15:00 +0900
categories: [GCP, Compute Engine]
tags: ["gcp", "compute engine", "live migration", "high availability", "disaster recovery", "ace"]
media_subpath: /assets/img/posts/gcp-compute-engine-high-availability/
---

> GCP Compute Engine 노트 4편(마지막). VM에 장애가 났을 때 Google Cloud가 어떻게 대응하는지 정리하고, 시리즈 전체를 요약한다.
{: .prompt-info }

## 1. VM 장애 대응 기술 4가지

| 기술 | 언제 동작하나 | 결과 |
|---|---|---|
| Live Migration | 물리 호스트 점검(유지보수) 때 | 실행 상태를 유지한 채 VM 이동 |
| Automatic Restart | 호스트 장애 등으로 VM이 중단됐을 때 | 기존 VM 재시작 |
| MIG Autohealing | VM·애플리케이션이 비정상일 때 | VM 재생성 |
| Regional MIG | Zone 장애에 대비 | 여러 Zone에 VM 분산 |

### 1.1 Live Migration

Google Cloud의 물리 서버에 유지보수가 필요하다고 해 보자.

![유지보수 예정인 물리 서버 A에서 정상 서버 B로 실행 중인 VM을 재부팅 없이 이동](M82-20261209T091559.png)

> 호스트 유지보수 중에도 **재부팅 없이** VM을 다른 호스트로 옮긴다 → **Live Migration**
{: .prompt-tip }

## 2. Automatic Restart와 MIG Autohealing

이 부분이 가장 중요하다. 장애가 **어디서** 났느냐에 따라 동작하는 기술이 다르다.

**상황 A — 물리 호스트 장애**
- 물리 서버 문제로 VM 자체가 중단됐다면 → **Automatic Restart**
- Compute Engine이 VM을 다시 시작한다.
- 단, Java 프로세스가 자동으로 다시 뜨는지는 OS·애플리케이션 설정(systemd 등)에 달려 있다.

**상황 B — 애플리케이션 장애**
- VM은 `RUNNING`인데 Spring Boot 프로세스가 죽었다면 → **MIG Autohealing + 애플리케이션 Health Check**
- MIG가 Health Check 결과를 보고 비정상 VM을 재생성한다.

![Automatic Restart와 MIG Autohealing 비교: 감지 대상, 동작, MIG 필요 여부, Spring Boot 장애 감지](M82-20261209T092106.png)

## 3. Host Maintenance Policy

물리 호스트 유지보수 때 VM이 어떻게 동작할지 설정할 수 있다.

| 설정 | 동작 |
|---|---|
| `onHostMaintenance=MIGRATE` | Live Migration으로 다른 호스트로 이동 |
| `onHostMaintenance=TERMINATE` | 유지보수 때 VM 중지 |
| `automaticRestart=true` | 지원되는 VM에서 호스트 장애 등으로 중단되면 자동 재시작 |

> 일반적인 Standard VM은 **Live Migration과 Automatic Restart가 기본으로 켜져** 있다.
{: .prompt-info }

## 4. 고가용성(HA)과 재해 복구(DR)

고가용성은 서버 하나가 장애를 겪어도 **서비스를 계속 이어 가게** 만드는 것이다.

![Load Balancer 뒤 Regional MIG에서 Zone A가 장애여도 Zone B, C의 VM이 요청을 처리](M82-20261209T092835.png)

| 구분 | 목적 | 대표 수단 |
|---|---|---|
| HA (고가용성) | 장애 중에도 서비스 지속 | Regional MIG, Load Balancer |
| Backup | 과거 데이터 복원 | Snapshot |
| DR (재해 복구) | 대규모 장애 후 시스템 복구 | 다른 리전 복제, 백업·복구 절차 |

> Regional MIG는 **같은 Region 안의 Zone 장애**에 대비하는 기술이다. **Region 전체 장애에 대한 DR까지 자동으로 해결해 주지는 않는다.**
{: .prompt-warning }

## 5. 시리즈 전체 요약

### 1편. VM 기본 개념
- Compute Engine = 가상 서버(VM)를 생성·운영하는 서비스
- VM = 특정 Zone에 속하는 Zonal Resource
- OS Image → Boot Disk → VM 부팅
- VM을 중지해도 영구 디스크 데이터는 유지

### 2편. 디스크와 백업
- Persistent Disk = 영구 디스크
- Hyperdisk = 용량과 성능을 따로 세밀하게 설정
- Local SSD = 고속 임시 저장소
- Regional PD = 두 Zone에 디스크를 동기 복제(HA)
- Snapshot / Custom Image / Machine Image = 디스크 백업 / 표준 환경 복제 / VM 구성까지 보존

### 3편. Instance Template, MIG
- Instance Template = VM 생성 설계도(수정 불가)
- MIG = 여러 VM을 그룹으로 관리
- Autoscaling = VM 개수 자동 조절
- Autohealing = 장애 VM 재생성
- Rolling Update / Load Balancer = 순차 배포 / 트래픽 분산

### 4편. 고가용성과 장애 대응
- Live Migration = 호스트 유지보수 중 VM 이동
- Automatic Restart = 중단된 VM 자동 재시작
- MIG Autohealing = 비정상 VM 재생성
- Regional MIG = 여러 Zone에 분산해 HA 구성
- DR = 대규모 장애 후 다른 리전 등을 이용한 복구

---

### GCP Compute Engine 시리즈

1. [VM 기본 개념](/posts/gcp-compute-engine-vm-basics/)
2. [디스크와 백업 — PD·Hyperdisk·Local SSD·Snapshot·Image](/posts/gcp-compute-engine-disk-and-backup/)
3. [Instance Template·MIG·Autoscaling](/posts/gcp-compute-engine-instance-template-mig-autoscaling/)
4. **VM 고가용성과 장애 대응** ← 지금 글
