---
title: "Spring Boot plugin requires Gradle 6.8.x, 6.9.x, or 7.x. The current version is Gradle 6.1.1"
date: 2023-12-21 17:04:33 +0900
categories: [트러블슈팅]
tags: ["gradle version"]
description: "스프링 부트 플러그인이 Gradle 6.8.x, 6.9.x or 7.x를 요구하는데 현재 사용 중인 Gradle 버전이 6.1.1 이라는 문제가 있습니다. 이를 해결하기 위해서는 Gradle를 업그레이드 해야 합니다. Gradle를 업그래이드 하는 가장 간단한 방법은…"
media_subpath: /assets/img/posts/spring-boot-plugin-requires-gradle/
---

스프링 부트 플러그인이 Gradle 6.8.x, 6.9.x or 7.x를 요구하는데 현재 사용 중인 Gradle 버전이 6.1.1 이라는 문제가 있습니다. 이를 해결하기 위해서는 Gradle를 업그레이드 해야 합니다.

Gradle를 업그래이드 하는 가장 간단한 방법은 GradleWrapper를 사용하는 것입니다.

**gradle/warpper/gradle-wrapper.properties -\> 해당 파일에서 버전을 변경하고 gradle refresh 를 하면된다.**

![버전 수정](1.png)

*버전 수정*
