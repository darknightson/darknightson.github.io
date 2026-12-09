---
title: "Dockerfile"
date: 2025-07-19 20:50:39 +0900
last_modified_at: 2025-07-19 20:59:33 +0900
categories: [인프라, Docker]
tags: ["docker"]
description: "- Dockerfile은 애플리케이션과 실행 환경을 정의하고, 이를 바탕으로 도커 이미지를 생성(build) 하기 위한 스크립트 파일입니다. - 빌드(build)란 소스 코드와 설정 파일을 기반으로 실행 가능한 이미지(컨테이너 스냅샷)를 생성하는 과정으로, Docker…"
media_subpath: /assets/img/posts/dockerfile/
---

- **Dockerfile**은 애플리케이션과 실행 환경을 정의하고, 이를 바탕으로 도커 이미지를 생성(build) 하기 위한 스크립트 파일입니다.
- 빌드(build)란 소스 코드와 설정 파일을 기반으로 실행 가능한 이미지(컨테이너 스냅샷)를 생성하는 과정으로, Dockerfile에 명시한 명령어(FROM, RUN, COPY 등)가 순차적으로 실행되며 단계별로 파일 시스템이 변경된 스냅샷이 쌓여 최종 이미지가 완성됩니다.
- 반면, docker commit은 **이미 실행 중인 컨테이너**의 현재 상태를 스냅샷하여 이미지로 만드는 명령으로, 수동으로 컨테이너 내부를 변경한 뒤 그 결과물을 보존할 때 사용됩니다.

![실행 과정](1.webp)

*실행 과정*

**Dockerfile 방식의 장점**

1.  **명시적 스크립트**: 어떤 명령을 어떤 순서로 실행했는지 코드 형태로 기록되어 있어 가독성과 유지보수가 용이합니다.
2.  **재현성**: 동일한 Dockerfile만 있으면 언제든지 같은 이미지를 만들 수 있어 환경 차이로 인한 오류를 방지합니다.
3.  **버전 관리**: Dockerfile을 Git 등 버전 관리 시스템에 포함시켜 변경 이력을 추적할 수 있습니다.
4.  **자동화 통합**: CI/CD 파이프라인에 직접 연동해 빌드와 배포 과정을 자동화하기 쉽습니다.

## Dockerfile의 기본 구조

```dockerfile
# 베이스 이미지 지정
FROM <이미지 이름>:<태그>

# 메타데이터 정보 (작성자, 버전 등)
LABEL maintainer="yourname@example.com"

# 이미지 내부에 파일 복사
COPY ./로컬경로 /컨테이너경로

# 필요한 패키지 설치
RUN apt-get update && apt-get install -y <패키지명>

# 컨테이너가 동작할 디렉터리 설정
WORKDIR /app

# 실행할 명령어 지정
CMD ["./start.sh"]
```

## 주요 명령어 소개

명령어역할

| FROM       | 베이스 이미지 설정(반드시 Dockerfile 최상단에 있어야 함) |
|------------|----------------------------------------------------------|
| LABEL      | 이미지 메타데이터 추가                                   |
| RUN        | 이미지 빌드 시점에 명령어 실행(패키지 설치 등)           |
| COPY       | 호스트 파일을 이미지에 복사                              |
| WORKDIR    | 이후 실행 명령(RUN, CMD 등)의 작업 디렉터리 설정         |
| ENV        | 환경변수 설정                                            |
| EXPOSE     | 컨테이너가 리스닝할 포트 문서화                          |
| CMD        | 컨테이너 시작 시 실행할 기본 명령 지정                   |
| ENTRYPOINT | CMD보다 우선적으로 실행되는 고정 명령 지정               |

## 예제: 간단한 웹 서버 Dockerfile

```dockerfile
# 1. 경량화된 Node.js 이미지 사용
FROM node:14-alpine

# 2. 앱 디렉터리 생성 및 작업 디렉터리 지정
WORKDIR /usr/src/app

# 3. 의존성 파일 복사 및 설치
COPY package*.json ./
RUN npm install

# 4. 소스 코드 복사
COPY . .

# 5. 앱이 사용하는 포트 노출
EXPOSE 3000

# 6. 컨테이너 시작 시 실행 명령
CMD ["node", "index.js"]
```

위 예제는 로컬에 있는 Node.js 웹 애플리케이션을 Docker 이미지로 만들고, 간단하게 실행할 수 있도록 정의한 Dockerfile입니다.

Dockerfile을 잘 작성하면 개발 환경을 **쉽게 재현**할 수 있고, 배포 파이프라인에 **유연하게 통합**할 수 있습니다.
