Kafka -  распределенный брокер сообщений, работающий в стриминговом режиме.  
Брокер - система, обеспечивающая возможность взаимодействия приложений между собой с помощью отправки сообщений от источника данных (producer) к принимающей стороне (consumer).  
Producer - поставщик данных.  
Consumer - потребитель данных.  

Сообщение (событие) в Kafka - это данные, которые поступают Kafka из какого либо сервиса, хранятся на узлах (нодах) Kafka и читаются другими сервисами. Сообщение состоит из:  
Key - опциональный ключ, нужен для распределения сообщений по кластеру;  
Value - массив байт, бизнес-данные;  
Timestamp - текущее системное время, устанавливается отправителем или кластером во время обработки;  
Headers - пользовательские атрибуты key-value, которые прикрепляют к сообщению.  

Какие преимущества у такой распределенной системы.  
Без брокера producer должен знать основного consumer и резервного, если основной недоступен. К тому же, поставщикам данных придется самостоятельно регистрировать новых consumers. С помощью брокера producer просто отправляют данные в единый узел.  

### Zookeeper
**ZooKeeper** - это сервис, который используется для обслуживания данных имен и конфигурации, а также для обеспечения гибкой и надежной синхронизации в распределенных системах. Zookeeper отслеживает статус узлов кластера Kafka, а также отслеживает темы Kafka, разделы и т.д.  

**Установка Windows:**  
1. Скачиваем - https://zookeeper.apache.org/releases.html#download  
2. Распаковываем `tar -xvf apache-zookeeper-3.7.0-bin.tar.gz`  
_tar.exe является средством архивирования данных в Windows 10._  
_используемые параметры:_  
_`-x` - извлечь файлы из архива;_  
_`-v` - подробный режим вывода информации на экран;_  
_`-f` < filename > - путь и имя файла архива._  
3. Копируем файл _conf/zoo_sample.cfg_ и меняем название на _zoo.cfg_  
4. В файле _zoo.cfg_ прописываем путь до директории - _dataDir=C:\Users\\[username]\Downloads\apache-zookeeper-3.7.0_  
5. Создаем переменную среды _ZOOKEEPER_HOME_, прописываем путь до директории - _C:\Users\\[username]\Downloads\apache-zookeeper-3.7.0_ и добавляем в Path - _%ZOOKEEPER_HOME%\bin_  
6. Запускаем в командной строке командой `zkserver` или вручную, файлом _zkServer.cmd_  

### Kafka
**Kafka** - распределенный программный брокер сообщений.  

**Установка Windows:**  
1. Скачиваем - https://kafka.apache.org/downloads (binary дистрибутив)  
_Для того, что бы при запуске избежать ошибки the input line is too long, следует разместить скаченную папку прямо на диске C и сократить ее наименование, например с kafka_2.12-2.7.0 на kafka-2.7.0._  
2. Создаем в корне папку _data_, а в ней две подпапки - _zookeeper_ и _kafka-logs_.  
3. В файле _config/zookeeper.properties_ находим и изменяем строку на _dataDir=C:\kafka-2.7.0\data\zookeeper_  
4. В файле _config/server.properties_ находим и изменяем строку на _log.dirs=C:\kafka-2.7.0\data\kafka-logs_  
4. Открываем cmd в папке _bin\windows_ и запускаем zookeeper:  
`zookeeper-server-start.bat ../../config/zookeeper.properties`  
далее в новом окне запускаем kafka:  
`kafka-server-start.bat ../../config/server.properties`  

### Example
Создадим минимальный пример Продюсера и Консюмера:  
С помощью spring-init создаем проект, добавляя `spring-boot-starter-web` и `spring-kafka`  
Создаем контроллер для отправки сообщений:  
```java
@RestController
@RequestMapping("msg")
public class MsgController {

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    @PostMapping
    public void sendMsg(String msgId, String msg){
        kafkaTemplate.send("my_topic", msgId, msg);
    }
}
```
Объект `KafkaTemplate<K, V>` нужен для отправки сообщений. Первый параметр - это тип ключа, второй - самого сообщения.  
Первым параметром метода `send()` является топик/тема, в которую будет отправляться сообщение, и на которую могут подписаться консьюмеры, чтобы их получать. Если топик, указанный в методе `send()` не существует, он будет создан автоматически.  

Создаем слушателя:  
```java
@EnableKafka
@SpringBootApplication
public class KafkaApplication {

	@KafkaListener(topics="my_topic")
	public void msgListener(String msg){
		System.out.println(msg); // выводим полученное сообщение
	}

	public static void main(String[] args) {
		SpringApplication.run(KafkaApplication.class, args);
	}
}
```
Класс, в котором будет создаваться консьюмер, необходимо пометить аннотацией `@EnableKafka`.  

В файле настроек _application.property_ необходимо указать идентификатор консьюмера параметром _groupe-id_:  
```properties
spring.kafka.consumer.group-id=kafka_test_app
```

Настройка завершена. Теперь можно попробовать отправить POST-запрос через Postmen.  
Указать URL `http://localhost:8080/msg`, а в теле запроса добавить параметры `msgId:1` и `msg:Hello world!`  
В случае успеха, в консоли должно отобразиться отправленное сообщение - `Hello world!`.  

### Kafkatool
**Kafkatool (или Offset Explorer)** - это графический интерфейс Kafka.  

**Установка**  
1. Скачать дистрибутив https://www.kafkatool.com/download.html  
2. После установки создать новое подключение.  
Параметр _Cluster name_ может быть любым;  
Параметр _Kafka Cluster Version_ устанавливаем в зависимости от версии Kafka.  

После успешного подключения нам доступна информация о всех брокерах, консьюмерах и топиках.  
Например, можно зайти в топик _my_topic_ (созданный в примере выше) и во вкладке _Data_ посмотреть все отправленные продюсером сообщения (_предварительно нажав кнопку Retrieve Messages_).  
Во вкладке _Properties_ можно указать _Content Types_ для _Key_ и _Value_, т.е. корректный тип для отображения ключа и значения сообщений.  

### Conduktor
**Conduktor** - это графический интерфейс Kafka.  

**Установка**  
1. Скачать дистрибутив - https://www.conduktor.io/download/  
2. Установить и запустить. Сервер Kafka должен подхватиться автоматически.  

После успешного подключения нам доступна информация о всех брокерах, консьюмерах и топиках.  
Например, можно зайти в топик _my_topic_ (созданный в примере выше). Для этого заходим во вкладку _Topics_, выбираем топик и нажимаем _View the data ..._, после этого откроется окно с детальной информацией о топике, включая настройки типа данных для параметров ключ-значение.  
После нажатия на кнопку _START_ программа будет монитирить новые входящие сообщения, а нажав кнопку _Details_ у сообщения, можно увидеть его детальную информацию.  


### Sources
[TAR - архивирование данных в Windows 10](https://ab57.ru/cmdlist/tar.html)  
[Install Apache Kafka on Windows](https://www.goavega.com/install-apache-kafka-on-windows/)  
[Habr. Apache Kafka для чайников](https://m.habr.com/ru/post/496182/)  
[GUI for Apache Kafka](https://medium.com/enfuse-io/gui-for-apache-kafka-e52698b00c42)  