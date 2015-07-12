**Проект `/i/dashboard-js`**

* Клонировать ветку test, главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B8-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BE%D0%BC-%D0%B2-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B8)
<br>



* Скопировать `/i/dashboard-js/server/config/local.env.sample.js` в `/i/dashboard-js/server/config/local.env.js`<br>
(local.env.js - игнорируется в репозитории (в gitignore), потому просьба не заливать его туда)
<br>
**ВАЖНО:** Настройка умолчательно на работу с удаленным тестовым сервером (бєком с activiti) и специальный порт для поддержки дебаг-режима.<br>
Но Вы можете перенастроиться на свой локальный Tomcat-сервер(если решите и его установить), изменив эти параметры, например на такие:
  * ACTIVITI_PROT:'http',
  * ACTIVITI_HOST:'localhost',	
  * ACTIVITI_PORT: 9091
<br>
Или, можно поправить настройки портов своего Node-сервера, например:
  * SERVER_PROTOCOL: 'http',
  * SERVER_PORT: '9001',
<br>

Собрать и запустить:<br>
**в Windows:**
- установить NodeJS (если его нет) с: [nodejs.org](https://nodejs.org/download/)
<br>(обязательно запускать инсталляцию **с правами администратора**, иначе не будут ставиться пакеты NodeJS, из-за особенностей работы с симлинками в Windows)
<br>-Проверка его установленности: запуск cmd и ввод команды `node --version`;
- установить GIT (если его нет) с: [git-scm.com](http://git-scm.com/download/win)
<br>-Проверка его установленности: запуск cmd и ввод команды `git --version`;
- **запустить `\i\dashboard-js\_\_0_install_build_run.bat` (ctrl+c to stop)**
- при следующих запусках `\i\dashboard-js\_\_1_build_run.bat` (ctrl+c to stop)
- `\i\dashboard-js\_\_build_run-debug.bat` для дебага серверной части
<br>

**в Linux:**
- **запустить `/i/dashboard-js/_/_0_install_build_run.sh` (ctrl+c to stop)**
- при следующих запусках `/i/dashboard-js/_/_build_run.sh` (ctrl+c to stop)
- `/i/dashboard-js/_/_build_run-debug.sh` для дебага серверной части
<br>

**Теперь он запущен и доступен:**
[http://localhost:9001](http://localhost:9001)<br>
(если в конфиге поставите другой порт, то и тут поменяйте)

**ВАЖНО: Если проект собрался не корректно, и с портала исчезли стили, нужно поставить Unix-стиль окончания строк, т.е. выполнить в консоли: `git config --global core.autocrlf input` и переклонировать ветку.
(или, есть и более элегантные решения)
**


# Дополнительные опции (если необходимо):

- устанавливаем bower proxy (ссылка для подробного описания http://bower.io/docs/config/#proxy):
- находим файл. bowerrc и добавляем две строки:
 * "proxy": "http://user_name:password@proxy.com:8080",
 * "https-proxy": "http://user_name:password@proxy.com:8080"


# Установка проекта NodeJS (с компилированием) на web-сервере:

* устанавливаем сам сервер NodeJS: [инструкция](https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps) 

* в корне проекта выполняем: `grunt build`
(создается папка dist)

* копируем папку dist на сервер и запускаем приложение с помощью pm2 (команды под линукс).
<br>Пример:<br>
   sProject='dashboard-js'
   sHost=[username]@[host-address] 
   sDate=`date +%m.%d.%Y.%H-%M`
   sPathDist='~/web/'$sProject'-'$sDate
   rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" --progress dist/ $sHost:$sPathDist
   sCommandSSH='pm2 stop '$sProject'; pm2 delete '$sProject'; cd '$sPathDist'; npm install; pm2 start process.json; pm2 info '$sProject
   ssh $sHost $sCommandSSH
<br>(также останавливать и запускать сервер можно скриптами в проекте: `/_/_server_stop.sh` и `/_/_server_start.sh`)

* команды PM2: [Evironment-on-an-ubuntu-vps](https://github.com/Unitech/PM2/blob/master/ADVANCED_README.md)