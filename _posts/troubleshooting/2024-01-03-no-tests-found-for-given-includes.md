---
title: "Execution failed for task ':test'.> No tests found for given includes: [TDD.CalculatorTest.calculatePlusTest](--tests filter)"
date: 2024-01-03 14:44:49 +0900
last_modified_at: 2024-01-03 14:45:11 +0900
categories: [트러블슈팅]
tags: ["java", "tdd"]
description: "테스트 실행 도중 아래와 같은 에러를 만나면 인텔리제 옵션을 수정해보자 Execution failed for task ':test'. \\ No tests found for given includes: \\TDD.CalculatorTest.calculatePlusTest\\…"
media_subpath: /assets/img/posts/no-tests-found-for-given-includes/
---

테스트 실행 도중 아래와 같은 에러를 만나면 인텔리제 옵션을 수정해보자 Execution failed for task ':test'. \> No tests found for given includes: \[TDD.CalculatorTest.calculatePlusTest\](--tests filter)

Build, Execution, Deployment -\> Build Tool -\> Gradle 메뉴로 이동

우측 Run tests using -\> Intellij IDEA 로 변경 후 apply ok

![Execution failed for task ':test'.\> No tests found for given includes: \[TDD.CalculatorTest.calculatePlusTest\](--tests filter) 이미지 1](1.png)
