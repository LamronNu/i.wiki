Welcome to the i wiki!

###Стандарты создания контроллера с сервисами в нем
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
-liquibase