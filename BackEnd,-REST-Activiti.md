**Rest for activiti** 
https://github.com/Activiti/Activiti/tree/master/modules/activiti-webapp-rest2

**Manual tests for rest:**
use soapUI 
http://sourceforge.net/projects/soapui/?source=typ_redirect

Контроллер, в котором можно реализовывать нужные нам запросы, которых нет в  стандартном activiti-rest
org.activiti.rest.controller.ActivitiRestApiController

Доступные стандартные сервисы описаны в документации:
http://www.activiti.org/userguide/#_rest_api

**Примеры:**
* вызов custom сервиса, запуск бизнесс процесса по ключу: /wf-dniprorada/service/startProcessByKey/citizensRequest  
* вызов стандартного апи, получить список активных процессов: /wf-dniprorada/service/runtime/process-instances
* получение списка последних процесов: http://activiti.org/userguide/index.html#_process_definitions

https://52.17.126.64:8080/wf-dniprorada/service/repository/process-definitions

https://52.17.126.64:8080/wf-dniprorada/service/repository/process-definitions?latest=true