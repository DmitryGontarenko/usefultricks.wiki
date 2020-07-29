### About
Orika Mapper - это среда для маппинга данных из одной модели к другой.  
Это может полезно при разработке многослойных приложений.  

### Set Classes
Создадим два класса для дальнейшей работы с маппером.  
`BankParameters` - будет играть роль DTO слоя, который используется для передачи данных между подсистемами/слоями приложения.  
`WebBankParameters` - будет использован для передачи на UI.  
### Dependency
Maven
```xml
        <dependency>
            <groupId>ma.glasnost.orika</groupId>
            <artifactId>orika-core</artifactId>
            <version>1.4.2</version>
        </dependency>
```

### Simple Example


### Sources
[User Guide](https://orika-mapper.github.io/orika-docs/index.html)  