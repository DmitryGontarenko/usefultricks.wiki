# Команды
В директории `/home` находятся папки пользователей

### Работа с файлами и директориями
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Создать файл | `touch [name]` | `touch emails.txt` | 
| Копировать файл _(-v процесс копирования)_ | `cp [file] [to]` | `cp emails.txt ~/Desktop` | 
| Скопировать рекурсивно одну директорию в другую | `cp -R [dir] [to]` | `cp -R Employees Freelance` | 
| Переместить файл | `mv [file] [to]` | `mv emails.txt ~/Desktop` | 
| Удалить файл | `rm [file]` | `rm emails.txt` | 

Копировать можно сразу несколько файлов. Например, скопируем все файлы в формате `.txt`, командой `cp *.txt ~/Desktop`.  
В Linux файлы, имена которых начинаются с точки, являются скрытыми. Т.е. с помощью команда перемещения `mv emails.txt .emails.txt`, можно скрыть файл.  

### Чтение файлов
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Вывести содержимое файла | `cat [file]` | `cat emails.txt` | 
| Вывести содержимое большого файла _(команда q для выход)_ | `more [file]` | `more emails.txt` | 
| Вывести содержимое большого файла _(поиск по тексту командой /word)_ | `less [file]` | `less emails.txt` | 

### Поиск в файлах
| Описание | Команда | Пример |
| ------- | ------- | ------- |
| Поиск файлов | `find [path] -name "[name]"` | `find . -name "*.txt"` | 
| Сортировать результат вывода файла _(флаг -n для цифр)_ | `sort [file]` | `sort characters.txt` | 
| Получить конкретную строку в файле. _(d-delimiter, f-field)_ | `cut -d "[delimiter]" -f [col_num] [file]` | `cut -d ">" -f 3 emails.txt` | 

Пример выполнения команды **cut**:  
У нас есть файл `employees.txt`, который в каждой строке содержит информацию о сотрудниках. Разделителем для каждого поля служит символ `>`:   
```
petrov.e@gmail.com>Paul>Spring st. 7>24
nasa@gmail.com>Katty>Garbage st. 12>18
microsoft.ru@gmail.com>John>Main st. 5>32
```
И мы хотим получить адрес каждого сотрудника. Для этого выполним команду `cut`, где укажем в качестве разделителя - символ `>`, а строки - цифру 3. В итоге сформировалась команда - `cut -d ">" -f 3 emails.txt`, выполнив ее, получим следующий результат:  
```
Spring st. 7
Garbage st. 12
Main st. 5
```

### Global regular expression print (grep)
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