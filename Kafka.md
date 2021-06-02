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
`zookeeper-server-start.bat ../../congif/zookeeper.properties`  
далее в новом окне запускаем kafka:  
`kafka-server-start.bat ../../congif/server.properties`  


### Sources
[TAR - архивирование данных в Windows 10](https://ab57.ru/cmdlist/tar.html)  
[Install Apache Kafka on Windows](https://www.goavega.com/install-apache-kafka-on-windows/)  
[Habr. Apache Kafka для чайников](https://m.habr.com/ru/post/496182/)  