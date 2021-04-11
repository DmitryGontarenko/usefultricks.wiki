Установка  
Скачиваем дистрибутив Valut с [официального сайта](https://www.vaultproject.io/downloads).  
Переходим в скаченную папку с исполняемым файлом vault и открываем консоль (Shift + ПКМ для PowerShell).  
Для запуска прописать - `.\vault.exe server -dev`.  
Что бы упростить запуск, можно добавить путь до файла в переменную среды (PATH), для этого нужно прописать в консоли - `setx PATH "C:\Downloads\vault_1.7.0_windows_amd64"`. Теперь можно запускать vault с любого "места" в системе.  
После запуска сервера vault, можно зайти на UI и проверить его работоспособность - http://localhost:8200/ui/vault/auth?with=token.  
Для авторизации выбираем метод Token, а сам токен копируем из консоли (он будет выделен другим цветом).  
_Так как сервер запущен в developer-моде, после его остановки - все данные исчезнут._  

# Sources
[YouTube. Vault Installation - Windows Host Machine](https://www.youtube.com/watch?v=xyx9K_j_HXg)  