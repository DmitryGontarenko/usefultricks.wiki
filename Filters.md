## Contents
 * [Review](#Variables)
 * [Custom Filter](#CustomFilter)
 * [LevelFilter](#LevelFilter)
 * [ThresholdFilter](#ThresholdFilter)
 * [EvaluatorFilter](#EvaluatorFilter)

## Review 
Для сценария конфигурации (appender) можно задавать различного рода фильтры.

## [CustomFilter](http://logback.qos.ch/manual/filters.html#yourOwnFilter)
Можно создать собственный фильтр, для этого необходимо расширить свой класс абстрактным классом Filter.

*Пример:*
```java
public class FilterLogback extends Filter<ILoggingEvent> {

    @Override
    public FilterReply decide(ILoggingEvent iLoggingEvent) {
        if (iLoggingEvent.getMessage().contains("Custom error")) {
            return FilterReply.ACCEPT;
        } else {
            return FilterReply.NEUTRAL;
        }
    }
}
```
В данном примере метод decide вернет ACCEPT, если в сообщении события будет содержаться строка "Custom error" и NEUTRAL в остальных случаях.

Далее необходимо подключить созданный фильтр к файлу конфигураций: 
 
*Пример:*  
 ```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="com.accenture.usefultricks.logback.FilterLogback" />
        ...
    </appender>
```

## [LevelFilter](http://logback.qos.ch/manual/filters.html#levelFilter) 
Фильтрация происходит на основе точного соответствия уровня события логгирования.

*Пример:*
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>INFO</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        ...
    </appender>
```

## [ThresholdFilter](http://logback.qos.ch/manual/filters.html#thresholdFilter)
Отфильтровывает все события которые равны или ниже указанного, все события выше по иерархии будут отклонены (DENY)

*Пример:*
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>INFO</level>
        </filter>
        ...
    </appender>
```

## [EvaluatorFilter](http://logback.qos.ch/manual/filters.html#evalutatorFilter)
Принимает блок языка Java, который возвращает логическое значение. В примере, если выражение "return message.contains("Custom")" вернет true, то все записи, содержащие такое сообщение, будут удалены (DENY)

*Пример:*
```xml
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <filter class="ch.qos.logback.core.filter.EvaluatorFilter">
            <evaluator>
                <expression>return message.contains("Custom");</expression>
            </evaluator>
            <OnMatch>DENY</OnMatch>
            <OnMismatch>NEUTRAL</OnMismatch>
        </filter>
        ...
    </appender>
```

-------------------

Для более подробного ознакомления с данном темой рекомендуется обратиться к [документации](http://logback.qos.ch/manual/filters.html).