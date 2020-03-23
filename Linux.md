# Команды
В директории `/home` находятся папки пользователей

### Архивация
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Упаковать в архив одну или несколько директорий или файлов (c-create, v-verbose, f-file).  | `tar cf [target]` | `tar cvf mytar.tar file1.txt file2.txt` | 
| Разархивировать tar-файл (x-extract) | `tar xf [tar_file]` | `tar xvf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 

### Сжатие
| | Описание | Команда | Пример |
| ------- | ------- | ------- | ------- |
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 

### Процессы
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Запустить менеджер процессов | `top` | - | 
| Отобразить статистику памяти | `free -h` | - | 
| Отобразить текущие процессы (process state) | `ps` | - | 
| Отобразить ВСЕ процессы (a=все пользователи, x=скрытые процессы) | `ps ax` | `ps ax \| grep VBoxClient` | 

### Текстовые редакторы
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Редактор nano | `nano` | `nano user_list.txt` | 
| Редактор vim | `vim`/`vi` | `vim user_list.txt` | 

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