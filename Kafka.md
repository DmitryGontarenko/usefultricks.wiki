zookeeper:  

Скачиваем - https://zookeeper.apache.org/releases.html#download
`tar -xvf apache-zookeeper-3.7.0-bin.tar.gz`  
tar.exe является средством архивирования данных в Windows 10.  
Используемые параметры:  
`-x` - извлечь файлы из архива;  
`-v` - подробный режим вывода информации на экран;  
`-f` < filename > - путь и имя файла архива.  

Копируем файл "conf/zoo_sample.cfg" и меняем название на "zoo.cfg".
dataDir=C:\Users\user\Downloads\apache-zookeeper-3.7.0

Создаем переменную среды ZOOKEEPER_HOME c путем C:\Users\user\Downloads\apache-zookeeper-3.7.0
и добавляем в Path - %ZOOKEEPER_HOME%\bin
Также возможен запуск через zkServer.cmd

kafka:
Скачиваем - https://kafka.apache.org/downloads  
_Для того, что бы избежать ошибок при запуске (типа the input line is too long), следует разместить скаченную папку прямо на диске C и сократить ее наименование, например с kafka_2.12-2.7.0 на kafka-2.7.0._  
Создаем в корне папку data, а в ней две подпапки - zookeeper и kafka-logs.  


В файле config/zookeeper.properties
Находим и изменяем строку на dataDir=C:\kafka-2.7.0\data\zookeeper

В файле config/server.properties
Находим и изменяем строку на log.dirs=C:\kafka-2.7.0\data\kafka-logs

Открываем cmd в папке bin\windows и запускаем zookeeper:
`zookeeper-server-start.bat ../../congif/zookeeper.properties`  

Далее запускаем kafka:
`kafka-server-start.bat ../../congif/server.properties`  


### Sources
[TAR - архивирование данных в Windows 10](https://ab57.ru/cmdlist/tar.html)  
[Install Apache Kafka on Windows](https://www.goavega.com/install-apache-kafka-on-windows/)  