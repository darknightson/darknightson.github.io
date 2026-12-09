---
title: "빌드시 테스트 제외하기"
date: 2024-01-09 10:54:00 +0900
categories: [개발 도구, Gradle]
tags: ["gradle"]
description: "- Maven을 사용하는 경우 - Gradle를 사용하는 경우"
---

- Maven을 사용하는 경우

```bash
mvn package -Dmaven.test.skip=true
```

- Gradle를 사용하는 경우

```bash
gradle build -x test
```
