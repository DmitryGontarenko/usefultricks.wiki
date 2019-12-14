# Установка ActiveMQ  
## Windows  
Заходим на сайт ActiveMQ - https://activemq.apache.org/download.  
Выбираем необходимую версию (на момент написания это ActiveMQ 5), скачиваем и распаковываем архив для Windows.  
Перед запуском проверьте, какая версия Java у вас установлена, это можно сделать командой `java -version`. Для работы необходима как минимум Java 8!  
Запуск ActiveMQ производится командой - `apache-activemq-5.15.10\bin activemq start`  
_Для того что бы быстро зайти через консоль в папку bin, находясь в ней нужно выделить путь и набрать `cmd`._  
Так же можно установить ActiveMQ в качестве Службы Windows - для этого необходимо зайти в папку win 32/64 и запустить InstallService.bat `apache-activemq-5.15.10\bin\win64 InstallService.bat`, для удаления UninstallService.bat соответственно. Желательно делать это так же через консоль, для того что бы видеть возможные исключения.  
Заходим в Службы и находим ActiveMQ, через контекстное меню нажимаем Запустить.  
Так же важно убедиться в том, что путь до запускаемого файла `activemq` не содержит букв русского алфавита, иначе получите подобную ошибку при запуске - `Illegal character in hostname at index 10: ws://Admin-ПК:61614`.  
Все логи при запуске можно посмотреть в консоли, но удобнее это сделать через файл, он находится по по пути `apache-activemq-5.15.10\data activemq.log`.  
Если все запустилось - открываем браузер и проверяем http://localhost:8161/index.html. Переходим по одной из двух гиперссылок `Manage ActiveMQ broker` на панель администрирования, данные для входа - admin, admin.  
Если вы зашли на главную страницу ActiveMQ, но при переходе по ссылке `Manage ActiveMQ broker` начинается бесконечная загрузка - отключите рекламные блокировщики или попробуйте другой браузер.  
Теперь с ActiveMQ можно работать.  
[Официальная документация](https://activemq.apache.org/getting-started)  

# Настройка
## Spring-boot
Настраиваем конфигурацию в `application.properties`:  
```xml
spring.activemq.broker-url=tcp://localhost:61616
spring.activemq.user=admin
spring.activemq.password=admin
```
Класс `Application`:  
```java
@SpringBootApplication
@EnableJms
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(JmsspringApplication.class, args);
    }
}
```
Создаем класс `Listener`:
```java
@Component
public class Listener {
    @JmsListener(destination = "inbound.queue")
    @SendTo("outbound.queue")
    public String receiveMessage(Message message) throws JMSException {
        TextMessage textMessage = (TextMessage) message; // получит из очереди inbound.queue
        System.out.println("Received message " + textMessage.getText());

        String jsonMessage = textMessage.getText();
        Map map = new Gson().fromJson(jsonMessage, Map.class);

        return "Hello " + map.get("name"); // вернет в очередь outbound.queue
    }
}
```
Класс `Listener` отвечает за прослушивание сообщений из входящей очереди и их обработку.  
Аннотация `@JmsListener` помечает метод как цель для прослушивания JMS-сообщений в указанном месте назначения, в данном случае это - `inbound.queue`.  
Аннотация `@SendTo` отвечает за отправку возвращаемого значения метода `receiveMessage()` в пункт назначения, в данном случае это - `outbound.queue`.  
Метод `receiveMessage()` получает сообщение в формате json из очереди _inbound.queue_, помещает его в коллекцию типа Map и возвращает в очередь _outbound.queue_ сообщения типа "Hello + name".  

Проверим работу этого метода, для этого зайдем на панель администрирования ActiveMQ, раздел Queues, выберем нужную нам очередь - inbound.queue и в столбце Operations нажмем Send To. Появится форма отправки сообщения, введем в Message body сообщение типа json:  
```json
{
  "name": "John",
  "age": 23
}
```
После того, как мы нажали Send, возвращаемся обратно в раздел Queues и выбираем очередь outbound.queue. Заходим в последнее полученное сообщение и в поле Message Details видим - Hello John.  
Так же в консоли запущенного приложения можно увидеть:
```json
Received message {
  "name": "John",
  "age": 23
}
```