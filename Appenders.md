Appenders - это сценарий конфигурации для логгирования.
В таком сценарии можно настраивать вывод логов в консоль, сохранения их в файлы с различными расширениями или в БД, а так же отправку по электронной почте.

## ConsoleAppender
Данный сценарий служит для вывода логов в консоль.

*Пример:*
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>${log_pattern_console}</Pattern>
        </layout>
    </appender>
```

## DBAppender
Данный сценарий служит для сохранения логов в базу данных, до использования этого сценария должны быть созданы три таблицы. Пример скрипта для создания этих таблиц в БД можно посмотреть по пути *logback-classic/src/main/java/ch/qos/logback/classic/db/script folder*

*Пример (в данном случае используются настройки соединения для PostgrSQL):*
```xml
    <appender name="DB" class="ch.qos.logback.classic.db.DBAppender">
        <connectionSource class="ch.qos.logback.core.db.DriverManagerConnectionSource">
            <driverClass>org.postgresql.Driver</driverClass>
            <url>jdbc:postgresql://localhost:5432/usfl</url>
            <user>postgres</user>
            <password>123</password>
        </connectionSource>
    </appender>
```