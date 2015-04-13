**How to set up development:**

_--pre installations:_ install https://nodejs.org/:

1. перейти по ссылке https://nodejs.org/ 
2. скачать в любую директорию и установить

_--proxy_configs:_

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

- Выкачиваем проект: git clone https://github.com/e-government-ua/dniprorada.git
- переходим в директорию cd portal-dniprorada
- устанавливаем bower proxy (ссылка для подробного описания http://bower.io/docs/config/#proxy):
- находим файл .bowerrc и добавляем две строки:
 * "proxy": "http://user_name:password@proxy.pbank.com.ua:8080",
 * "https-proxy": "http://user_name:password@proxy.pbank.com.ua:8080"
- в этой же директории открываем cmd (ctrl+o) и вводим  команды:
 * npm install
 * bower install
    
5.configurations in dev mode:
- перейти в директорию cd portal-dniprorada/server/config
- переименовать файл local.env.sample.js в local.env.js
- открыть файл и поменять настройки в зависимости от ваших локальных настроек, например:
  * ACTIVITI_PORT: 9090 or 8080 (порт в зависимости от того где поднят tomcat)
  * ACTIVITI_REST: 'wf-dniprorada/service',
  * #!!!!!!!  local.env.js is in gitignore, DO NOT ADD it repo

6.Запустить tomcat или команду maven

7.По завершению перейти в директорию portal-dniprorada , ввести команду:
grunt serve (ctrl+c to stop)

Портал ЗАПУЩЕН!!!

***

**How to build project:**

How to build project:
* git clone https://github.com/e-government-ua/dniprorada.git
* cd portal-dniprorada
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
        DIST='~/web/portal-dniprorada-'$DATE 
        rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress dist/ $USER_HOST:$DIST
        SSH_COMMAND='pm2 stop portal-dniprorada; pm2 delete portal-dniprorada; cd '$DIST'; npm install; pm2 start process.json; pm2 info portal-dniprorada'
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
        DIST='~/web/portal-dniprorada-'$DATE 
        rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress dist/ USER_HOST:$DIST 
        SSH_COMMAND='pm2 stop portal-dniprorada; pm2 delete portal-dniprorada; cd '$DIST'; npm install; pm2 start process.json; pm2 info portal-dniprorada'
        ssh $USER_HOST $SSH_COMMAND

