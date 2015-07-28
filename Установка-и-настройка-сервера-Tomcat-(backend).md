**Запуск wf-central и/или wf-region с помощью Maven**

1. Убедиться, что в блоках plugin у _wf-central/pom.xml_ i _wf-region/pom.xml_ проставлены неконфликтные порты для локального запуска:

```
<plugin>
    <groupId>org.apache.tomcat.maven</groupId>
    <artifactId>tomcat7-maven-plugin</artifactId>
    <configuration>
        <port>8081</port> <!-- и 8080 для wf-central -->
        <path>/wf-region</path>
        <systemProperties>
            <com.sun.management.jmxremote.port>4000</com.sun.management.jmxremote.port>
            <spring.profiles.active>local</spring.profiles.active>
        </systemProperties>
    </configuration>
</plugin>
```

2. Проект собираем командой mvn tomcat7:run 

3. Переходим по урлу http://localhost:8081/wf-region/

***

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

***

**Tomcat Web Application Manager**

**Вариант № 1:**

Использовать maven и встроенный tomcat,а именно команду:

http://tomcat.apache.org/maven-plugin-2.0/tomcat7-maven-plugin/plugin-info.html

команда tomcat7:run

**Вариант № 2:**

Для быстрого старта wf-dniprorada можно использовать Tomcat Web Application Manager:

1. После установки tomcat :
   - проверить в  каталоге webapps/ должны быть проекты: host-manager, manager.
   - в  каталоге ../conf в файле tomcat-users.xml раскомментарить role и user и добавить роль manager-gui:
  <user username="tomcat" password="tomcat" roles="tomcat,manager-gui"/>
   - **P.S.** Если нет проектов host-manager, manager, то скачать и подложить в нужную директорию.

2. После локального запуска Tomcat (bin/sartup.bat) перейти по ссылке:
http://localhost:8080/manager/html/

3. Откроется окно, в нем нужно задеплоить  wf-dniprorada.war:
   - в разделе WAR file to deploy выбираем war-ик (директория: ..//target/wf-dniprorada.war) и нажимаем Deploy
   - окне Applications добавится диретория /wf-dniprorada переходим по ней и мы в активити
   
**Ссылка для дополнительной информации:**
http://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html

**P.S.**  в версии apache-tomcat-7.0.59-windows-x64 уже встроенный manager