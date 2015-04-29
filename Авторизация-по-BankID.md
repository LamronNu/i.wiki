Описание работы Сервиса BankID для аутентификации клиента и получение информации о нем [v.1.04 (24.04.2015)](https://drive.google.com/file/d/0B25HjS4OnHuPSmZqTURCQjRaUG8/view?usp=sharing)

**BankID - test**

* полигон: bankid.privatbank.ua 
* продакшен: bankid.org.ua



***
**1. Перейти по [ссылке](https://bankid.privatbank.ua/DataAccessService/das/authorize?response_type=code&client_id=dniprorada&redirect_uri=https://bankid.privatbank.ua/DataAccessService/acceptCode)** 

Тестовая авторизация в приват 24: 
* _логин:_ +380102030405
* _пароль:_ value
* _SMS:_ 123456

Получить код, сходить с ним за токеном и вызвать метод, где 
* client_id - id приложения, предварительно зарегенного. 
* redirect_uri - это  урл, на который редиректим клиента после аунтетификации. 

Через него же мы и передадим код авторизации. 

https://vash/url/dlia/redirecta?code=9ma7kO
  
***
**2. Получить запрос**

GET запрос на получение аксеесс токена. 

В запросе  передаете 
* код авторизации
* свой id
* свой secret(пароль, предварительно полученный в п.1) 
* и опять таки тот-же свой урл для редиректа

https://bankid.privatbank.ua/DataAccessService/oauth/token?grant_type=authorization_code&client_id=dniprorada&client_secret=NzVmYTI5NGJjMDg3OThlYjljNDY5YjYxYjJiMjJhNA==&code=&redirect_uri=https://bankid.privatbank.ua/DataAccessService/acceptCode
**7S2a3U**

В ответ получете аксесс и рефреш токен в таком формате

{"access_token":"caef896e-3d84-4c16-8a2b-f4f2264db6b1","token_type":"bearer","refresh_token":"5fd85cd8-2e71-4921-b102-eecfb0024e1a","expires_in":179,"scope":"read trust write"}

После чего можно выполнять запрос непосредственно на получение данных
https://bankid.privatbank.ua/DataAccessService/checked/fio?access_token=caef896e-3d84-4c16-8a2b-f4f2264db6b1

* client_id=dniprorada
* секрет  NzVmYTI5NGJjMDg3OThlYjljNDY5YjYxYjJiMjJhNA==

Сейчас 
* аксесс токен - 3мин
* рефреш - по которому можно получить свежий аксесс - 5 мин