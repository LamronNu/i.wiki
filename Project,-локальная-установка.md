**Для прямой установки /i/central-js:**
Вначале скопировать /i/central-js/server/local_config_sample.js в /i/central-js/server/local_config.js (можно еще под себя поправить настройки портов в копии). И далее:<br>

**в Windows:**
- запустить /i/central-js/0_install_build_start.bat
(дальше достаточно будет закрывать окно и запускать /i/central-js/1_build_start.bat)
- по завершению появится в конце что-то типа:
Running "express:dev" (express) task
Starting background Express server
Debugger listening on port 5858
Express server listening on 8443
Running "watch" task

**в Linux:**
- запустить /i/central-js/__build_start.sh
(дальше можно будет использовать запустить /i/central-js/__build_restart.sh)

**После чего можно заходить(если в конфиге поставите другой порт, то и тут поменяйте):**
[http://localhost:8443](http://localhost:8443)


**Через `виртуальную среду`:**
# Зачем?
- с минимальными усилиями "пощупать" проект живьем. Особенно полезно новоприбывшим и тестировщикам.
- избежать необходимости настройки "чужой" среды, и в то же время получить целострую систему - например, фронт-ендщик может получить локально готовый работающий бек-енд и сконцентрироватся на своей части.
- "дешево и сердито" опробовать какие-то изменения, пользуясь лишь "блокнотом". Для долговременной работы не очень, но новичкам начать может быть полезно.

# Как?
Для Windows это очень просто:
https://youtu.be/9RkfcR_mrj0 - Первая часть
https://youtu.be/OJWUnXOqgUY - Вторая часть (развертывания  локального окружения)

Или:
- Установить Vagrant: http://docs.vagrantup.com/v2/installation/index.html Внимание пользователям Ubuntu - предпочтительнее скачать пакет именно с сайта, т.к. бывали случаи, когда в Ubuntu'овском репозитории была устаревшая версия, не могущая скачать образ с текущей версии Vagrant Cloud.
- Установить VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Если еще не сделали этого - (установить git), (только для windows выполнить git config --global core.autocrlf input - эсли исходники уже выкачаны придется очистить директорию и выкачать снова) выкачать с гитхаба исходники проекта https://github.com/e-government-ua/i
и перейти в ветку test
- находясь в корневой папке проекта в терминале выполнить `vagrant up`
- пойти попить кофе. Vagrant-у нужно много чего скачать и запустить. Ориентировочная продолжительность - 10 - 15 минут первый раз, 7..8 минут последующие (когда базовый образ Ubuntu уже скачан). Зависит от скорости интернета.
- Теперь у вас в VirtualBox запущена виртуалка, в которой поднят проект. Вы можете делать следующие прикольные вещи:
  - открыть админку проекта wf-dniprorada - в браузере зайти на http://192.168.10.10:8080/wf-dniprorada (для удобства можно воспользоватся виртуальным хостом http://e-gov-ua.dev/wf-dniprorada/)
  - открыть центральный портал - в браузере зайти на https://192.168.10.10:8443/ (http://e-gov-ua.dev/)
  - открыть админку - в браузере зайти на http://192.168.10.10:9000/ (http://admin.e-gov-ua.dev/)
  - зайти по ssh на виртуалку: `vagrant ssh` (windows через putty или аналог 192.168.10.10,  login: vagrant , pass: vagrant)

# Что если...
## В любой непонятной ситуации ...
    $ vagrant destroy
    $ vagrant up
Таким образом можно начать с чистого листа

## сделал, а wf-dniprorada все равно не работает
Бывает. Проект быстро меняется, и вы можете попасть на неудачный момент, когда что-то сломана. Нужно посмотреть логи Томкета и понять, что же именно произошло:

    $ vagrant ssh
    Welcome to Ubuntu 14.04.2 LTS (GNU/Linux 3.13.0-49-generic i686)
    ...
    vagrant@vagrant-ubuntu-trusty-32:~$ cd /opt/apache-tomcat-8.0.21/logs
    vagrant@vagrant-ubuntu-trusty-32:/opt/apache-tomcat-8.0.21/logs$ less catalina.out 

## сделал, а central-js (центральный портал), dashboard-js (админка) все равно не работает. 

    $ vagrant ssh
    screen -r central-js или screen -r dashboard-js  откроется вывод grunt с вероятной ошибкой (detach screen ctrl+a+d) или 
    cd /project/central-js
    grunt --debug

    для dashboard-js
    cd /project/dashboard-js
    grunt serve --debug

## Я вытянул свежий код и хочу чтоб он подхватился

    $ vagrant up  
    если выключено было через vagrant halt !!! запустит скрипты обновления (wf-dniprorada, central-js, dashboard-js не очень быстро но все обновится)

## А можно ускорить предидущий пункт?
(обновит только wf-dniprorada) Как правило, можно сделать инкрементальную сборку бекенда (mvn install) вместо полной пересборки (mvn clean install):

    $ vagrant ssh
    Welcome to Ubuntu 14.04.2 LTS (GNU/Linux 3.13.0-49-generic i686)
    ...
    vagrant@vagrant-ubuntu-trusty-32:~$ /project/scripts/update_wf_fast.sh 
## Я хочу временно погасить виртуалку, но не хочу потом создавать ее с нуля

    $ vagrant suspend  
    если работаете с central-js, dashboard-js лутше выключайте через vagrant halt (есть баг выхода с режима паузы при котором некоторые апи реквесты на сервер перестают работать )

Когда виртуалка снова понадобится:

    $ vagrant up

Полная инициализация выполнятся не будет, поэтому виртуалка поднимется за 15-20 секунд. (если выключали halt будет дольше)

# Детали имплементации
- Папка проекта расшарена между виртуалкой и основной машиной. В виртуалке она доступна в `/project`.
- В проекте https://github.com/e-government-ua/vagrant содержится альтернативная конфигурация системы. Более сложная, зато более универсальная.