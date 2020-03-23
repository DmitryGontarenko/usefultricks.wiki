# Команды
В директории `/home` находятся папки пользователей


### Учетные записи
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Вывести текущего пользователя | `whoami` | - | 
| Переключиться на другого пользователя (switch user) | `su [username]` | `su admin` | 
| Показать, в каких группах состоит пользователь | `id [username]` | `id admin` | 
| Добавить пользователя в группу (a-append, G-group) | `sudo usermod -aG [group] [username]` | `sudo usermod -aG sudo admin` | 
| Удалить пользователя из группы | `sudo deluser [username] [group]` | `sudo deluser admin sudo` | 

### Сетевые команды
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Вывести все сетевые устройства | `ifconfig`/`ip a` | - | 
| Проверить соединение с ресурсом | `ping [address]` | `ping www.google.com` | 

###  Загрузка и установка файлов
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Скачать файл из интернета | `wget [address_to_file]` | `wget https://ubuntu.ru/img/logo_ru.png` | 
| Скачать и установить пакет из linux-репозитория | `sudo apt-get install [package]` | `sudo apt-get install nmap` | 
| Обновить индексы linux-репозитория | `sudo apt-get update` | - | 
| Обновить установленные пакеты | `sudo apt-get upgrade` | - | 
| Вывести расположения установленного пакета | `whereis [package]` | `whereis nmap` | 
| Удалить установленный пакет | `sudo apt-get remove [package]` | `sudo apt-get remove nmap` | 