**REST для activiti** 
https://github.com/Activiti/Activiti/tree/master/modules/activiti-webapp-rest2

**Manual tests для REST:**
Використовуйте SoapUI 
http://sourceforge.net/projects/soapui/?source=typ_redirect

Контролер, в якому можна реалізувати потрібні нам запити, яких немає у стандартному activiti-rest
org.activiti.rest.controller.ActivitiRestApiController

Доступні стандартні сервіси описані в документації:
http://www.activiti.org/userguide/#_rest_api

**Приклади:**
* виклик custom-сервісу, запуск бізнес-процесу за ключем: /wf-dniprorada/service/startProcessByKey/citizensRequest  
* виклик стандартного API, отримання список активних процесів: /wf-dniprorada/service/runtime/process-instances
* отримання списку останніх процесів: http://activiti.org/userguide/index.html#_process_definitions

https://52.17.126.64:8080/wf-dniprorada/service/repository/process-definitions

https://52.17.126.64:8080/wf-dniprorada/service/repository/process-definitions?latest=true