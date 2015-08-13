##Project Standarts (java)

<a name="0_contents">*Contents*</a><br/>
- [ ] <a href="#1_">1) Стандарты создания контроллера с сервисами в нем</a><br/>
- [ ] <a href="#2_"> 2) использование liquibase (где они лежат базовые чанджсеты, которые трогать нельзя)</a><br/>
- [ ] <a href="#2_1_"> 2.1) правила добавления "чанджсетов" для liquibase (где они лежат для регионального/бэйса и центрального)</a><br/>
- [ ] <a href="#2_2_"> 2.2) использование файлов "лоадеров данных" (/data/*) для liquibase (где они лежат для регионального/бэйса и центрального, и как учитіваются подпапки beta и test)</a><br/>
- [ ] <a href="#3_"> 3) использование hibernate и базовых сущностей</a><br/>
- [ ] <a href="#4_"> 4) использование queryloader-а (для хранения SQL-запросов)</a><br/>
- [ ] <a href="#5_"> 5) где хранятся БП, и как учитываются подпапки beta и test</a><br/>
- [ ] <a href="#6_"> 6) где хранятся контексты и проперти и как они наследуются проектами (в т.ч. приписка *_local)</a><br/>
- [ ] <a href="#7_"> 7) при использовании маркированных переменных ,что означают в начале их названий маленькие буквы: n,s,b,m,a,o, с примерами... (и возможные их комбинации: so,sa,as,ab,an,ao,ma,am,,, и т.д.,)</a><br/>
- [ ] <a href="#8_"> 8) что за папка с шаблонами: /pattern/* (шаблоны для форм печати, шаблоны для писем и т.д.), и как, например, можно использовать в БП шаблоны из "pattern.print/*"</a><br/>
- [ ] <a href="#9_"> 9) Методы авторизации (basic-authorization): со стандартным системным логином паролем, с логином/паролем из активити, с одноразовым ключем (сгенерированным)</a><br/>
- [ ] <a href="#10_"> 10) Информация и инструкция к используемым модулям</a><br/>
- [ ] <a href="#10_1_"> 10.1) Электронная очередь</a><br/>
- [ ] <a href="#10_2_"> 10.2) Электронные платежи (Liqpay), в т.ч. с отсылкой "кнопки оплаты" письмом</a><br/>
- [ ] <a href="#10_3_"> 10.3) Электронная эскалация (в процессе реализации)</a><br/>
- [ ] <a href="#10_4_"> 10.4) Мультиформы печати</a><br/>
- [ ] <a href="#10_5_"> 10.5) Отправки писем с прикреплениями (атачментами) и без, в т.ч. с фидбэком</a><br/>
- [ ] <a href="#10_6_"> 10.6) Наследование прикреплений (атачментов) из юзертаски в юзертаску



<a name="1_">
###1) Стандарты создания контроллера с сервисами в нем</a><a href="#0_contents">↑Up</a>

####Controller
```java
@Controller
@RequestMapping(value = "/test")
public class ActivitiRestTestController {
   private static final Logger log = Logger.getLogger(ActivitiRestTestController .class); 
    @Autowired
    private TestEntityDao testEntityDao;	
    //1
    @RequestMapping(value = "/doSomething", method = RequestMethod.GET)
    public
    @ResponseBody
    void test(){
        log.info("do smth");
        testEntityDao.doSomething();
    }	
    //2
    @RequestMapping(value = "/setEntity", method = RequestMethod.GET)
    public
    @ResponseBody
    Entity setEntity(
            @RequestParam(value = "nID", required = false) Long nID ,
            @RequestParam(value = "sName") String sName)
            throws ActivitiRestException {
        try {
            return testEntityDao.saveOrUpdate(nID, sName);
        } catch (Exception e){
            throw new ActivitiRestException("ex in controller!", e);
        }
    }
    //3
    @RequestMapping(value = "/getEscalationRuleFunction", method = RequestMethod.GET)
    public
    ResponseEntity<Entity> getEntity(
            @RequestParam(value = "nID") Long nID) throws ActivitiRestException {
        Entity entity = testEntityDao.getById(nID);
        if (entity == null) {
            throw new ActivitiRestException(
                    ActivitiExceptionController.BUSINESS_ERROR_CODE,
                    "Record not found. No such Entity with nID=" + nID,
                    HttpStatus.FORBIDDEN);
        }
        return new ResponseEntity<>(entity, HttpStatus.OK);
    }
}
```	
todo:
- detailed description of controller
- description of exceptions
- description 2-3 variants

####spring-context.xml:

```xml	
    <bean id="testEntityDao" class="package-path.TestEntityDaoImpl">
        <property name="sessionFactory" ref="sessionFactory"/>
    </bean>
```
todo:
- where placed

####DAO

interface:

```java	
	public interface TestEntityDao extends EntityDao<Entity> {
	}
```

implementation:

```java
	public class TestEntityDaoImpl extends AbstractEntityDao<Entity>
        implements TestEntityDao {
		
    protected TestEntityDaoImpl() {
        super(Entity.class);
    }
	}
```
	
todo:
- description 
- description for "basic" dao (after refactoring)
 
####Entity:
	
```java	
@javax.persistence.Entity
public class EscalationRule extends Entity {

    /** description     */
    @JsonProperty(value="sFieldName")
    @Column
    private String sFieldName;
	
	//other fields
	
	//setters and getters for all fields
	
}
```
todo:
- добавить готовый код на гитхабе, вместо копипаста (или как дополнение, примеры классов).
и в основном - тезисно. типа:
- контроллер называем по названию корневой сущности, например SubjectController , для SubjectOrgan... и т.д.
- все сетері делаем одновременно апдейтерами, начиная название с set
- набор основных методов сущности делаем на базе класса...
- в случае єксепшина всегда возвращаем JSON-овский обьект с ошибкой,
-!! посмотреть, можно ли уменьшить шрифт для примеров кода

<a name="2_">
### 2) использование liquibase</a><a href="#0_contents">↑Up</a>

туду:
описать liquibase

<a name="2_1_">  
###2.1) правила добавления "чанджсетов" для liquibase 
</a><a href="#0_contents">↑Up</a>

//todo

<a name="2_2_">  
###2.2) использование файлов "лоадеров данных" (/data/*) для liquibase</a><a href="#0_contents">↑Up</a>

//todo

<a name="3_">  
###3) использование hibernate и базовых сущностей</a><a href="#0_contents">↑Up</a>

//todo

<a name="4_">  
###4) использование queryloader-а (для хранения SQL-запросов)</a><a href="#0_contents">↑Up</a>

//todo

<a name="5_">  
###5) где хранятся БП, и как учитываются подпапки beta и test</a><a href="#0_contents">↑Up</a>

//todo

<a name="6_">  
###6) где хранятся контексты и проперти и как они наследуются проектами</a><a href="#0_contents">↑Up</a>

//todo

<a name="7_">  
###7) использование маркированных переменных </a><a href="#0_contents">↑Up</a>

//todo

<a name="8_">  
###8) папка с шаблонами: /pattern/* (шаблоны для форм печати, шаблоны для писем и т.д.)</a><a href="#0_contents">↑Up</a>

//todo

<a name="9_">  
###9) Методы авторизации (basic-authorization)</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_">  
###10) Информация и инструкция к используемым модулям</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_1_">  
###10.1) Электронная очередь</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_2_">  
###10.2) Электронные платежи (Liqpay), в т.ч. с отсылкой "кнопки оплаты" письмом</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_3_">  
###10.3) Электронная эскалация</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_4_">  
###10.4) Мультиформы печати</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_5_">  
###10.5) Отправки писем с прикреплениями (атачментами) и без, в т.ч. с фидбэком</a><a href="#0_contents">↑Up</a>

//todo

<a name="10_6_"> 
###10.6) Наследование прикреплений (атачментов) из юзертаски в юзертаску</a><a href="#0_contents">↑Up</a>

//todo
