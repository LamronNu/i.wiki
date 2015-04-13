**Run wf-dniprorada with tomcat7-mav1. en-plugin**

1. Добавить в pom.xml plugin :

	    <plugin>
        <groupId>org.apache.tomcat.maven</groupId>
        <artifactId>tomcat7-maven-plugin</artifactId>
        <configuration>
        <port>8080</port>
        <path>/wf-dniprorada</path>
        <systemProperties>
        <com.sun.management.jmxremote.port>4000</com.sun.management.jmxremote.port>
        <spring.profiles.active>test</spring.profiles.active>
        </systemProperties>
        </configuration>
        </plugin>

2. Проект собираем командой tomcat7:run 
3. Переходим по урлу http://localhost:8080/wf-dniprorada/
