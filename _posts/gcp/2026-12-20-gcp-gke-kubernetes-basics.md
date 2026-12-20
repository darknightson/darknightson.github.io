---
title: "[GCP GKE 01] GKE 구조와 클러스터 구성"
date: 2026-12-20 11:00:00 +0900
categories: [GCP, GKE]
tags: ["gcp", "gke", "kubernetes", "autopilot", "control plane", "pod"]
---

## 1. GKE와 Kubernetes는 무엇인가?

Kubernetes(k8s)는 컨테이너를 배포하고, 실행 상태를 유지하고, 확장해 주는 오케스트레이션 플랫폼이다.
GKE는 이 Kubernetes 클러스터를 Google Cloud가 대신 구축하고 운영해 주는 서비스다.

Spring Boot 애플리케이션을 띄운다고 생각하고 Compute Engine과 나란히 놓아 보면 차이가 잘 보인다.

| 구분 | Compute Engine | GKE |
|---|---|---|
| 배포 대상 | VM에 JAR 또는 컨테이너 | 컨테이너 이미지 |
| 서버 관리 | 직접 VM 관리 | Kubernetes와 GKE가 관리 |
| 장애 복구 | VM 재시작, MIG 등 | Pod 재생성 등 |
| 확장 | VM 수 증가 | Pod 수 및 Node 수 증가 |
| 대표 사용 | 개별 서버·전용 환경 | 컨테이너 기반 서비스 |

GKE도 결국 어딘가에서 돌아가야 하니 컴퓨팅 자원이 필요하다.
Standard 모드에서는 Node가 바로 Compute Engine VM이고, Autopilot 모드에서는 이 워커 인프라를 Google이 관리한다.

## 2. Kubernetes 핵심 구조

![GKE Cluster 안의 Control Plane과 Node·Pod 구조](/assets/img/posts/gcp-gke-kubernetes-basics/M84-20261218T052818.png)

클러스터(Cluster)는 Kubernetes가 관리하는 전체 환경이고, 그 안에서 Control Plane이 배포·스케줄링·상태 관리를 맡는 두뇌 역할을 한다.
실제 컨테이너는 Node라는 서버 위에서 실행되는데, 이때 Kubernetes가 다루는 최소 배포 단위가 Pod다.
그리고 Pod를 원하는 개수만큼 유지하고 업데이트하는 것이 Deployment다.

Node는 서버(VM)이고, Pod는 그 서버 위에서 돌아가는 컨테이너의 단위다.
Pod 하나에 컨테이너를 여러 개 넣을 수도 있지만, Spring Boot 앱은 보통 컨테이너 하나를 담은 Pod로 배포한다.

## 3. GKE Autopilot vs Standard

| 구분 | Autopilot | Standard |
|---|---|---|
| Control Plane | Google 관리 | Google 관리 |
| Node 관리 | Google 관리 | 사용자가 Node Pool 구성·관리 |
| Node 확장 | GKE가 자동 관리 | Cluster Autoscaler 등 설정 |
| VM 사양 제어 | 워크로드 요구사항 중심 | Machine Type 직접 설정 가능 |
| 적합한 상황 | 인프라 관리 최소화 | 세부 인프라 제어 필요 |

Control Plane은 어느 쪽이든 Google이 관리하고, 차이는 Node를 누가 관리하느냐에 있다.
Google은 특별히 인프라를 세밀하게 제어해야 하는 이유가 없다면 Autopilot을 권장한다. 요즘은 Standard 클러스터에서도 일부 워크로드를 Autopilot 방식으로 실행할 수 있다.

## 4. IAM과 GKE 연결

Service Account 개념은 GKE에서도 그대로 쓰인다.
Pod에서 돌아가는 Java 애플리케이션이 Cloud Storage에 접근해야 할 때, 서비스 계정 JSON 키를 컨테이너에 넣는 대신 Workload Identity Federation for GKE를 쓰면 Pod의 워크로드 신원에 IAM 권한을 부여하는 것만으로 Google Cloud API에 접근할 수 있다. 자세한 내용은 06 설정과 인증에서 다룬다.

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
