# Установка
_Установка Docker и работа с ним проводилась в ОС - Ubuntu Mate 18.04.4 x64_  
_ОС была установлена с помощью средств виртуализации - VMware Workstation 12 Pro (12.5.9 build-7535481)_  

**Установка docker:**
1. `sudo apt-get update`
2. `sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common`
3. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. `sudo apt-key fingerprint 0EBFCD88`
5. `echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable" | sudo tee /etc/apt/sources.list.d/docker.list`
6. `sudo apt update`
7. `sudo apt install docker.ce --install-recommends`
8. Проверяем - `docker -v`  

**Установка docker-compose:**
1. `sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
2. `sudo chmod +x /usr/local/bin/docker-compose`
3. Проверяем - `docker-compose -v`  

Пробуем запустить контейнер - `sudo docker run hello-world`  

**Добавим нашего пользователя в группу docker (что бы каждый раз не писать `sudo`):**  
1. `sudo usermod -aG docker <username>`
2. `sudo service docker restart`
3. Перезагружаем ОС
4. Проверяем - `docker images`, команда должна выполниться без ошибок

**Список основных команд:**  
| Описание | Команда  |
| ------- | ------- |
| Добавить пользователя в группу docker | sudo usermod -aG docker <username> | 
| Перезапустить docker | sudo service docker restart | 
| Указать свою учетную запись в docker-hub | docker login | 
| Проверить версию docker | docker -v, docker-compose -v |   

**Образы:**  
| Описание | Команда  |
| ------- | ------- |
| Посмотреть список существующих образов | docker images | 
| Удалить образ с локальной машины | docker rmi [IMAGE ID] |  


**Контейнеры:**  
| Описание | Команда  |
| ------- | ------- |
| Просмотреть ВСЕ контейнеры | docker ps -a | 
| Просмотреть все запущенные контейнеры | docker ps | 
| Просмотр детальной информации о контейнере | docker inspect [NAME] | 
| Запустить/перезапустить контейнер | docker start [NAME] | 
| Остановить запущенный контейнер | docker stop [NAME] | 
| Удалить контейнер | docker rm [NAME] | 
| Удалить ВСЕ контейнеры | run docker rm $(docker ps -aq) | 
| Удалить все остановленные контейнеры | docker rm -v $(docker ps -aq -f status=exited) | 
| Вывести ID остановленных контейнеров | docker ps -aq -f status=exited | 
| Просмотреть изменения в контейнере | docker diff [NAME] | 