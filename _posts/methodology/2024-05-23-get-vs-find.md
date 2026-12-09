---
title: "get vs find"
date: 2024-05-23 16:58:10 +0900
categories: [개발 방법론, 클린 코드]
tags: ["클린 코드"]
description: "조회 메서드 이름을 지을 때 주로 get, find를 사용합니다. 이 둘은 명확한 차이가 존재합니다. return type이 T 인 경우 (일반적으로 데이터가 없을 시 exception 을 throw 합니다.) getReferenceById return type이 Op…"
media_subpath: /assets/img/posts/get-vs-find/
---

조회 메서드 이름을 지을 때 주로 get, find를 사용합니다. 이 둘은 명확한 차이가 존재합니다.

## get

return type이 T 인 경우 (일반적으로 데이터가 없을 시 exception 을 throw 합니다.)

![getReferenceById](1.png)

*getReferenceById*

## find

return type이 Optional\<T\> 인 경우

![findById](2.png)

*findById*
