# РГР з операційних систем

Розгортання WordPress за допомогою Docker Compose на Ubuntu.
Виконав: Тобольський А. В., група ПП-23.

## Сервіси

| Сервіс | Образ | Призначення |
|---|---|---|
| db-tobolskyi | mysql:8.0 | база даних, том `dbdata` |
| wordpress-tobolskyi | wordpress:5.1.1-fpm-alpine | WordPress і PHP-FPM, порт 9000 |
| webserver-tobolskyi | nginx:1.15.12-alpine | вебсервер, порти 80 і 443 |

## Запуск

1. Скопіювати приклад змінних і вписати свої паролі:

   ```bash
   cp .env.example .env
   ```

2. Додати домен у `/etc/hosts`:

   ```
   127.0.0.1 anton-tobolskyi.local www.anton-tobolskyi.local
   ```

3. Створити ключ і самопідписаний сертифікат:

   ```bash
   cd nginx-conf
   openssl genrsa -out anton-tobolskyi.key 2048
   openssl req -new -x509 -key anton-tobolskyi.key -out anton-tobolskyi.crt -days 365
   cd ..
   ```

4. Запустити контейнери:

   ```bash
   docker compose up -d
   docker compose ps
   ```

5. Відкрити https://anton-tobolskyi.local

Файл `.env` і приватний ключ у репозиторій не додаються.
