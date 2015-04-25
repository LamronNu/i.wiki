**Как продеплоить - How to set up development:**

_pre installations:_ install https://nodejs.org/:

1. перейти по ссылке https://nodejs.org/ 
2. скачать в любую директорию и установить

_proxy_configs:_

1.Открыть cmd:

* проверить установлен ли git:
* ввести команду git --version 
* если не установлен скачать и установить по ссылке: http://git-scm.com/download/win

2.(Если необходимо) Установить proxy следующими командами:

npm config set http-proxy http://user_name:password@proxy.pbank.com.ua:8080
npm config set https-proxy http://user_name:password@proxy.pbank.com.ua:8080
git config --global  http.proxy http://user_name:password@proxy.pbank.com.ua:8080
git config --global  https.proxy http://user_name:password@proxy.pbank.com.ua:8080

где:
user_name - логин, password - пароль

3.Далее вводим команды:
* npm install -g yo bower grunt-cli gulp
* npm install -g bower

4.checkout and run the code:

- Выкачиваем проект: git clone https://github.com/e-government-ua/i.git
- переходим в директорию cd dashboard-js
- устанавливаем bower proxy (ссылка для подробного описания http://bower.io/docs/config/#proxy):
- находим файл .bowerrc и добавляем две строки:
 * "proxy": "http://user_name:password@proxy.pbank.com.ua:8080",
 * "https-proxy": "http://user_name:password@proxy.pbank.com.ua:8080"
- в этой же директории открываем cmd (ctrl+o) и вводим  команды:
 * npm install
 * bower install
    
5.configurations in dev mode:
- перейти в директорию cd dashboard-js/server/config
- переименовать файл local.env.sample.js в local.env.js
- открыть файл и поменять настройки в зависимости от ваших локальных настроек, например:
  * ACTIVITI_PROT:'http',
  * ACTIVITI_HOST:'localhost',	
  * ACTIVITI_PORT: 9090 or 8080 (порт в зависимости от того где поднят tomcat)
  * ACTIVITI_REST: 'wf-dniprorada/service',
  * ACTIVITI_AUTH_BASIC:'Basic YWN0aXZpdGktbWFzdGVyOlVqaHRKbkV2ZiE='
  * ACTIVITI_SESSION_IDLE:'3000', 
  * ACTIVITI_SESSION_TIMEOUT:'3000',
  * ACTIVITI_SESSION_INTERVAL:'1000',
  * #!!!!!!!  local.env.js is in gitignore, DO NOT ADD it repo


FYI: локальные настройки для dashboard-js, файл server/config/local.env.js, для работы с ОБЩИМ тестовым сервером(чтоб не инсталлировать еще себе локально бэкэнд сервер):
    ACTIVITI_PROT: 'https',
    ACTIVITI_HOST: '52.17.126.64',
    ACTIVITI_PORT: 8080,
    ACTIVITI_REST: 'wf-dniprorada/service',
    ACTIVITI_AUTH_BASIC: 'Basic YWN0aXZpdGktbWFzdGVyOlVqaHRKbkV2ZiE='



6.Запустить tomcat или команду maven (mvn tomcat7:run)

7.По завершению перейти в директорию dashboard-js, ввести команду:
grunt serve (ctrl+c to stop)

8.Если необходимо отключить проверку самподписных сертификатов, то запускаем с флагом 
NODE_TLS_REJECT_UNAUTHORIZED="0", то есть так: NODE_TLS_REJECT_UNAUTHORIZED="0" grunt serve

9.Для дебага серверной части запускаем: grunt serve:debug, ждем когда в браузере откроется окно с остановленным выполнением кода на первой строке приложения
Дашбоард ЗАПУЩЕН!!!

***

**Как собрать проект - How to build project:**

How to build project:
* git clone https://github.com/e-government-ua/i.git
* cd dashboard-js
* grunt build

_создается папка dist_

* на web-сервере устанавливаем

https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps 

(команды https://github.com/Unitech/PM2/blob/master/ADVANCED_README.md )

* на ci-сервере непрерывной интеграции (jenkins, service codeship etc.)
генерируем ssh ключ
прописываем на web-сервере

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

* на ci-сервере непрерывной интеграции (jenkins, service codeship etc.)
  - генерируем ssh ключ
  - прописываем на web-сервере

* копируем папку dist на сервер и запускаем приложение с помощью pm2


команды под линукс :

	    USER_HOST=[username]@[host-address] 
        DATE=`date +%m.%d.%Y.%H-%M` 
        DIST='~/web/dashboard-js-'$DATE 
        rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress dist/ USER_HOST:$DIST 
        SSH_COMMAND='pm2 stop dashboard-js; pm2 delete dashboard-js; cd '$DIST'; npm install; pm2 start process.json; pm2 info dashboard-js'
        ssh $USER_HOST $SSH_COMMAND