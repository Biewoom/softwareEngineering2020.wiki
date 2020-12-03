## Beginning
we should make some jar files before we start.<br>
So, Go to root directory. and Do below command<br>
**mvn package**

Then, you should check whether you produce below file appropriately.<br>
**In Root directory**

![img](./img/packageResult.png)

## Add Maven pom.xml setting

Add dependencies
```xml
    <dependency>
      <groupId>com.gzoltar</groupId>
      <artifactId>com.gzoltar.agent</artifactId>
      <classifier>runtime</classifier>
      <version>1.7.3-SNAPSHOT</version>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>com.gzoltar</groupId>
      <artifactId>com.gzoltar.cli</artifactId>
      <version>1.7.3-SNAPSHOT</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/../com.gzoltar.cli/target/com.gzoltar.cli-1.7.3-SNAPSHOT-jar-with-dependencies.jar</systemPath>
    </dependency>
```

Add plug-in
```xml
      <plugin>
        <groupId>com.gzoltar</groupId>
        <artifactId>com.gzoltar.maven</artifactId>
        <version>1.7.2</version>
        <executions>
          <execution>
            <id>fl-report</id>
            <goals>
              <goal>fl-report</goal>
            </goals>
            <configuration>
              <granularity>line</granularity>
              <inclPublicMethods>true</inclPublicMethods>
              <inclStaticConstructors>true</inclStaticConstructors>
              <inclDeprecatedMethods>true</inclDeprecatedMethods>
              <flFamilies>
                <flFamily>
                  <name>sfL</name>
                  <formulas>
                    <formula>barinel</formula>
                    <formula>dstar</formula>
                    <formula>ochiai</formula>
                    <formula>tarantula</formula>
                    <!--<formula>...</formula>-->
                  </formulas>
                  <metrics>
                    <metric>rho</metric>
                    <metric>ambiguity</metric>
                    <metric>entropy</metric>
                    <!--<metric>...</metric>-->
                  </metrics>
                  <formatters>
                    <format implementation="com.gzoltar.report.fl.config.ConfigTxtReportFormatter" />
                    <format implementation="com.gzoltar.report.fl.config.ConfigHTMLReportFormatter">
                      <htmlViews>
                        <htmlView>sunburst</htmlView>
                        <htmlView>vertical_partition</htmlView>
                        <!--<htmlView>...</htmlView>-->
                      </htmlViews>
                    </format>
                  </formatters>
                </flFamily>
              </flFamilies>
            </configuration>
          </execution>
        </executions>
      </plugin>
```
Add sufire profile
```xml
  <profiles>
    <profile>
      <id>sufire</id>
      <activation>
        <property>
          <name>sufire</name>
        </property>
      </activation>
      <build>
        <plugins>
          <plugin>
            <groupId>com.gzoltar</groupId>
            <artifactId>com.gzoltar.maven</artifactId>
            <version>1.7.2</version>
            <dependencies>
              <dependency>
                <groupId>junit</groupId>
                <artifactId>junit</artifactId>
                <version>4.12</version>
              </dependency>
            </dependencies>
          </plugin>

          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.0.0-M3</version>
            <dependencies>
              <dependency>
                <groupId>org.apache.maven.surefire</groupId>
                <artifactId>surefire-junit47</artifactId>
                <version>3.0.0-M3</version>
              </dependency>
            </dependencies>
            <configuration>
              <testFailureIgnore>true</testFailureIgnore>
              <systemPropertyVariables>
                <gzoltar-agent.destfile>${project.build.directory}/gzoltar.ser</gzoltar-agent.destfile>
              </systemPropertyVariables>
              <properties>
                <property>
                  <name>listener</name>
                  <value>com.gzoltar.internal.core.listeners.JUnitListener</value>
                </property>
              </properties>
            </configuration>
          </plugin>
        </plugins>
      </build>
    </profile>
  </profiles>
```

## Add Gzoltar Test Code

We will use the result of fuzz test result.<br>
According to Fuzz testing result executed previous step.<br>
The Year value which cause problem is **159783600**.<br>
So, We will add below test code to existing CalenderTest.<br>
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

## Fault localization
Execute below commands.

- mvn clean test-compile
- mvn -P sufire gzoltar:instrument
- mvn -P sufire test
- cp -R target/gzoltar-backup-classes/* target/classes
- mvn gzoltar:fl-report

Then, you could get below result in target directory.

![img](./img/Gzoltar_Result.png)

## Figure out the result
There are four type of ranking csv files.<br>
Let look into one of them.

![img](./img/Gzoltar_result2.png)

As we can see, The most suspicious Fault line is **GregorianCalendar[line-11 ~ line-14]**

Remember these result, we will use it at sketchFix.