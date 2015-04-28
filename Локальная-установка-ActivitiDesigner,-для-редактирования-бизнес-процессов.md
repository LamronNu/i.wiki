## Что такое активити? 
**Вэбинар с демонстрацией создания простейших моделей (на англ) - 
https://www.youtube.com/watch?v=0PV_8Lew3vg - презентация активити**



## Настройка Eclipse для ОС Windows + установка плагина activiti

**Тут находится готовый уже целостный предустановленный пакет, который достаточно скопировать и распаковать на диск "D:\" чтоб все приложения находились в каталоге "D:\e-gov\":
[4-ре архива, с преднастроенным эклипсом, джавой и мавеном для 32х и 64х разрядного Windows](https://www.dropbox.com/sh/u1rcot9rzjk6gsv/AAAiBN75AfXYMzbZ0PjmW80ba?dl=0)**

**Как альтернатива, можете сами глянуть как поставить:**

* https://www.youtube.com/watch?v=Hc9gZp7HNT0 - пример  установки, настройки и запуска

**Или поставить по мануалу:**

* Загрузите с https://eclipse.org/downloads/packages/release/juno/sr2  на локальный диск архив с Eclipse, в зависимости от разрядности ОС.

* Распакуйте архив.

*. Загрузите JDK1.7 с сайта http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html. Запустите инсталляцию и укажите путь для инсталляции, например C:\java.

![](http://i.imgur.com/qQp6BfR.png)

В установочной директории будет 2 папки: jre7 и jdk1.7.0_upd, где upd - номер update версии.

* Загрузите Maven  https://drive.google.com/file/d/0BydenhvN5xzeY3hIMG8tUVRpR0E/view?usp=sharing  на локальный диск и распакуйте архив.

* Загрузите apache-tomcat  https://drive.google.com/file/d/0BydenhvN5xzebzlEb0NyMVBuamc/view?usp=sharing на локальный диск и распакуйте архив.

* Установите системную переменную JAVA_HOME и M2_HOME

![](http://i.imgur.com/fzPQ1oh.png)

* Запустите eclipse.exe и выберите рабочую директорию при запуске.  

* Зайдите в приложении Window - Preferences - Git и выставьте в меню Projects и Synchronize пункты согласно скриншотам. Если нет пункта Git, то необходимо установить плагин для Eclipse (https://www.banym.de/eclipse/install-git-plugin-for-eclipse).

![](http://i.imgur.com/w5ZQjY9.png)

![](http://i.imgur.com/jdC6TTW.png)

![](http://i.imgur.com/OTuZO08.png)

* Установите плагин Activity. Перейдите в меню Eclipse Help - Install new software. В строке Work with пропишите http://activiti.org/designer/update. После этого выберите Activity BPMN Designer.

![](http://i.imgur.com/e2ijJrd.png)

 Если ничего не отобразится, значит плагин уже установлен. Чтобы это проверить установите пункт Hide items that are already install.

![](http://i.imgur.com/uxB6DP2.png)

* Настройте Java в разделе Installed JREs

![](http://i.imgur.com/IGfQPFS.png)

* Настройте Maven в разделе Installations, указав путь к директории с Maven

![](http://i.imgur.com/mt1Ipn7.png)

* Установите кодировку UTF-8

![](http://i.imgur.com/Bluye2f.png)

## Загрузка проекта с GitHub

* Перейдите File - Import - Git

![](http://i.imgur.com/k0c1rYi.png)

Выберите URI

![](http://i.imgur.com/KAYvKJK.png)

Введите URI проекта с вашими учетными данными от github.

![](http://i.imgur.com/8l2aDKh.png)

Выберите нужную ветку.

![](http://i.imgur.com/JBJEpll.png)

Укажите директорию, в которой будет проект (если нужно). 
Установите пункт Clone Submodules. 

![](http://i.imgur.com/Yt41U7L.png)

Когда перейдете в окно Select a wizard to use for importing projects, нажмите кнопку Cancel.

![](http://i.imgur.com/r1w31de.png)

Перейдите File - Import - Maven и выберите Existing Maven Projects.

![](http://i.imgur.com/7YbzMnu.png)

Выберите директорию с загруженным проектом.

![](http://i.imgur.com/jX9Qx9d.png)

Когда проект добавится в workspace, пересоберите его при помощи команды clean install.

![](http://i.imgur.com/Yjrkih7.png)

После того как собрался war файл, его нужно подложить в директорию ..\tomcat\webapps.
Для запуска томката необходимо завести пользователя с доступом к управлению развертыванием приложений на сервере. Отредактируйте файл ..\tomcat\conf\tomcat-users.xml.

![](http://i.imgur.com/UAWP5kM.png)

Запустите файл, ..\tomcat\bin\startup.bat, после чего перейдите в браузере по адресу http://localhost:8080 , где откроется стартовая страница tomcat.