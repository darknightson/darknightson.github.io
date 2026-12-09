---
title: "IntelliJ 에서 콘솔 로그 확정하기"
date: 2024-02-22 11:34:04 +0900
last_modified_at: 2024-02-22 11:35:34 +0900
categories: [개발 도구, IntelliJ]
tags: ["intellij", "인텔리제이 콘솔"]
description: "콘솔창에 로그가 너무 많이 쌓이는 경우 로그가 짤리는 현상이 있습니다. 이를 해결하기 위해서 로그의 콘솔 출력 사이즈를 변경합니다. IntelliJ -\\ Settings -\\ Editor -\\ console 메뉴를 클릭합니다. console - Console comma…"
media_subpath: /assets/img/posts/intellij-console-log-buffer/
---

콘솔창에 로그가 너무 많이 쌓이는 경우 로그가 짤리는 현상이 있습니다. 이를 해결하기 위해서 로그의 콘솔 출력 사이즈를 변경합니다.

**IntelliJ -\> Settings -\> Editor -\> console 메뉴를 클릭합니다.**

![console](1.webp)

*console*

- **Console commands history size :** 이 설정은 IDE 내장 터미널이나 콘솔 창에서 사용자가 입력한 명령어의 히스토리(기록) 크기를 지정합니다. 이 값은 사용자가 이전에 실행한 명령어 중 얼마나 많은 명령어를 기억할지 결정합니다. 사용자는 이 히스토리를 이용하여 인텔리제이에서 과거 명령어를 쉽게 불러 실행할 수 있습니다. 예를들어, 300으로 설정하면 300개의 명령어를 IDE가 기억하고 사용자가 필요할 때 빠르게 접근할 수 있습니다.
- **Override console cycle buffer size (1024 KB) :** 이 설정은 IDE 콘솔 출력 버퍼 크기를 정의합니다. 사이클 버퍼는 콘솔 창에 표시될 수 있는 최대 텍스트양을 의미하며, 이 값에 도달하면 가장 오래된 출력이 새출력으로 대체 됩니다.

간단히 말해, "Console Command History Size 는 사용자가 실행한 명령어의 기록을 얼마나 많이 저장할지 결정하며, Override console cycle buffer size는 콘솔 출력의 최대 크기를 사용자가 지정할 수 있게 해주는 옵션입니다.
