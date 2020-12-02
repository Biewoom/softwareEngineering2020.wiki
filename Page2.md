## ※ Test Class → GregorianCalendar

# 1. Fuzz testing

---

## → Fuzz testing을 실행하고, Failure 하나 발견 및 Repro

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/171cab6d-5900-4cd9-86f7-81b30c5e12f6/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/171cab6d-5900-4cd9-86f7-81b30c5e12f6/Untitled.png)

## → 수동으로 Testing code 만들기

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/005b3dfa-d83a-42d7-9d7a-c373ac794116/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/005b3dfa-d83a-42d7-9d7a-c373ac794116/Untitled.png)

# 2. Gzoltar 실행

---

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/366e6a0a-6bcd-4b4d-916b-d248dba9c4f7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/366e6a0a-6bcd-4b4d-916b-d248dba9c4f7/Untitled.png)

## →Test 결과

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e8fd761b-f24a-4b27-a441-5c5bd9c01b1d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e8fd761b-f24a-4b27-a441-5c5bd9c01b1d/Untitled.png)

## → Gzoltar report 생성

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f57f28e9-c09e-46dc-ab2b-1492c36c640b/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f57f28e9-c09e-46dc-ab2b-1492c36c640b/Untitled.png)

## → 4가지의 formula로 csv 파일 생성

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4315195a-c73e-4175-88b7-8176b415e8fb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4315195a-c73e-4175-88b7-8176b415e8fb/Untitled.png)

**결과: CalendarLogic의 Line 11, 12, 13, 14가 FaultLine일 확률이 높음**

# 3. SketchFix 사용

---

## → FaultLine을 수동으로 추가

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/857c0662-7ce0-408f-a754-d898cd17a84c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/857c0662-7ce0-408f-a754-d898cd17a84c/Untitled.png)

## → SimpleConfig 설정

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c10fabd6-d8a6-4288-b403-f96932dca518/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c10fabd6-d8a6-4288-b403-f96932dca518/Untitled.png)

## →SketchFix 생성

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e83f408e-a260-4f78-a6af-399022b2b327/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e83f408e-a260-4f78-a6af-399022b2b327/Untitled.png)

## → 최종 수정한 찾기 성공

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bc9b4f96-bbad-4a77-a387-78f077e1b4f1/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bc9b4f96-bbad-4a77-a387-78f077e1b4f1/Untitled.png)

# 3. 하면서 궁금한 점

---

1. Failures의 unique case들을 어떻게 자동으로 Junit test들로 만들 수 있는가?
2. Gzoltar에서는 4가지 test 결과 중에 어떤 것을 골라야 하는가?
3. Fault line과 Class를 어떻게 자동으로 SketchFix가 인식할 수 있을까?
4. Solution에 해당하는 Sketch를 어떻게 자동으로 고를 수 있는가?