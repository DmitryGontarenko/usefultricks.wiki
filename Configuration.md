## Contents
 * [Variables](#Variables)
 * [File inclusion](#FileInclusion)
 * [Configuration file](#ConfigurationFile)

## [Variables](http://logback.qos.ch/manual/configuration.html#variableSubstitution)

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
log_path=LOG_DIR
```

И подключим его в файле конфигураций `logback.xml`:
```xml
    <property resource="variables.properties" />
```

## [FileInclusion](http://logback.qos.ch/manual/configuration.html#fileInclusion)
Мы так же можем подключить конфигурацию из другого файла.
Для этого создадим еще один файл-конфигураций `includedLogback.xml`. Его содержимое обязательно должно содержаться в тегах `<include>`:

```xml
<included>
    <appender name="INCLUDED_FILE_HTML" class="ch.qos.logback.core.FileAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="ch.qos.logback.classic.html.HTMLLayout">
                <pattern>%d{HH:mm:ss}%thread%level%logger%msg%mdc</pattern>
            </layout>
        </encoder>
        <file>LOGGING_RECORDS/included_log-file.html</file>
    </appender>
</included>
```

И подключим созданный файл в основном файле-конфигураций `logback.xml`:
```xml
    <include resource="includedLogback.xml"/>
```

## [ConfigurationFile](http://logback.qos.ch/manual/configuration.html#syntax)
Базовая структура файла-конфигураций показана на рисунке:  
![configurationBasicSyntax](http://logback.qos.ch/manual/images/chapters/configuration/basicSyntax.png)  
`Appender` уже описаны в [этом разделе](https://github.com/DmitryGontarenko/usefultricks/wiki/Appenders)  

С помощью `logger` можно настраивать логгирование конкретных пакетов/классов, вне зависимости от настроек "корневого" логгирования, например:  
```xml
    <logger name="org.springframework" level="off"/>
    <logger name="liquibase" level="info" additivity="false">
        <appender-ref ref="FILE" />
    </logger>
```  
В данном примере все логи с именем _org.springframework_ отключены.  
При добавлении свойства `appender-ref` в консоль будет по прежнему выводиться все сообщения с уровнем _INFO_, но в файл по данному сценарию будут записываться только логи с именем пакета _liquibase_.  
Свойство `addictivity=false` указывает на то, что логирование будет идти только по выбранному сценарию, отдельно от основного потока. В данном случае все логи, связанные с пакетом _liquibase_, будут записаны в файл, но в консоли выводиться не будут.  

`root` корневой логгер, он поддерживает настройку только атрибута уровня. Иерархия уровней такова: `TRACE < DEBUG < INFO < WARN < ERROR (ALL, OFF)`. Каждый последующий уровень включает в себя предыдущий. Корневой уровень по умолчанию `DEBUG`. Сценарии конфигураций (appender) можно подключать с помощью тега `appender-ref`, например:
```xml
    <root level="error">
        <appender-ref ref="FILE" />
        <appender-ref ref="CONSOLE" />
    </root>
```
В данном примере в консоль и файл будут выводиться только логи уровня `error`.


***

Для более подробного ознакомления с данном темой рекомендуется обратиться к [документации](http://logback.qos.ch/manual/configuration.html).