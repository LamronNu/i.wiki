**Проект `/i/central-js`**

* Клонировать ветку test, главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B8-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%BE%D0%BC-%D0%B2-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B8)
<br>

* Скопировать `/i/central-js/server/config/local.env.sample.js` в `/i/central-js/server/config/local.env.js`<br>
(local.env.js - игнорируется в репозитории (в gitignore), потому просьба не заливать его туда)
<br>
**ВАЖНО:** Настройка умолчательно на работу с удаленным тестовым сервером (бєком с activiti) и специальный порт для поддержки дебаг-режима.<br>
Но Вы можете перенастроиться на свой локальный Tomcat-сервер(если решите и его установить), изменив эти параметры, например на такие:
  * ACTIVITI_PROT:'http',
  * ACTIVITI_HOST:'localhost',	
  * ACTIVITI_PORT: 9090
<br>
Или, можно поправить настройки портов своего Node-сервера, например:
  * DOMAIN: 'http://localhost:9000',
  * SERVER_PROTOCOL: 'http',
  * SERVER_PORT: '9000',
<br>

Собрать и запустить:<br>
**в Windows:**
- установить NodeJS (если его нет) с [nodejs.org](https://nodejs.org/download/)<br>
(обязательно запускать инсталляцию **с правами администратора**, иначе не будут ставиться пакеты NodeJS, из-за особенностей работы с симлинками в Windows)
- установить Ruby (если его нет) с [rubyinstaller.org](https://rubyinstaller.org) / [sass-lang.com](http://sass-lang.com/install) (тоже запускать инсталляцию с правами администратора); после инсталляции проверить, что он установлен, командой ruby –v; если необходимо, прописать путь в переменной среды PATH (например: `set PATH="C:\Ruby200-x64\bin;%PATH%"`, только укажите ваш путь)
- установить GIT (если его нет): [git-scm.com](http://git-scm.com/download/win)
(проверить, установлен ли, можно запустив cmd и введя команду: 'git --version')
- запустить `\i\central-js\_\_0_install_build_run.bat` (ctrl+c to stop)
- при следующих запусках `\i\central-js\_\_1_build_run.bat` (ctrl+c to stop)
- `\i\central-js\_\_build_run-debug.bat` для дебага серверной части
<br>

**в Linux:**
- запустить `/i/central-js/_/_0_install_build_run.sh` (ctrl+c to stop)
- при следующих запусках `/i/central-js/_/_build_run.sh` (ctrl+c to stop)
- `/i/central-js/_/_build_run-debug.sh` для дебага серверной части
<br>

**Теперь он запущен и доступен:**
[http://localhost:9000](http://localhost:9000)<br>
(если в конфиге поставите другой порт, то и тут поменяйте)

**ВАЖНО: Если проект собрался не корректно, и с портала исчезли стили, нужно поставить Unix-стиль окончания строк, т.е. выполнить в консоли: `git config --global core.autocrlf input` и переклонировать ветку.
(или, есть и более элегантные решения)
**