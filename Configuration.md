## Variables

С помощью тэга `property` можно объявить переменную:
```xml
    <property name="log_pattern" value="%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"/>
```
Подстановка переменных может происходить в любом месте файла конфигурации, где можно установить значение:
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>${log_pattern}</Pattern>
        ...
    </appender>
```

В случае, если переменная не объявлена, можно указать значение по умолчанию с помощью оператора `:-`, например:
```xml
        <file>${log_path:-DEFAULT_DIR}/log-file.log</file>
```

Возможно вынести переменные в отдельный файл  
Для этого создадим файл `variables.properties`:
```properties
log_path=USER_VARIABLES
```

И подключим его в файле конфигураций `logback.xml`:
```xml
    <property resource="variables.properties" />
```