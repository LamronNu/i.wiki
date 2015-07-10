**Проект `/i/central-js`**

* Клонировать ветку test, главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/Project,-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC)
<br>

* Скопировать `/i/central-js/server/config/local.env.sample.js` в `/i/central-js/server/config/local.env.js`<br>
(можно, в копии, поправить себе настройки портов).
<br>

Собрать и запустить:<br>
**в Windows:**
- установить nodejs с сайта [nodejs.org](https://nodejs.org/download/)<br>
(обязательно запускать инсталляцию **с правами администратора**, иначе не будут ставиться пакеты NodeJS, из-за особенностей работы с симлинками в Windows)
- запустить `\i\central-js\_\_0_install_build_run.bat`
- при следующих запусках `\i\central-js\_\_1_build_run.bat`
- `\i\central-js\_\_build_run-debug.bat` для дебаг-режима
<br>

**в Linux:**
- запустить `/i/central-js/_/_0_install_build_run.sh`
- при следующих запусках `/i/central-js/_/_build_run.sh`
- `/i/central-js/_/_build_run-debug.sh` для дебаг-режима
<br>

**Запущенный портал теперь доступен:**
[http://localhost:9000](http://localhost:9000)<br>
(если в конфиге поставите другой порт, то и тут поменяйте)

**ВАЖНО: Если проект собрался не корректно, и с портала исчезли стили, нужно поставить Unix-стиль окончания строк, т.е. выполнить в консоли: `git config --global core.autocrlf input` и переклонировать ветку.
(или, есть и более элегантные решения)
**
