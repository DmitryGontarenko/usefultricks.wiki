Состоит из множества компонентов, облегчает множество аспектов разработки приложений на Java. Например:  
+ Контекст приложений (Application Context) и Внедрение зависимостей (Dependency Injection)
+ Удобный и эффективный доступ к БД (замета JDBC)
+ Компоненты для разработки Web-приложений на Java (Spring MVC)
+ Spring Security - используется для того, что бы обезопасить ваше приложение, настроит авторизация, аутентификацию и другие подобные вещи.  
+ Spring Boot - упрощает разработку на Spring, избавляя нас от лишний конфигурации.  

Типичное Java приложение - это набор Java объектов, которые взаимодействуют друг с другом и ссылаются на друг друга. Такая ссылка называется зависимостью, т.е. один объект зависит от другого.  
Чем больше и сложнее приложение, тем больше объектов и сложнее связи между ними.  
Spring помогает нам в работе с этим множеством объектов.

Без использование Spring пришлось бы создавать объекты вручную:
```java
Engine engine = new Engine();
```
+ Код становится запутанным
+ У класса, объект которого мы создаем, тоже могут быть свои зависимости (объекты, которые нужны ему для работы)

Часто нам необходимо один объект делить между всеми другими объектами. Такой объект должен создаваться только один раз. Это может быть, например, класс Database, который содержит в себе настройки подключения к БД.  
Можно решить проблему с помощью паттерна Singleton, но для этого требуется писать дополнительный код.  
Но нам так же понадобиться внедрять ссылку на объект Database во все остальные классы, это можно сделать вручную - но будет сложно и запутанно.

Такие проблемы можно решить с помощью Spring:
1. Мы описываем объекты, которые необходимы нам для работы  нашего приложения (которые должны создаваться при запуске)
2. Spring сам создаем эти объекты и берет на себя управление этими объектами (их жизненный цикл и многое другое).  
Все необходимые объекты хранятся в **Spring Application Context**. И из этого контекста мы берем необходимые нам объекты.
Эти объекты описываются, например, в специальном конфигурационном файле, Spring читает этот конфигурационный файл и помещает объекты в Application Context.  
Spring сам внедряет все необходимые зависимости. Нам остается только описать эту связь. Это называется **Dependency Injection**.  

### Практика  
Для работы со Spring нам необходимо:  
1. Подключить зависимости:  
[spring-core](https://mvnrepository.com/artifact/org.springframework/spring-core)  
[spring-beans](https://mvnrepository.com/artifact/org.springframework/spring-beans)  
[spring-context](https://mvnrepository.com/artifact/org.springframework/spring-context)  
2. Создать конфигурационный файл: `resources/application-context.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans  xmlns="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context"
        xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
    ...
</beans>
```
3. Создать бин нашего класса в конфигурационном файле:
```xml
    <bean id="testBean" class="com.package.TestBean">
        <constructor-arg value="Dmitriy"/>
    </bean>
```
С помощью атрибута `constructor-arg` мы сможем передавать какое-либо значение в конструктор класса.  
4. Теперь необходимо что бы Spring прочитал наш конфигурационный файл и создал этот бин, и положил его в свой **Application Context**.  
```java
ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("application-context.xml");
TestBean testBean = context.getBean("testBean", TestBean.class);
System.out.println(testBean.getName()); // Dmitriy
context.close();
```
`ClassPathXmlApplicationContext` - обращается к конфигурационному файлу (application-context.xml), считывает его и помещает все бины которые там описаны в Application Context.  
Получаем наш бин с помощью `context.getBean()`. Первым аргументом передаем _id_ бина, вторым аргументом указываем тот класс, бин которого мы хотим получить.  
Когда мы заканчиваем работу с **Application Context**, его необходимо закрыть - `context.close()`.  