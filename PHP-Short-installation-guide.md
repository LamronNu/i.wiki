##  Гайд по встановленню повноцінного локального веб-сервера для розробки на PHP на Ubuntu (Debian-like) системах 

**Встановлюємо веб сервер та Php**

У мене локально встановлені nginx + php-fpm різниця apache + php для локальної машини хіба що в налаштуванні віртуального хосту.  [Встановити](https://www.google.com.ua/search?client=ubuntu&channel=fs&q=ubuntu+install+nginx+php-fpm&ie=utf-8&oe=utf-8&gfe_rd=cr&ei=ALAuVd6uK6Kt8wfbs4HwBw) 

**"Витягуємо" код з репозиторію** 

mkdir -p ~/project/e-government-ua

cd project/e-government-ua

git clone https://github.com/e-government-ua/i.git .

git checkout test

**встановлюємо composer та встановлюємо залежності**

[composer](https://www.google.com.ua/search?client=ubuntu&channel=fs&q=ubuntu+install+composer&ie=utf-8&oe=utf-8&gfe_rd=cr&ei=BrQuVePpIaOt8wf-i4CICA#channel=fs&q=ubuntu+install+composer)

cd portal-php/application/

composer.phar update

якщо обірветься з помилкою Package yiisoft/jquery is abandoned. запустіть `composer.phar global require "fxp/composer-asset-plugin"`  і повторіть composer.phar update

**Налаштовуємо віртуальних хост веб сервера**

cd /etc/nginx/sites-available/

sudo nano e-gov-php.local

server {

        listen   80;
        root /home/USER_NAME/project/e-government-ua/portal-php/public_html;
        server_name e-gov-php.local;
        index       index.php;

        location / {
                try_files $uri $uri/ /index.php?$args;
        }

        location ~ .php$ {
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                # fastcgi_pass 127.0.0.1:9000; залежить від налаштувань php-fpm
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
}


cd /etc/nginx/sites-enabled/

sudo ln -s /etc/nginx/sites-available/e-gov-php.local

sudo nano /etc/hosts

Додаємо в кінець файла

`127.0.1.1       e-gov-php.local`

sudo service nginx restart

Відкриваємо  e-gov-php.local 

Доповнюйте ... 

## Гайд по налаштуванню робочого оточення з використанням вбудованого веб-сервера PHP на Ubuntu (Debian-like) системах 

Перевага цього методу у мінімальному налаштуванні всього потрібного для швидкого старту розробки php-порталу.
Спочатку встановлюємо консольну версію інтерпретатора PHP

`sudo apt-get install php5-cli`

Встановлюємо Git та Composer

`sudo apt-get install git`

`sudo apt-get install curl`

`curl -sS https://getcomposer.org/installer | php`

Раджу перенести composer в глобальний каталог для зручності

`sudo mv composer.phar /usr/local/bin/composer.phar`

Клонуємо репозіторій, встановлюємо потрібні залежності для Yii та встановлюємо безпосередньо сам Yii за допомогою composer

`git clone https://github.com/e-government-ua/i.git`

`cd i`

`git checkout test`

`cd portal-php/application`

`composer.phar global require "fxp/composer-asset-plugin:1.0.0"`

`composer.phar update`

Запускаємо вбудований в PHP веб-сервер

`cd ../public_html`

`php -S 127.0.0.1:8080`

Заходимо в браузері на 127.0.0.1:8080, все повинно працювати.