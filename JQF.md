## Maven pom.xml setting.
we should add dependency about JQF and pholser
```xml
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
```
we should add plug-in about jqf
```xml
      <plugin>
        <groupId>edu.berkeley.cs.jqf</groupId>
        <artifactId>jqf-maven-plugin</artifactId>
        <version>1.6</version>
      </plugin>
```

## Add CalendarGenerator and CalendarTest.
we should make CalendarGenerator and CalendarTest on below path.(test/java/calendar)
![img](./img/FuzzTesting.png)

**CalendarGenerator.java**
```java
import java.util.TimeZone;

import com.pholser.junit.quickcheck.generator.GenerationStatus;
import com.pholser.junit.quickcheck.generator.Generator;
import com.pholser.junit.quickcheck.random.SourceOfRandomness;


import static java.util.GregorianCalendar.*;
import java.util.GregorianCalendar;



public class CalendarGenerator extends Generator<GregorianCalendar> {

    public CalendarGenerator() {
        super(GregorianCalendar.class);
    }

    @Override
    public GregorianCalendar generate(SourceOfRandomness randomness, GenerationStatus generationStatus) {
        GregorianCalendar cal = new GregorianCalendar();
        cal.setLenient(true);

        cal.set(DAY_OF_MONTH, randomness.nextInt(31) + 1);
        cal.set(MONTH, randomness.nextInt(12) + 1);
        cal.set(YEAR, randomness.nextInt(cal.getMinimum(YEAR), cal.getMaximum(YEAR)));
        if (randomness.nextBoolean()){
            cal.set(HOUR, randomness.nextInt(24) );
            cal.set(MINUTE, randomness.nextInt(60));
            cal.set(SECOND, randomness.nextInt(60));
        }

        String[] allTzids = TimeZone.getAvailableIDs();
        String tzid = randomness.choose(allTzids);
        TimeZone tz = TimeZone.getTimeZone(tzid);

        cal.setTimeZone(tz);

        return cal;
    }
}
```

**CalendarTest.java**

```java
package calendar;

import com.pholser.junit.quickcheck.*;
import com.pholser.junit.quickcheck.generator.*;
import edu.berkeley.cs.jqf.fuzz.Fuzz;
import edu.berkeley.cs.jqf.fuzz.JQF;
import org.junit.Test;
import org.junit.runner.RunWith;

import java.util.Calendar;
import java.util.Collections;
import java.util.GregorianCalendar;
import java.util.List;

import static java.util.GregorianCalendar.*;
import static org.junit.Assert.assertTrue;
import static org.junit.Assume.assumeFalse;
import static org.junit.Assume.assumeTrue;

@RunWith(JQF.class)
public class CalendarTest {

    @Fuzz
    public void testLeapYear(@From(CalendarGenerator.class) GregorianCalendar cal){
        assumeTrue(cal.get(MONTH) == FEBRUARY);
        assumeTrue(cal.get(DAY_OF_MONTH) == 29);

        assertTrue(cal.get(YEAR) + " should be a leap year", CalendarLogic.isLeapYear(cal));
    }

    @Fuzz
    public void testCompare(@Size(max=100) List<@From(CalendarGenerator.class) GregorianCalendar> cals){
        Collections.sort(cals, CalendarLogic::compare);

        for (int i=1; i < cals.size(); i++){
            Calendar c1 = cals.get(i-1);
            Calendar c2 = cals.get(i);

            assumeFalse(c1.equals(c2));
            assumeTrue(c1.getTimeZone().equals(c2.getTimeZone()));

            assertTrue(c1 + " should be before " + c2, c1.before(c2));
        }
    }

}

```
## Fuzzing and Reproducing.
1. Compile test code with below command.<br>
    **mvn compile test**
2. Fuzz with this command<br>
    **mvn jqf:fuzz -Dclass=calendar.CalendarTest -Dtime=2m -Dmethod=testLeapYear**<br>
    
    **[Result]**
    
    ![img](./img/fuzzTestResult.png)
3. Reproduce error this command<br>
    **mvn jqf:repro -Dclass=calendar.CalendarTest -Dmethod=testLeapYear -Dinput=target/fuzz-results/calendar.CalendarTest/testLeapYear/failures/id_000000**

## Figure out which input make problem.
If you fuzz testing properly, you would get below result.<br>
![img](./img/reproduceResult.png)

the value of input could be different(= 159783600 is not fixed)
Please remember this value.