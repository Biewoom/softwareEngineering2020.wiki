## maven pom.xml setting
Add below dependencies
```xml
    <dependency>
      <groupId>com.sketch</groupId>
      <artifactId>com.sketch.4j</artifactId>
      <version>1.0.0</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/../com.sketchFix.test/lib/Sketch4J.jar</systemPath>
    </dependency>
    <dependency>
      <groupId>com.sketch</groupId>
      <artifactId>com.sketch.fix</artifactId>
      <version>1.0.0</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/../com.sketchFix.test/lib/SketchFix.jar</systemPath>
    </dependency>
    <dependency>
      <groupId>com.sketch</groupId>
      <artifactId>com.javaparse</artifactId>
      <version>1.0.0</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/../com.sketchFix.test/lib/javaparser-core-3.6.7.jar</systemPath>
    </dependency>
```
## Add TestCode
Add below testCode which is same as gzoltarTestCode to (/test/java/sketchFix/CalendarTest.java) and (/main/java/sketchFix/CalendarTest.java).

```java
    @Test
    public void testLeapYearGzoltar(){
        GregorianCalendar cal = new GregorianCalendar();
        cal.setLenient(true);

        cal.set(DAY_OF_MONTH, 31);
        cal.set(MONTH, 2);
        cal.set(YEAR, 159783600);

        assertTrue(cal.get(YEAR) + " should be a leap year", CalendarLogic.isLeapYear(cal));
    }
```
Add below 

## Add and amend SketchFix
According to previous Gzoltar's result.<br>
CalendarLogic line 11 ~ line 14 is suspicious.<br>

So, Add these line to patchGenerationRunner.java

![img](./img/PatchGenerator.png)

## Steps of SketchFix
1. Run PathGenerationRunner Class.<br>
    Then, It will generate candidates of sketch which will solve the error.<br> 
    **[Result]**
    
    ![img](./img/sketchFixResult.png)
2. Choose one of the candidates and copy and substitute existing CalendarLogic with the chosen code.

3. Then, Run sketch4JDriver to find solution.
    
## Result
Finally, we can find the solution!!<br>

![img](./img/FinalResult.png)

※ You could customize folder or class by amending SimpleConfig.txt

![img](./img/simpleConfig.png)