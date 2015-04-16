## Настройка Eclipse для ОС Windows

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