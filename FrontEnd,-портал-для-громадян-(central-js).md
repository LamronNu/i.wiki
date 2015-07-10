**Центральный портал для граждан `/i/central-js`**

* Клонировать ветку test, главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/Project,-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC)
<br>

* Скопировать `/i/central-js/server/config/local.env.sample.js` в `/i/central-js/server/config/local.env.js`<br>
(можно, в копии, поправить себе настройки портов).<br>

<br>

**Для прямой установки:**<br>

Далее:<br>
**в Windows:**
- установить nodejs с сайта [nodejs.org](https://nodejs.org/download/)
- запустить `\i\central-js\_\_0_install_build_run.bat`
- при следующих запусках `\i\central-js\_\_1_build_run.bat`
- `\i\central-js\_\_build_run-debug.bat` для дебаг-режима
<br>

**в Linux:**
- запустить `/i/central-js/_/_0_install_build_run.sh`
- при следующих запусках `/i/central-js/_/_build_run.sh`
- `/i/central-js/_/_build_run-debug.sh` для дебаг-режима
<br>

**После чего можно заходить:**
[http://localhost:9000](http://localhost:9000)<br>
(если в конфиге поставите другой порт, то и тут поменяйте)


**Для автоматической установки через Vagrant:**<br>

# на Windows
Відкриваємо командний рядок **з правами адміністратора**, якщо відкрити з правами звичайного користувача, ми не зможемо ставити пакети NodeJS через особливості роботи із симлінками в Windows (черговий костиль).

Переходимо в командному рядку в папку central-js і поїхали:

`vagrant up`

`vagrant ssh`

`cd /vagrant`

`npm install`

`cd client`

`bower install`

`npm install`

`grunt debug`

`cd ..`

`grunt`

Тепер локальний сервер фронтенду запущено, переходимо в браузері на http://localhost:8443 і працюємо.

P.S. Якщо проект некоректно будується, тобто з порталу зникли стилі і всяке таке, треба поставити Unix-стиль закінчень рядків, себто виконати в консолі 

`git config --global core.autocrlf input`

 і переклонувати репозиторій. В принципі, можна використовувати більш елегантне рішення цієї проблеми, кому як дозволяє досвід.