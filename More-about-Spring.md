## Использование коллекций для внедрения  
Spring позволяет внедрять коллекцию объектов в бин, рассмотрим на примере (стиль XML):  
Создадим необходимые поля и экземпляр бина:  
```java
public class CollectionInjection {
    private Map<String, Object> map;
    private Properties properties;
    private Set set;
    private List list;

    public static void main(String[] args) {
        GenericXmlApplicationContext context = new GenericXmlApplicationContext();
        context.load("classpath:ch3/annotation/application-context.xml");
        context.refresh();

        CollectionInjection injection = 
                (CollectionInjection) context.getBean("InjectCollection");
        injection.displayInfo(); // метод производит вывод всех значений коллекций на экран
    }
...
```
Теперь конфигурацию:  
```xml
 <bean id="adventureBook" class="com.accenture.xmlspring.ch3.xml.AdventureBook"/>
  <bean id="injectCollection" 
        class="com.accenture.xmlspring.ch3.xml.CollectionInjection">
        <property name="map">
            <map>
                <entry key="name">
                    <value>John</value>
                </entry>
                <entry key="age">
                    <value>28</value>
                </entry>
            </map>
        </property>
        <property name="properties">
            <props>
                <prop key="firstName">Chris</prop>
                <prop key="age">32</prop>
            </props>
        </property>
        <property name="set">
            <set>
                <value>Hello World!</value>
                <ref bean="adventureBook"/>
            </set>
        </property>
        <property name="list">
            <list>
                <value>Hello World!</value>
                <ref bean="adventureBook"/>
            </list>
        </property>
    </bean>
```  
Теперь коллекции содержат все заданные выше значения.  

Для внедрения так же могут быть использованы аннотации. Для этого необходимо установить аннотацию `@Resource` для внедряемых полей:  
```java
@Service("InjectCollection")
public class CollectionInjection {
    @Resource(name = "map")
    private Map<String, Object> map;
    @Resource(name = "properties")
    private Properties properties;
    @Resource(name = "set")
    private Set set;
    @Resource(name = "list")
    private List list;
...
```
Создадим конфигурацию:  
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
            http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.springframework.org/schema/context
            http://www.springframework.org/schema/context/spring-context.xsd
            http://www.springframework.org/schema/util
            http://www.springframework.org/schema/util/spring-util.xsd">

    <context:annotation-config/>
    <context:component-scan base-package="com.accenture.xmlspring.ch3.annotation"/>

    <util:map id="map">
        <entry key="name">
            <value>John</value>
        </entry>
        <entry key="age">
            <value>28</value>
        </entry>
    </util:map>
    <util:list id="list">
        <value>Hello World!</value>
        <ref bean="adventureBook"/>
    </util:list>
</beans>
```
Теперь мы имеет такой же результат, как и при внедрении через XML-конфигурацию.  

## Именование бинов
Каждый бин имеет как минимум одно уникальное имя внутри контейнера. Имена присваиваются по такой схеме: `id > name > className`.  
```xml
    <bean id="name1" name="name2 name3,name4;name5" class="java.lang.String"/>
    <alias name="name1" alias="name6"/>
```
Бин может именоваться по id, множеству name или имени класса (если id и name не указаны), а так же с помощью alias. К бину, который определен на примере выше, можно обратиться по всем шести именам.  

## Lookup method injection
Внедрение через метод поиска - предназначено для использования в ситуацих, когда нужно работать с двумя бинами, имеющими разные жизненные циклы.  

## Method Replacement
Замена метода - одна из форм внедрения. Использую MR, можно заменить реализацию любого метода бина, без необходимости изменять исходный код этого бина.  
Это достигается созданием подкласса для класса бина динамическим образом. Используется библиотека CGLIB и перенаправляется обращение к методу, подлежащему замене, другому бину, который реализует интерфейс `MethodReplacement`. Давайте рассмотрми на примере.  
Создаздим Java-класс (бин), содержащий метод, который будет изменен:  
```java
public class ReplacementTarget {
    public String formatMessage(String message) { return "original: " + message; }
}
```
Что бы заменить метод, реализуем интерфейс `MethodReplacer`:  
```java
public class FormatMethodReplacer implements MethodReplacer {
    @Override
    public Object reimplement(Object arg0, Method method, Object[] args) {
        String message = (String) args[0];
        return "replaced: " + message;
    }
}
```
Конфигурирование замены метода:
```xml
    <bean id="formatMethodReplacement"
          class="com.accenture.xmlspring.ch3.replace.FormatMethodReplacer"/>

    <bean id="replacementTarget"
          class="com.accenture.xmlspring.ch3.replace.ReplacementTarget">
        <replaced-method name="formatMessage" replacer="formatMethodReplacement">
            <arg-type>String</arg-type>
        </replaced-method>
    </bean>

    <bean id="standardTarget"
          class="com.accenture.xmlspring.ch3.replace.ReplacementTarget"/>
```
Теперь извлечем бины `standardTarget` и `replacementTarget` из `ApplicationContext`, и посмотрим на результат вызова метода `formatMessage` у обоих бинов:  
```java
        ReplacementTarget replacementTarget = (ReplacementTarget) context.getBean("replacementTarget");
        ReplacementTarget standardTarget = (ReplacementTarget) context.getBean("standardTarget");

        System.out.println(replacementTarget.formatMessage("Hello!"));
        System.out.println(standardTarget.formatMessage("Hello!"));
```
Результат:  
```
replaced: Hello!
original: Hello!
```
