JPA (Java Persistence API) – спецификация API Java EE, предоставляет возможность сохранять в удобном виде Java-объекты в базе данных. Существует несколько реализаций этого интерфейса, одна из самых популярных использует для этого Hibernate. JPA реализует концепцию ORM.  

ORM (Object-Relational Mapping, объектно-реляционное отображение) - это технология программирования для преобразования данных между реляционными базами данных и объекто-ориентированными языками программирования.   

Hibernate - реализация JPA, предназначенная для решения задач объектно-реляционного отображения (ORM). Hibernate можно использоват как для создания таблиц с нуля, так и для работы с уже готовыми таблицами. Библиотека решает задачу связи классов Java с таблицами базы данных, предоставляет средства для автоматической генерации, обновления набора таблиц, построения запросов, обработки полученных, автоматизирует генерацию SQL-запросов. Hibernate использует SQL-подобный языка HQL.  

### Configuration
Configuration Object - это первый объект Hibernate, который создается в любом Hibernate-приложении. Обычно создается только один раз во время инициализации приложения. Он представляет файл конфигурации или свойств, требуемый Hibernate.  
Объект конфигурации предоставляет два ключевых компонента:  
+ Database Connection - соединение с базой данных устанавливается через один или несколько конфигурационных файлов - `hibernate.properties` и `hibernate.cfg.xml`;  
+ Class Mapping Setup - этот компонент создает связь между классами Java и таблицами базы данных.  
```java
Configuration configuration = new Configuration(); // создания объекта Configuration
configuration.configure(); // чтение конфигурации из файлов hibernate.cfg.xml и hibernate.properties
```
Экземпляр класса Configuration задуман как объект времени конфигурации (configuration-time). Он создается во время конфигурации и уничтожается как только построен экземпляр класса SessionFactory.  

### SessionFactory 
SessionFactory Object - после того, как экземпляр класса Configuration "прочитает" все конфигурации, приложение получит фабрику `SessionFactory` для создания объекта `Session`.  
SessionFactory является потокобезопасным объектом и используется всеми потоками приложения. На каждую базу данных с использованием отдельного файла конфигурации потребуется один объект SessionFactory.  
```java
SessionFactory sessionFactory = configuration.buildSessionFactory();
```

### Session
Session Object - сессия используется для получения физического соединения с базой данных. Объект `Session` является легковесным и предназначен для реализации каждый раз, когда необходимо взаимодействие с базой данных.  
Объекты сеанса не должны оставаться открытыми в течение длительного времени, потому что они обычно не являются потокобезопасными, и их следует создавать и уничтожать по мере необходимости.  
```java
Session session = sessionFactory.openSession();
```

### Transaction
Transaction Object - транзакция представляет собой объект для работы с базой данных, и большинство СУБД поддерживает функциональность транзакций.  
```java
Transaction transaction = session.beginTransaction();
session.save(car); // какое-либо взаимодействие с БД, например запись объекта Car в соответствующую таблицу
transaction.commit();
```

Код целиком:  
```java
    public void saveCar(Car car) {
        Configuration configuration = new Configuration().configure();
        SessionFactory sessionFactory = configuration.buildSessionFactory();
        Session session = sessionFactory.openSession();

        Transaction transaction = session.beginTransaction();
        session.save(car);
        transaction.commit();
    }
```
### Query
Query Object - объекты запросов используют SQL или язык запросов Hibernate (HQL) для извлечения данных из базы данных и создания объектов. Экземпляр Query используется для привязки параметров запроса, ограничения количества результатов, возвращаемых запросом, и, наконец, для выполнения запроса.  