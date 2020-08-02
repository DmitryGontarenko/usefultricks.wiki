JDBC (Java DataBase Connectivity) -  это стандарт взаимодействия Java-приложений с различными СУБД, реализованный в виде пакетов java.sql и javax.sql, входящих в состав Java SE.  

Для примера будем использовать базу данных H2:  
```xml
    <dependency>
      <groupId>com.h2database</groupId>
      <artifactId>h2</artifactId>
      <version>1.4.191</version>
    </dependency>
```

Существует два способа установить соединение с БД:  
+ Через DriverManager
+ Через DataSource

DriverManager -  позволяет подключиться к базе данных по указанному URL.  
```java
        Connection connection =  DriverManager.getConnection("jdbc:h2:mem:testdb", "sa", ""); // URL, user, password
```
Напишем более удобный метод для последующего использования:  
```java
    public Connection getConnection() throws SQLException {
        return DriverManager.getConnection("jdbc:h2:mem:testdb", "sa", "");
    }
```

Statements (выражений) существует 3 вида:  
+ Statement: SQL выражение, которое не содержит параметров
+ PreparedStatement : SQL выражение, содержащее входные параметры
+ CallableStatement : SQL выражение с возможностью получить возвращаемое значение из хранимых процедур.  

Имея подключение к БД, мы можем выполнить какой-нибудь запрос с помощью объектов Statements.  
Воспользуемся конструкцией `try-with-resources`, которая автоматически будет закрывать соединение с БД.  
```java
        try(Connection connection = getConnection()) {
            Statement statement = connection.createStatement();
            statement.executeUpdate(
                    "CREATE TABLE Person (id int primary key auto_increment, name varchar(64));");
            statement.executeUpdate(
                    "INSERT INTO Person VALUES (1, 'Sarah');");
        }
```
Метод `executeUpdate` используется для операций INSERT, UPDATE и DELETE.  

С помощью `PreparedStatement` выполним запрос с параметрами:  
```java
            PreparedStatement selectTable = connection.prepareStatement(
                    "SELECT * FROM Person WHERE name = ?");
            selectTable.setString(1, "Sarah");
            selectTable.execute();
```
JDBC не поддерживает именованные параметры для `PreparedStatement`, поэтому сами параметры указываются знаками вопроса, а обращаться к ним возможно только по индексу (начиная с 1).  

Что бы получить результат запроса, воспользуемся объектов ResultSet.  
ResultSet содержит методы для получения и манипуляции результатами выполненных запросов.  
```java
            ResultSet resultSet = selectTable.getResultSet();
            while (resultSet.next()) {
                System.out.println(resultSet.getString("name")); // Sarah
            }
```