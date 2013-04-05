## Пример конфига (рабочий вариант, но в большинствен своем не верный)

```bash
proxy_cache_path /var/cache/nginx/maps.api levels=1:2 
                 keys_zone=statcache:15m 
                 inactive=60m max_size=500m;

server {

        listen 80;
        server_name maps.api.dev.kiev.test;

        location / {
                expires 10m;
                proxy_pass http://127.0.0.1:3000;
                proxy_set_header Host $http_host;
        }

        location ~ (js|css)$ {
                gzip on;
                gzip_min_length 1100;
                gzip_buffers 16 8k;
                gzip_comp_level 3;
                gzip_types application/x-javascript text/css;

                expires 14d;

                proxy_pass http://127.0.0.1:3000;
                proxy_set_header Host $http_host;

                proxy_cache_key $host$uri#is_args$args;

                proxy_cache statcache;
                proxy_cache_valid 200 302 304 10m;
                proxy_cache_valid 301 1h;
                proxy_cache_valid any 1m;

        }

}
```