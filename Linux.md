# Команды
В директории `/home` находятся папки пользователей

| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Поиск подстроки и подсветка результата. Можно использовать как для файла, так и для результата какой-либо команды _(i - ignore case sensetive)_. | `grep [string]` | `grep -i A ~/Desktop/alphabet.txt` or `cat alphabet.txt \| grep A` | 
| Поиск можно проводить используя регулярные выражения | `grep -E "[regax]" [file]` | `grep -E "[A-Za-z\-\_\.]*@[A-Za-z]*.[A-Za-z]{2,5}" emails.txt` | 

### Перенаправление ввода/вывода
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Перенаправить ответ (результат команды) в файл. Если файл с таким именем уже существует, он будет перезаписан | `>` | `sort characters.txt > alphabet.txt` | 
| Добавляет ответ (результат команды) в конец файла, содержимое существующего файла не сотрется | `>>` | `sort characters.txt >> alphabet.txt` | 
| Перенаправить ответы с ошибками в файл | `2>` | `grep dmitrii /etc/* 2> errors.txt` | 
| Перенаправить успешные и ошибочные ответы в разные файлы | `> 2>` | `grep dmitrii /etc/* > success.txt 2> errors.txt` | 
| Перенаправить все ответы в один файл | `&>` | `grep dmitrii /etc/* &> results.txt` | 


### Архивация и компрессия
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Упаковать в архив одну или несколько директорий или файлов (c-create, v-verbose, f-file).  | `tar cf [object]` | `tar cvf mytar.tar file1.txt file2.txt` | 
| Разархивировать tar-файл (x-extract) | `tar xf [tar_file]` | `tar xvf mytar.tar` | 
| Вывести содержимое tar-файла | `tar tf [tar_file]` | `tar tf mytar.tar` | 
| Компрессия с помощью **gzip** | `gzip [object]` | `gzip mytar.tar` | 
| Декомпрессия с помощью **gzip** | `gunzip [archive]` | `gunzip mytar.tar.gz` | 
| Компрессия с помощью **bzip2** | `bzip2 [object]` | `bzip2 mytar.tar` | 
| Декомпрессия с помощью **bzip2** | `bunzip2 [archive]` | `bunzip2 mytar.tar.bz2` | 
| Компрессия с помощью **xz** | `xz [object]` | `xz mytar.tar` | 
| Декомпрессия с помощью **xz** | `unxz [archive]` | `xz mytar.tar.xz` | 
| Компрессия с помощью **zip** | `zip -r [name] [object]` | `zip -r myzip.zip file.txt` | 
| Декомпрессия с помощью **zip** | `unzip [archive]` | `unzip myzip.zip` | 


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