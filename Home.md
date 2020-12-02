**1. 세팅 및 세팅 중 막혔던 점**

---

**하면서 막혔던 점**

- Tutorial 에서 Maven POM에 대한 설명이 자세히 적혀있지 않아 세팅에서 시간이 조금 걸렸습니다.
- mvn jqf:fuzz과 mvn jqf:repro 등의 JQF plugin의 command에 익숙하지 않아 헤맸습니다.

**프로젝트 구조**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/17dee8a2-ef1b-44cc-8bba-1e7fd8b13af3/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/17dee8a2-ef1b-44cc-8bba-1e7fd8b13af3/Untitled.png)

**POM**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>tutorial</artifactId>
    <version>1.0-SNAPSHOT</version>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.17</version>
            </plugin>

            <plugin>
                <groupId>edu.berkeley.cs.jqf</groupId>
                <artifactId>jqf-maven-plugin</artifactId>
                <version>1.6</version>
            </plugin>
        </plugins>
    </build>
    <dependencies>

        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>edu.berkeley.cs.jqf</groupId>
            <artifactId>jqf</artifactId>
            <version>1.6</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>edu.berkeley.cs.jqf</groupId>
            <artifactId>jqf-fuzz</artifactId>
            <version>1.6</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>com.pholser</groupId>
            <artifactId>junit-quickcheck</artifactId>
            <version>0.4</version>
            <type>pom</type>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>com.pholser</groupId>
            <artifactId>junit-quickcheck-generators</artifactId>
            <version>0.7</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>com.pholser</groupId>
            <artifactId>junit-quickcheck-core</artifactId>
            <version>0.9</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

</project>
```

**Test class  해결법**

- 개념상 Fuzz Test class들은 src package에 있으며 안되고 아래와 같이 test 폴더에 있어야 합니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3ee110aa-60ed-4409-9191-47cc13d77f8e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3ee110aa-60ed-4409-9191-47cc13d77f8e/Untitled.png)

- 근데 소스코드를 만들고 가이드 대로 cmd에서 아래와 같이 실행하면 아래와 같이 Error가 뜹니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b794e7e1-e0a3-4d61-a26d-b4597247f3de/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b794e7e1-e0a3-4d61-a26d-b4597247f3de/Untitled.png)

- 이는 mvn: jqf plugin이 classpath에 test class의 바이트 코드를 찾기 때문입니다.
- 이 때, 아래의 Maven test를 실행하면

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5a5282f7-fe3a-4939-a3aa-b3090a1dc1f5/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5a5282f7-fe3a-4939-a3aa-b3090a1dc1f5/Untitled.png)

- 아래와 같이 Target 폴더(classpath)에 Compiled 된 test-class들이 생성됩니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00793848-c7bd-449a-aebf-d79227395674/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00793848-c7bd-449a-aebf-d79227395674/Untitled.png)

- 그 후 다시 실행하면 튜토리얼 처럼 정상적으로 실행됩니다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6fee8e24-284c-4ddc-b89a-dcae756070dd/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6fee8e24-284c-4ddc-b89a-dcae756070dd/Untitled.png)

# 2. 버그 발견 및 테스트 결과

---

**testLeapYear 결과**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16d76108-035a-4ebd-9f3f-42432e8faee7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/16d76108-035a-4ebd-9f3f-42432e8faee7/Untitled.png)

- **mvn jqf:repro로 찾은 Failure: 88449600은 윤년이 되어야 하는데 Logic이 못 찾았습니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c38bfe3e-43ff-42f8-bc2c-a786bd377c82/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c38bfe3e-43ff-42f8-bc2c-a786bd377c82/Untitled.png)

**testCompare 결과**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/caa82219-25b3-45a5-b71d-63c12f42295f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/caa82219-25b3-45a5-b71d-63c12f42295f/Untitled.png)

- **mvn jqf:repro를 통해 찾아낸 Failure: TimeZone이 다르면 결과값이 제대로 안나옵니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/71019640-9f71-4246-a8b6-8726cd601719/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/71019640-9f71-4246-a8b6-8726cd601719/Untitled.png)

# 3. 수정한 코드

---

**testLeapYear - Logic에서 400년 마다 윤년이라는 로직을 추가했습니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1bb37256-de44-4c57-b10f-84223b43f639/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1bb37256-de44-4c57-b10f-84223b43f639/Untitled.png)

- **수정된 결과 - Failure이 하나도 없습니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81960cc1-395c-4d80-9b28-deaae7a5c1b0/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81960cc1-395c-4d80-9b28-deaae7a5c1b0/Untitled.png)

**testCompare - Test에 AssumeTrue로 같은 Timezone만 나오게 했습니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/538ac8c1-b5e6-4c02-8d95-d068efcf67a6/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/538ac8c1-b5e6-4c02-8d95-d068efcf67a6/Untitled.png)

- **수정된 결과 - Failure이 하나도 없습니다.**

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0e5e2c4b-dc6b-4607-a2b1-7316358a0983/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0e5e2c4b-dc6b-4607-a2b1-7316358a0983/Untitled.png)

# 4. 수행 중 의문점

---

**아래와 같은 의문점이 생겼습니다.**

- Customized 된 Generator 를 만들 때, 제대로 랜덤값 범위를 예측하지 못하면 어떡하나?
- Generator와 Test를 Logic 작성 후에 적어야 하나? 아니면 Logic 전에 작성해야 하나?
- Test case를 얻기 위한 JUnit의 assume과 assert는 어떻게 작성해야 하나?

    [Test코드를 작성할 때 Assumption을 너무 세세하게 주면 아래와 같은 문제점이 생깁니다.]

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ca12da1-ca32-49ed-b909-daf0db767cfb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ca12da1-ca32-49ed-b909-daf0db767cfb/Untitled.png)