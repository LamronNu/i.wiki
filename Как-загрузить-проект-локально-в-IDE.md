**Eclipse**
* 1. JDK должно быть 7 версии и прописано в JAVA_HOME.
* 2. Устанавливаем Apache Maven .
* 3. Создаем отдельный Workspace для проекта.
* 4. Для Eclipse, если не установлено, установить плагин EGit (тык [сюда](https://www.banym.de/eclipse/install-git-plugin-for-eclipse)).
* 5. В настройках Eclipse выбираем **Team->Git** (Default repository folder: 
"директория, куда будет выкачиваться проект") **-> Projects & Synchronize** (чекбоксы должны быть выбраны все). Во вкладке **Maven->Installations** выбираем **External** (for example, **..//Work\apache-maven-3.0.5**).
* 6. С Гита берем [ссылку](https://github.com/e-government-ua/i) проекта, далее в Eclipse **File->Import..->Git->Projects from Git->
Next->URI->Next->**прописываем в формы данные**->Next->**Выбираем бранчи **test->**
**Next->Directory**("директория, куда будет выкачиваться проект"), check **Clone Submodules->**
**Next->** Должна прогрузиться папка проекта, жмем **Cancel**.
* 7. **File->Import..->Maven->Existing Maven Projects->Next->**