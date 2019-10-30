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

## FileAppender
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
В данном примере используется HTML-макет, паттерн для такого макета должен быть без пробелов и символов разделения, иначе для каждого символа будет создан отдельный столбец.Так же есть возможно подключить свой собственный CSS.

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

`append` если true:добавление логов в коней существующего файла, в противном случае false, по умолчанию имеет свойство true  
`file` указывается имя и путь до файла, если файл или родительский каталог не существует, они будут созданы автоматически  
`encode` - имя класса кодировщика. По умолчанию это класс PatternLayoutEncoder. Encoder отвечает за преобразование событий в байтовый массив, а так же запись этого массива в OutputStream  
`layout` - имя класса для создания макета