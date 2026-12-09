---
title: "String Join 문자열 합치기"
date: 2024-04-09 16:52:39 +0900
categories: [Java, Java 기초]
tags: ["문자열 합치기"]
description: "자바 String 문자열 합치기입니다. 과거에는 loop를 돌면서 문자열을 합치는 경우 마지막 문자에 대해서 로직이 복잡하게 들어가야 되었는데요. JAVA11 부터 제공되는 join 메서드를 통해 문자열을 쉽게 합칠수 있습니다."
---

자바 String 문자열 합치기입니다. 과거에는 loop를 돌면서 문자열을 합치는 경우 마지막 문자에 대해서 로직이 복잡하게 들어가야 되었는데요. JAVA11 부터 제공되는 join 메서드를 통해 문자열을 쉽게 합칠수 있습니다.

```java
public class StringJoinExam {

    public static void main(String[] args) {
        List<String> strings = List.of("Java", "is", "cool");

        String result = String.join("-", strings);
        System.out.println("result = " + result);
    }
}
```
