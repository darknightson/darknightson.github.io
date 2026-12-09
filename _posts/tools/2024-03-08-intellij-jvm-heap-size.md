---
title: "IntelliJ JVM Heap 메모리 사이즈 변경"
date: 2024-03-08 18:08:43 +0900
categories: [개발 도구, IntelliJ]
tags: ["intellij vm heap"]
description: "프로젝트를 진행하다 보면 메모리 사이즈를 변경할 경우가 생깁니다. IntelliJ 에서는 JVM 옵션을 통해 IDE 자체의 힙 메모리 크기를 조정할 수 있으며, 이를 통해 IDE의 반응속도를 개선하고, 메모리 관련 오류를 방지할 수 있습니다. IntelliJ에서 직접…"
media_subpath: /assets/img/posts/intellij-jvm-heap-size/
---

프로젝트를 진행하다 보면 메모리 사이즈를 변경할 경우가 생깁니다. IntelliJ 에서는 JVM 옵션을 통해 IDE 자체의 힙 메모리 크기를 조정할 수 있으며, 이를 통해 IDE의 반응속도를 개선하고, 메모리 관련 오류를 방지할 수 있습니다.

## IDEA Help 메뉴를 통해 변경하기

IntelliJ에서 직접 메모리 설정을 변경하는 가장 간단한 방법은 다음과 같습니다.

**Help \> Change Memory Settings 선택**

![IntelliJ JVM Heap 메모리 사이즈 변경 이미지 1](1.png)

**Maximum Heap Size 변경**

![IntelliJ JVM Heap 메모리 사이즈 변경 이미지 2](2.png)

## 프로젝트 별로 vm을 설정

**Edit Configurations \> 프로젝트 선택 \> Modify option 선택 \> Add VM options 클릭**

![IntelliJ JVM Heap 메모리 사이즈 변경 이미지 3](3.webp)

![IntelliJ JVM Heap 메모리 사이즈 변경 이미지 4](4.webp)

위와 같이 변경 후 인텔리제이 우측 하단 우클릭을 하여 메모리 상태 표시

![IntelliJ JVM Heap 메모리 사이즈 변경 이미지 5](5.png)
