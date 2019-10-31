Contents
--------
 * [Rewiew](#Rewiew)
 * [ConsoleAppender](#ConsoleAppender)
 * [FileAppender](#FileAppender)
 * [RollingFileAppender](#RollingFileAppender)
 * [DBAppender](#DBAppender)

## Rewiew
Appenders - это сценарий конфигурации для логгирования.
В таком сценарии можно настраивать вывод логов в консоль, сохранения их в файлы с различными расширениями или в БД, а так же отправку по электронной почте.

## [ConsoleAppender](http://logback.qos.ch/manual/appenders.html#ConsoleAppender)
Данный сценарий служит для вывода логов в консоль.

*Пример:*
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>${log_pattern_console}</Pattern>
        </layout>
    </appender>
```

## [FileAppender](http://logback.qos.ch/manual/appenders.html#FileAppender)
Данный сценарий служит для сохранения логов в файл.

*Пример:*
```xml
    <appender name="FILE_HTML" class="ch.qos.logback.core.FileAppender">
        <file>log-file.html</file>
        <append>false</append>
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="ch.qos.logback.classic.html.HTMLLayout">
                <pattern>%d{HH:mm:ss}%thread%level%logger%msg%mdc</pattern>
            </layout>
        </encoder>
    </appender>
```
В данном примере используется [HTML-макет](http://logback.qos.ch/manual/layouts.html#ClassicHTMLLayout), паттерн для такого макета должен быть без пробелов и символов разделения, иначе для каждого символа будет создан отдельный столбец.Так же есть возможно подключить свой собственный CSS.

## [RollingFileAppender](http://logback.qos.ch/manual/appenders.html#RollingFileAppender)
Данный сценарий служит для сохранения логов в файлы, отличия его от предыдущего сценария в том, что он автоматически создает новые лог-файлы, в зависимости от настроенных параметров.

*Пример:*
```xml
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>log-file.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>log-file-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>5</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>${log_pattern}</pattern>
        </encoder>
    </appender>
```
`rollingPolicy` условия, при которых запись начнется в новый файл  
`fileNamePattern` - файл будет генерироваться снова для каждого периода указанного в значение fileNamePattern, паттерн по умолчанию для %d:yyy-MM-dd, можно указать несколько спецификаторов d{}, но только одна из них может быть использован для периода ролловера, все остальные должны быть помечены параметром aux, например: %d{yyyy/MM, aux}.  
`maxHistory` это свойство контролирует максимальное количество сохраняемых лог-файлов и должно применяться первым, пример: если указать ежемесячный ролловер %d{yyyy-MM} и maxHistory=6, то файлы старше 6 месяцев будут удалены, т.е. для ежедневного ролловера в течении одного месяца, необходимо будет указать %d{yyyy-MM-dd} и maxHistory=30
`maxFileSize` each archived file, size max 10MB.  
`totalSizeCap` контролирует общий размер всех лог-файлов, при превышении заданного размера, самые старые файлы будут удаляться, данное свойство должно применяться вторым, после maxHistory.  
`maxFileSize` устанавливает максимальный размер для каждого лог-файла в отдельности.  
`%i` является обязательным при использовании свойства maxFileSize. Каждый раз, когда текущий лог-файл будет достигать максимального значения до окончания текущего периода времени, он будет архивироваться с нарастающим индексом, начиная с 0  

## [DBAppender](http://logback.qos.ch/manual/appenders.html#DBAppender)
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

`append` если true:добавление логов в коней существующего файла, в противном случае false, по умолчанию имеет свойство true  
`file` указывается имя и путь до файла, если файл или родительский каталог не существует, они будут созданы автоматически  
`encode` - имя класса кодировщика. По умолчанию это класс PatternLayoutEncoder. Encoder отвечает за преобразование событий в байтовый массив, а так же запись этого массива в OutputStream  
`layout` - имя класса для создания макета

-------------------

Для более подробного ознакомления с данном темой рекомендуется обратиться к [документации](http://logback.qos.ch/manual/appenders.html).