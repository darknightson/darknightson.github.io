---
title: "intellij gitignore 추가하기"
date: 2024-01-10 17:18:19 +0900
last_modified_at: 2024-01-10 19:07:41 +0900
categories: [개발 도구, IntelliJ]
tags: ["gitignore"]
description: "프로젝트 소스 github에 commit push 할 경우 저장소에 .class 와 같은 파일들을 제외하고 저정소로 올리고 싶은 경우 사용하게 됩니다. 쉽게 말해, gitignore에 설정된 항목은 제외하고 올리는 경우 입니다. IntelliJ IDEA -\\ Setti…"
media_subpath: /assets/img/posts/intellij-gitignore/
---

프로젝트 소스 github에 commit push 할 경우 저장소에 .class 와 같은 파일들을 제외하고 저정소로 올리고 싶은 경우 사용하게 됩니다.

쉽게 말해, gitignore에 설정된 항목은 제외하고 올리는 경우 입니다.

**IntelliJ IDEA -\> Settings.. -\> Plugins ( 먼저 플러그인을 설치합니다 )**

![플러그인 설치](1.webp)

*플러그인 설치*

플러그인이 설치되면 프로젝트 디렉터리 우클릭을 하게 되면 아래와 같이 gitignore파일을 생성할 수 있도록 표시 됩니다.

![intellij gitignore 추가하기 이미지 2](2.webp)

제외 항목 설정 ( 이미지에 나오는 .gitignore File를 만들때 check 항목에 따라 default로 생성됩니다.)

![intellij gitignore 추가하기 이미지 3](3.png)
