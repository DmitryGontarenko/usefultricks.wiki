Contents
--------
 * [Rewiew](#Rewiew)

## [PatternLayout](http://logback.qos.ch/manual/layouts.html#ClassicPatternLayout)

Пример:
```xml
<property name="log_pattern" value="%d{HH:mm:ss.SSS} %contextName [%thread] %-5level %logger{36} - %msg%n"/>
<property name="log_pattern_console" value="%-65(%d{HH:mm:ss.SSS} [%thread] %highlight(%.-1level) %cyan(%-36logger{36})) - %replace(%msg){'INTO [a-z_]+', 'xxxx'}%n"/>
```

`%d{pattern,timezone}` используется для вывода даты логгирования. Синтаксис шаблона совместим с форматом [java.text.SimpleDateFormat](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html). При отстутствии шаблона используется шаблон [ISO8601](https://yandex.ru/support/partnermarket/export/date-format.html#date-format__iso). Параметр `timezone` указывает [часовой пояс](http://tutorials.jenkov.com/java-date-time/java-util-timezone.html). При отсутствии параметра будет указан часовой пояс по умолчанию для хост-платформы Java.  
`%relative` выводит количество миллисекунд, прошедших с момента запуска приложения дл создания события логгирования.  
`%thread` - выводит имя логгируемого потока.  
`%level` - выводит уровень события логгирования (_info/debug/error/trace/warn_).  
`%msg` - выводит сообщение, связанное с событием логгирование.  
`%n` - символ разделителя строк (иначе все сообщения будут в одно строку).  
`%` - символ, которым отмечаются слова преобразователи.  
`%logger{length}` - выводит имя объекта логгирования. Этот оператор принимает целое число в качестве параметра. Алгоритм сокращает имя объекта без значительной потери смысла, 0 - приведет к тому, что имя класса будет напечатано без префикса имени пакета, а по умолчанию имя будет напечатано полностью.  
Например, если `%logger{5}`, результат будет (1), если `%logger{36}`, то (2):
```xml
l.e.j.JdbcExecutor (1)
liquibase.executor.jvm.JdbcExecutor (2)
```

`%-5logger` - выравнивание по ширине на указанное количество символов (включая символы самого уровня логгирования). _-5_ - выравнивание по правому краю, _5_ - по левому.  
`%-1.logger` - усечение уровня логгирование до указанного количества символов. Т.е. в данном случае уровень логгирование будет сокращен до одного символа: _T, D, I, W,_ или _E_.  

`replace(p){r,t})` - где `r` регулярное выражение, которое будет изменено на значение `t` в строке `p`. Например:
```xml
%replace(%msg){'INTO [a-z_]+', 'xxxx'}%n
``` 
В данном примере имена всех таблиц в логах (при добавлении в них каких-либо данных) будут маскироваться значением 'xxxx'.  

В logback можно группировать подшаблоны и применять к ним директивы форматирования с помощью заключения в скобки. Например, сделаем отступ равный 30 символам перед выводом уровня логгирования:
```xml
%-30(%d{HH:mm:ss} [%thread]) %-5level ...
```

`%highlight(%level)`- автоматически устанавливает цвет для уровней логгирования error: bold-red, warn: red, info: blue.  
`%cyan()` - цветовая группировка, позволят изменить цвет выбранного шаблона. Имеет несколько разных цветов.  

`<evaluator>` - при выполнении заданного условия выводит информацию о вызывающем классе на консоль.  
`...%m$n%caller{depth, evaluator}` - применить evaluator для паттерна логгирования.  
Так же можно подавить трасировку ислючений заданного типа:  
`...%m%n%ex{depth, evaluator}` - применить evaluator для паттерна логирования.  

```java
    public void evaluators() {
        LOGGER.info("Hello there");
        for (int i = 0; i < 3; i++) {
            if (i == 1) {
                LOGGER.info("logging statement " + i, new CustomException("do not display"));
            } else {
                LOGGER.info("logging statement " + i, new Exception("display"));
            }
        }
    }
```

```xml
    <evaluator name="DISP_CALLER_EVAL">
        <expression>
            logger.contains("com.accenture") &amp;
            message.contains("Hello there")
        </expression>
    </evaluator>
    <evaluator name="DISP_EX_EVAL">
        <expression>
            throwable != null &amp; throwable instanceof
            com.accenture.usefultricks.exception.CustomException
        </expression>
    </evaluator>
```
`contextName` - наименование сценария конфигурации. По умолчанию default. Позволяет разлечить логгирование одних и тех же классов разными [сценариями](https://github.com/DmitryGontarenko/usefultricks/wiki/Appenders). Используется как слово преобразователь для паттерна: `%contextName`. Пример:
```xml 
<contextName>writeToFileApp</contextName> 
``` 

`outputPatternAsHeader` - это свойство выводит используемый шаблон в начале журнала логов, по умолчанию _false_. Пример:
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <outputPatternAsHeader>true</outputPatternAsHeader>
        ...
    </appender>
```
В начале логов будет выведено:
`#logback.classic pattern: %d{HH:mm:ss.SSS} [%thread] %.-1level %logger{36} - %msg%n`

Добавить свое слово-преобразователь `%nanos`:  
```java
public class CustomLogback extends ClassicConverter {

    private long start = System.nanoTime();

    /**
     * Данными метод возвращает количество наносекунд, прошедших с
     * момента его создания.
     */
    @Override
    public String convert(ILoggingEvent iLoggingEvent) {
        long nowInNanos = System.nanoTime();
        return Long.toString(nowInNanos - start);
    }
}
```
Добавления в файл-конфигураций:
```xml
    <conversionRule conversionWord="nanos"
                    converterClass="com.accenture.usefultricks.logback.CustomLogback" />
```


***
Для более подробного ознакомления с данном темой рекомендуется обратиться к [документации](http://logback.qos.ch/manual/layouts.html).