# Eclipse
1. JDK должно быть 7 версии и прописано в JAVA_HOME.
2. Устанавливаем Apache Maven .
3. Создаем отдельный Workspace для проекта.
4. Для Eclipse, если не установлено, установить плагин EGit (тык [сюда](https://www.banym.de/eclipse/install-git-plugin-for-eclipse)).
5. В настройках Eclipse выбираем **Team->Git** (Default repository folder: 
"директория, куда будет выкачиваться проект") **-> Projects & Synchronize** (чекбоксы должны быть выбраны все). Во вкладке **Maven->Installations** выбираем **External** (for example, **..//Work\apache-maven-3.0.5**).
6. С Гита берем [ссылку](https://github.com/e-government-ua/i) проекта, далее в Eclipse **File->Import..->Git->Projects from Git->
Next->URI->Next->**прописываем в формы данные**->Next->**Выбираем бранчи **test->**
**Next->Directory**("директория, куда будет выкачиваться проект"), check **Clone Submodules->**
**Next->** Должна прогрузиться папка проекта, жмем **Cancel**.
7. **File->Import..->Maven->Existing Maven Projects->Next->**


#IntelliJ Idea 14
1. Ставим Java 7, Maven, Git;
2. **VCS** > **Checkout from Version Control** > **GitHub** > Ввести пароль;
3. Выбираете репозиторий https://github.com/e-government-ua/i.git > выбираете **Parent Directory** и название проекта > **Clone**. После клонирования вам предложат открыть проект, тыцаете **Yes**
4. После открытия идея предложит импортнуть проект > **Enable Auto Import**
5. **VCS** > **Git** > **Branches** > origin/test > **Checkout as new local branch** > **OK**.

Для проверки:
```cmd
> cd PROJECT_HOME
> git branch
```
<a href="http://tinypic.com?ref=11se9ea" target="_blank"><img src="http://i58.tinypic.com/11se9ea.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

| Что  | Как |
| ------------- | ------------- |
| Сделать локальный commit| CTRL+K |
| Отправить изменения в репозиторий (Push)  | CTRL+Shift+K |
| Обновить текущую ветку (Pull) |CTRL+T|
|Посмотреть объем выполненных локальных телодвижений|CTRL+Shift+Alt+D|

