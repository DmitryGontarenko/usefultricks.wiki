# Команды

### Сетевые команды
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Скачать файл из интернета | `ifconfig ` | `wget https://ubuntu.ru/img/logo_ru.png` | 
| Скачать файл из интернета | `ifconfig ` | `wget https://ubuntu.ru/img/logo_ru.png` | 

###  Загрузка и установка файлов
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Скачать файл из интернета | `wget [address_to_file]` | `wget https://ubuntu.ru/img/logo_ru.png` | 
| Скачать и установить пакет из linux-репозитория | `sudo apt-get install [package]` | `sudo apt-get install nmap` | 
| Обновить индексы linux-репозитория | `sudo apt-get update` | - | 
| Обновить установленные пакеты | `sudo apt-get upgrade` | - | 
| Вывести расположения установленного пакета | `whereis [package]` | `whereis nmap` | 
| Удалить установленный пакет | `sudo apt-get remove [package]` | `sudo apt-get remove nmap` | 