# Как начать работу с помощью Vagrant на Windows

Если используется связка Vagrant+Virtualbox, для начала нужно применить костыль для поддержки длинных путей к файлам в хост-машине на Windows, иначе пакеты NodeJS не будут ставиться.

Открываем файл 

`C:\HashiCorp\Vagrant\embedded\gems\gems\vagrant-.7.2\plugins\providers\virtualbox\driver\version_4_3.rb`

В районе 495-510 строк меняем 

`folder[:hostpath]`

на

`'\\\\?\\' + folder[:hostpath].gsub(/[\/\\]/,'\\')]`

Клонируем себе ветку test главного репозитория [любым удобным способом](https://github.com/e-government-ua/i/wiki/Project,-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC), открываем файл central-js\server\config.js и меняем там в 4 строке https на http для удобства, иначе придётся генерировать локальные сертификаты. Этот файл коммитить потом не нужно :)

Открываем командную строку **с правами администратора**, если открыть с правами обычного юзера, мы не сможем ставить пакеты NodeJS из-за отсутствия поддержки симлинков в Windows (очередной костыль).

Переходим в командной строке в папку central-js и поехали:

`vagrant up`

`vagrant ssh`

`cd /vagrant`

`npm install`

`cd client`

`bower update`

`npm install`

`grunt debug`

`cd ..`

`grunt`

Теперь локальный сервер фронтенда запущен, переходим в браузере на http://localhost:8443 и работаем.