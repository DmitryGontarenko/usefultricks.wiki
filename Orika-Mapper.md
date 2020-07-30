### About
Orika Mapper - это среда для маппинга данных из одной модели к другой.  
Это может полезно при разработке многослойных приложений.  

### Dependency
Maven
```xml
        <dependency>
            <groupId>ma.glasnost.orika</groupId>
            <artifactId>orika-core</artifactId>
            <version>1.4.2</version>
        </dependency>
```

### Create Classes
Создадим два класса для дальнейшей работы с маппером.  
`BankParameters` - будет играть роль DTO слоя, который используется для передачи данных между подсистемами/слоями приложения.  
```java
@Data
@AllArgsConstructor
public class BankParameters {
    private String firstName;
    private String secondName;
    private PersonalInfo personalInfo;
}

@Data
@AllArgsConstructor
public class PersonalInfo {
    private String phoneNumber;
    private String email;
    private String address;
}
```
`WebBankParameters` - будет использован для передачи на UI.  
```java
@Data
public class WebBankParameters {
    private String name;
    private String phone;
    private String address;
}
```

## Simple Example
Создаем фабрику и конфигурируем маппинг для ранее созданных классов:  
```java
        MapperFactory mapperFactory = new DefaultMapperFactory.Builder().build();
        MapperFacade mapper = mapperFactory.getMapperFacade();

        mapperFactory.classMap(WebBankParameters.class, BankParameters.class)
                .field("name", "firstName")
                .field("address", "personalInfo.address")
                .field("phone", "personalInfo.phoneNumber")
                .byDefault()
                .register();
```
В случае, когда одно или несколько полей в отображаемых классах имеют совпадающие имена, можно использовать метод `byDefault()`, такие поля будут сопоставлены автоматически.  
В данном примере показан как прямой маппинг `name -> firstName`, так и маппинг к вложенному типу `address -> personalInfo.address`.  

Теперь создадим экземпляр DTO класса и передадим его для маппинга:   
```java
        BankParameters bankParameters = new BankParameters(
                "John", "Tuesday",
                new PersonalInfo("8915675543",
                "email@gmail.com",
                "Monday str.")
        );
        WebBankParameters webBankParameters = mapper.map(bankParameters, WebBankParameters.class);
        System.out.println(webBankParameters); // WebBankParameters(name=John, phone=8915675543, address=Monday str.)
```
Как показывает результат, веб-модель успешно принимает значения из полей dto-класса.  

### Simple Example with Spring Boot
Для этого примера воспользуемся моделями, созданными [ранее](#create-classes).  
Создаем класс `BankParametersMapper` и наследуемся от класса `ConfigurableMapper` для конфигурирования маппера:  
```java
@Component
public class BankParametersMapper extends ConfigurableMapper {
    
    @Override
    protected void configure(MapperFactory factory) {
        factory.classMap(WebBankParameters.class, BankParameters.class)
                .field("name", "firstName")
                .field("address", "personalInfo.address")
                .field("phone", "personalInfo.phoneNumber")
                .byDefault()
                .register();
    }
}
```
Реализуем необходимые методы интерфейса в сервисе `BankParametersServiceImpl` и внедряем зависимость `MapperFacade`:  
```java
@Service
public class BankParametersServiceImpl implements BankParametersService {

    @Autowired
    private MapperFacade mapperFacade;

    @Override
    public WebBankParameters getItem() {
        return mapperFacade.map(getBankParameters(), WebBankParameters.class);
    }

    ...
}
```
Реализация маппера готова, теперь можно проверить его работу через контроллер `BankParametersController`:  
```java
@RestController
public class BankParametersController {

    @Autowired
    private BankParametersService bankParametersService;

    @GetMapping("/")
    public WebBankParameters getItem() {
        return bankParametersService.getItem(); // {"name":"John","phone":"8915675543","address":"Monday str."}
    }
}
```

### Sources
[User Guide](https://orika-mapper.github.io/orika-docs/index.html)  