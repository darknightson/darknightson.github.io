---
title: "Claude Code 설치부터 모델 선택까지 완벽 가이드"
date: 2026-04-13 13:32:14 +0900
last_modified_at: 2026-04-13 13:36:42 +0900
categories: [AI, Claude Code]
tags: ["ai 개발도구", "anthropic", "claude code 설치", "claude 모델 비교", "claude 사용법"]
description: "Mac·Windows 설치 방법, 첫 사용법, 그리고 Opus·Sonnet·Haiku 모델 차이까지 — Claude Code를 시작하는 데 필요한 모든 것을 한 글에 담았습니다. - Claude Code를 처음 설치하려는 분 - Mac과 Windows 중 설치 방법이…"
---

## 📌 한 줄 요약

Mac·Windows 설치 방법, 첫 사용법, 그리고 Opus·Sonnet·Haiku 모델 차이까지 — Claude Code를 시작하는 데 필요한 모든 것을 한 글에 담았습니다.

## 🙋 이런 분께 추천

- Claude Code를 처음 설치하려는 분
- Mac과 Windows 중 설치 방법이 다른지 궁금한 분
- Opus, Sonnet, Haiku 중 어떤 모델을 써야 할지 모르겠는 분

## 🛠 사전 준비물

- **Node.js 18 이상** — Mac·Windows 공통 필수 ([nodejs.org](https://nodejs.org)에서 LTS 버전 설치)
- **Anthropic 계정** — [claude.ai](https://claude.ai) 가입 (Pro/Max 구독 또는 API 크레딧)
- Windows만 추가: **Git for Windows** ([git-scm.com](https://git-scm.com/downloads/win))

## 👣 단계별 따라하기

### ✅ Step 1 — Node.js 설치 확인

터미널(Mac: 터미널.app, Windows: PowerShell 또는 명령 프롬프트)을 열고 버전을 확인합니다.

```bash
node --version
# v18.0.0 이상이어야 합니다
```

Node.js가 없거나 버전이 낮으면 [nodejs.org](https://nodejs.org)에서 **LTS 버전**을 다운로드해서 설치하세요.

------------------------------------------------------------------------

### 🍎 Step 2-A — Mac 설치

```bash
npm install -g @anthropic-ai/claude-code
```

**권한 오류가 나는 경우** (`EACCES: permission denied`) — sudo 대신 아래 방법을 사용하세요.

```java
# nvm(Node 버전 관리자)으로 재설치하는 방법
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc   # 또는 source ~/.zshrc
nvm install --lts
npm install -g @anthropic-ai/claude-code
```

Homebrew를 선호한다면:

```bash
brew install --cask claude-code
```

------------------------------------------------------------------------

### 🪟 Step 2-B — Windows 설치

**PowerShell**을 *관리자 권한*으로 열고 실행합니다.

```bash
npm install -g @anthropic-ai/claude-code
```

또는 WinGet 패키지 관리자:

```bash
winget install Anthropic.ClaudeCode
```

> **Windows 팁:** WSL(Windows Subsystem for Linux)을 사용하면 Mac과 동일한 환경에서 Claude Code를 쓸 수 있어 추천합니다.  
> WSL 설치: PowerShell에서 `wsl --install` 실행 후 재부팅

------------------------------------------------------------------------

### ✅ Step 3 — 설치 확인

```bash
claude --version
# 또는
claude doctor   # 설치 상태 자동 진단
```

------------------------------------------------------------------------

### 🔐 Step 4 — 로그인

```bash
claude
```

처음 실행하면 브라우저가 열리면서 로그인 화면이 뜹니다. 아래 중 하나를 선택하세요.

| 선택지                         | 설명                        | 추천 대상         |
|--------------------------------|-----------------------------|-------------------|
| Claude Pro / Max 구독          | 월정액 구독 계정으로 로그인 | 개인 사용자       |
| Anthropic Console (API)        | API 크레딧 차감 방식        | 개발자·팀         |
| Amazon Bedrock / Google Vertex | 클라우드 인프라 연동        | 기업·엔터프라이즈 |

로그인 후 세션이 저장되므로 다음부터는 바로 `claude`만 입력하면 됩니다.

------------------------------------------------------------------------

## 💡 설치 후 — 첫 5분 사용법

### 1. 프로젝트 폴더에서 시작하기

```bash
cd /내/프로젝트/폴더
claude
```

Claude Code는 현재 폴더의 파일을 자동으로 파악합니다. 프로젝트 루트에서 실행하는 게 핵심입니다.

### 2. 프로젝트 파악시키기

```plaintext
이 프로젝트가 뭐 하는 건지 설명해줘
```

```plaintext
폴더 구조 설명해줘
```

### 3. 코드 작업 시키기

```plaintext
# 버그 수정
로그인 버튼 클릭하면 빈 화면 뜨는 버그 고쳐줘

# 기능 추가
회원가입 폼에 이메일 형식 유효성 검사 추가해줘

# 커밋
변경사항 커밋 메시지 잘 작성해서 커밋해줘
```

### 4. 처음엔 plan 모드로 먼저 확인하기

`Shift+Tab`을 눌러 **plan 모드**로 전환하면, 실제 파일을 건드리지 않고 Claude의 계획만 먼저 볼 수 있습니다. 위험한 작업 전에 꼭 활용하세요.

------------------------------------------------------------------------

## 🤖 Claude 모델 완전 정리

Claude Code에서 `/model` 명령어 또는 `--model` 플래그로 모델을 바꿀 수 있습니다.

| 모델                  | 별칭     | 한 줄 특징                              |
|-----------------------|----------|-----------------------------------------|
| **Claude Opus 4.6**   | `opus`   | 가장 강력 — 복잡한 추론·대규모 프로젝트 |
| **Claude Sonnet 4.6** | `sonnet` | 속도·성능 균형 — 일상적인 개발 작업     |
| **Claude Haiku 4.5**  | `haiku`  | 가장 빠름·저렴 — 반복 작업·실시간 응답  |

### 모델별 상세 비교

| 항목                  | Opus 4.6       | Sonnet 4.6     | Haiku 4.5     |
|-----------------------|----------------|----------------|---------------|
| **성능**              | ⭐⭐⭐ 최고    | ⭐⭐ 우수      | ⭐ 기본       |
| **속도**              | 보통           | 빠름           | 매우 빠름     |
| **입력 가격**         | \$5 / 1M 토큰  | \$3 / 1M 토큰  | \$1 / 1M 토큰 |
| **출력 가격**         | \$25 / 1M 토큰 | \$15 / 1M 토큰 | \$5 / 1M 토큰 |
| **컨텍스트 창**       | 100만 토큰     | 100만 토큰     | 20만 토큰     |
| **Extended Thinking** | ✅             | ✅             | ✅            |

### 어떤 모델을 써야 할까?

**🏆 Opus 4.6** — 이럴 때 쓰세요

- 복잡한 알고리즘 설계, 수학·논리 추론
- 대규모 리팩토링·아키텍처 설계
- 정확도가 최우선이고 속도는 괜찮을 때

**⚡ Sonnet 4.6** — 이럴 때 쓰세요 (가장 무난한 선택)

- 일반적인 코드 작성·수정·버그 수정
- 문서 작성, 코드 리뷰
- Claude Code 기본 모델 → **대부분 이걸로 시작하세요**

**🚀 Haiku 4.5** — 이럴 때 쓰세요

- 간단한 질문, 빠른 확인
- 비용을 최소화해야 하는 반복 작업
- API로 자동화 파이프라인 구성 시

> **추천 전략:** 처음엔 **Sonnet**으로 시작하세요. 답이 부족하다 싶으면 `/model opus`로 올리고, 빠른 응답만 필요하면 `/model haiku`로 낮추는 방식이 가장 효율적입니다.

### 모델 변경 방법

```plaintext
# 세션 안에서 변경
/model sonnet

# 시작할 때 지정
claude --model opus

# 설정 파일로 기본값 변경
# ~/.claude/settings.json 에서
# "model": "sonnet"
```

## ⚠️ 자주 하는 실수 & 해결

- **설치 후 `claude` 명령어를 못 찾는 경우** → 터미널을 새로 열거나 `source ~/.bashrc` (또는 `~/.zshrc`) 실행
- **Windows에서 Git 관련 오류** → Git for Windows를 먼저 설치하고 PowerShell 재시작
- **로그인 후 브라우저가 안 열리는 경우** → `claude /login --console` 로 터미널에서 직접 인증
- **업데이트 방법** → `claude update` 또는 `npm update -g @anthropic-ai/claude-code`

## 🎬 마무리

설치는 딱 두 단계입니다. **Node.js 설치 → `npm install -g @anthropic-ai/claude-code`**. 이후 `claude`를 실행하고 프로젝트 폴더에서 대화를 시작하면 됩니다.

모델은 처음엔 **Sonnet 4.6**이 가장 무난합니다. 복잡한 작업엔 Opus, 빠른 작업엔 Haiku로 전환하는 습관을 들이면 비용도 아끼고 속도도 챙길 수 있습니다.

더 자세한 내용은 [Anthropic 공식 Claude Code 문서](https://docs.anthropic.com/ko/docs/claude-code/overview)를 참고하세요.
