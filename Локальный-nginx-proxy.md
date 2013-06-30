Пример настройки nginx для проксирования запросов на node.js (для удобной локальной разработки):

1. Прописываем в /etc/hosts:
```
127.0.0.1    maps.api.2gis.dev
```
2. Добавляем виртуальный хост nginx:
```
sudo touch /etc/nginx/sites-available/mapsapi2.conf
```
с такими настройками:
```
server {
    listen       80;
    server_name  maps.api.2gis.ru maps.api.2gis.dev;
    root /var/www/applications/mapsapi2/public;
    access_log /var/log/nginx/mapsapi2/access.log;
    error_log /var/log/nginx/mapsapi2/error.log;

    location /2.0 {
        alias           /var/www/applications/mapsapi2/public;
        index           index.html;
        location ~ ^/2.0/(css|js)$ {
            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
        }
    }
}
```
3. Создаем symlink
```
sudo ln -s /etc/nginx/sites-available/mapsapi2.conf /etc/nginx/sites-enabled/mapsapi2.conf
```
4. Проверяем корректность конфигурации nginx:
```
sudo nginx -t
```
5. Перезапускаем nginx
```
sudo service nginx restart
```
5. Заходим
`http://maps.api.2gis.dev/2.0/local.html`