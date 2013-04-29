```
server {
    listen       80;
    server_name  mapsapi2.local;
    root /var/www/applications/mapsapi2/public;


    location /2.0 {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
    }
}
```