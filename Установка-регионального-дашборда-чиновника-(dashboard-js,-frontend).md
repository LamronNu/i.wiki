**Проект `/i/dashboard-js`**

* Клонировать ветку test, главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/Project,-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC)
<br>

* Скопировать `/i/dashboard-js/server/config/local.env.sample.js` в `/i/dashboard-js/server/config/local.env.js`<br>
(local.env.js - игнорируется в репозитории (в gitignore), потому просьба не заливать его туда)
<br>
ВАЖНО: Конфиг настроен по умолчанию на работу с удаленным тестовым сервером. Вы можете его перенастроить на свой сервер(если также его установите), изменив эти параметры, например на такие значения:
  * ACTIVITI_PROT:'http',
  * ACTIVITI_HOST:'localhost',	
  * ACTIVITI_PORT: 9090 or 8080 (порт в зависимости от того где поднят tomcat)
(или, можно поправить себе настройки портов).
<br>

Собрать и запустить:<br>
**в Windows:**
- установить nodejs с сайта [nodejs.org](https://nodejs.org/download/)<br>
(обязательно запускать инсталляцию **с правами администратора**, иначе не будут ставиться пакеты NodeJS, из-за особенностей работы с симлинками в Windows)
- установить GIT, если его нет, по ссылке: http://git-scm.com/download/win
(проверить, установлен ли, запустив cmd и введя команду: 'git --version')
- запустить `\i\dashboard-js\_\_0_install_build_run.bat`
- при следующих запусках `\i\dashboard-js\_\_1_build_run.bat`
- `\i\dashboard-js\_\_build_run-debug.bat` для дебаг-режима
<br>

**в Linux:**
- запустить `/i/dashboard-js/_/_0_install_build_run.sh`
- при следующих запусках `/i/dashboard-js/_/_build_run.sh`
- `/i/dashboard-js/_/_build_run-debug.sh` для дебаг-режима
<br>

**Теперь он запущен и доступен:**
[http://localhost:9000](http://localhost:9000)<br>
(если в конфиге поставите другой порт, то и тут поменяйте)

**ВАЖНО: Если проект собрался не корректно, и с портала исчезли стили, нужно поставить Unix-стиль окончания строк, т.е. выполнить в консоли: `git config --global core.autocrlf input` и переклонировать ветку.
(или, есть и более элегантные решения)
**





**Как собрать проект - How to build project:**

How to build project:
* git clone https://github.com/e-government-ua/i.git
* cd dashboard-js
* grunt build

_создается папка dist_



3.Далее вводим команды:
* npm install -g yo bower grunt-cli gulp
* npm install -g bower

4.checkout and run the code:

- Выкачиваем проект: git clone https://github.com/e-government-ua/i.git
- переходим в директорию cd dashboard-js
- (Если необходимо) устанавливаем bower proxy (ссылка для подробного описания http://bower.io/docs/config/#proxy):
- (Если необходимо) находим файл .bowerrc и добавляем две строки:
 * "proxy": "http://user_name:password@proxy.pbank.com.ua:8080",
 * "https-proxy": "http://user_name:password@proxy.pbank.com.ua:8080"
- в этой же директории открываем cmd (ctrl+o) и вводим  команды:
 * npm install
 * bower install
    
5.configurations in dev mode:
- перейти в директорию cd dashboard-js/server/config
- переименовать файл local.env.sample.js в local.env.js. Внимание! Не добавляйте local.env.js в git.



7.По завершению перейти в директорию dashboard-js, ввести команду:
grunt serve (ctrl+c to stop)

9.Для дебага серверной части запускаем: grunt serve:debug, ждем когда в браузере откроется окно с остановленным выполнением кода на первой строке приложения


6.(Только для работы с локальным сервером) Запустить tomcat или команду maven (mvn tomcat7:run)





* на web-сервере устанавливаем

https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps 

* копируем папку dist на сервер и запускаем приложение с помощью pm2
команды под линукс :
   USER_HOST=[username]@[host-address] 
   DATE=`date +%m.%d.%Y.%H-%M`
   DIST='~/web/dashboard-js-'$DATE 
   rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress dist/ $USER_HOST:$DIST
   SSH_COMMAND='pm2 stop dashboard-js; pm2 delete dashboard-js; cd '$DIST'; npm install; pm2 start process.json; pm2 info dashboard-js'
   ssh $USER_HOST $SSH_COMMAND

vironment-on-an-ubuntu-vps
(команды https://github.com/Unitech/PM2/blob/master/ADVANCED_README.md )
