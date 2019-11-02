## Подключение Logback
1. Для начала необходимо подключить зависимости:  
```xml
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-core</artifactId>
            <version>1.2.3</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.2.3</version>
        </dependency>
```
2. Создать файл с именем logback.xml в папке src/main/resoures (путь по умолчанию).  
Структура документа описана в [этом разделе](https://github.com/DmitryGontarenko/usefultricks/wiki/Configuration#configurationfile).  
[Здесь](https://github.com/DmitryGontarenko/usefultricks/blob/master/src/main/resources/logback.xml) есть пример конфигурации для вывод логов в консоль и запись в файл.  
3. Настроить параметры логгирование можно так же через [application.yml](https://github.com/DmitryGontarenko/usefultricks/blob/master/src/main/resources/application.yml):  
```yml
logging:
  config: classpath:logback.xml
  level:
    root: error
```