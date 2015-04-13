В Spring есть собственный механизм профайлов.
Выбор активного пофайла влияет на DI-контейнер во время выполнения. 
Активными могут быть несколько профайлов одновременно. 
Для задания текущего активного пофайла  необходимо установить в
системном файле  -Dspring.profiles.active= "test" (имя пофайла <beans profile="test">)
Этот пофайл будет инициализироваться при старте , если указать в переменной его имя.

Для Tomcat Это файл setenv.bat свойство устанавливаем в 
CATALINA_OPTS =-Dspring.profiles.active= "test"

В нашем проекте файл ../resources:
activiti-custom-context.xml (<beans profile="test"> и  <beans profile="prod">)

имя пофайла <beans profile="prod">
Для боевого запуска и для его инициализации необходима установить в setenv.bat 
set "CATALINA_OPTS=-Dspring.profiles.active="prod""
подтягивает боевые настройки, указанные в файлах .properties, которые подкладываем в папку conf на сервере tomcat

имя пофайла <beans profile="test">
Для тестового запуска и для его инициализации необходима установить в setenv.bat
set "CATALINA_OPTS=-Dspring.profiles.active="test""

подтягивает тестовые настройки, указанные в файлах .properties, которые находятся в classpath
