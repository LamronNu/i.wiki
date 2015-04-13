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

**Configuring Tomcat With Eclipse**

1. Создадим проект в eclipse для более удобной работы с сервером Tomcat:
 - **File->new-> Other->Server->Server**
 - выбираем **Apache ->** свою версию **tomcat->** указываем директорию установленного локально **tomcat и jre-> Finish**

2. Настройки:
 - **Window-ShowView-Server-Server**
 - Правой кнопкой - **Properties - Generel-SwitchLocation-Applay-ok**
 - Двойной щелчок по серверу и в открывшемся окне выберем:
    - Use Tomcat Installation
    - Deploy path - путь к папке webapp
 - в разделе **Server Options** отмечаем три первых галочки
 - open launch configuration -> Arguments-> Vm arguments-> доставляем системную переменную -**Dspring.profiles.active="test"**

3. Запуск Tomcata:
 - Правой кнопкой - Start
 - Переходим по ссылке http://localhost:8080/manager/html и деплоим варник проекта

Для того чтобы заново варник после изменений каких то задеплоить, тушитиь сервер не обязательно, просто в manager нажимаем Undeploy и заново Deploy


