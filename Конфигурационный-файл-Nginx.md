```
proxy_cache_path /var/cache/nginx/mapsapi2 levels=1:2 keys_zone=mapsapi2:15m inactive=60m max_size=500m;
server {
        listen          80;

        server_name     maps.api.2gis.ru;

        access_log      /var/log/nginx/maps.api.2gis.ru/access.log main;

        root            /var/www/applications/maps.api.2gis.ru/1.0/live/public/;
        charset         utf-8;

        include                 fastcgi_params;
        fastcgi_param           SCRIPT_FILENAME $document_root/index.php;
        fastcgi_param           SERVER_NAME     $host;
        fastcgi_intercept_errors off;

        location ~ /\. {  return 404;  }

        location  /images/ {
                expires         1m;
        }

        location  / {
                location ~ \.php$ {
                        fastcgi_pass    php-local;
                        sendfile        off;
                        expires         1d;
                }
                gzip_static             on;
                try_files               $uri @php;
                expires                 1w;
        }

        location  @php {
                fastcgi_pass    php-local;
                sendfile        off;
                expires         1d;
        }

        location /2.0 {
                alias           /var/www/applications/mapsapi2/public;
                index           index.html;
                expires         10m;
                gzip_static     on;

                proxy_cache mapsapi2;
                proxy_cache_valid 200 302 304 10m;
                proxy_cache_valid 301 1h;
                proxy_cache_valid any 1m;

                location ~ ^/2.0/(css|js)$ {
                        proxy_pass              http://127.0.0.1:3000;
                        proxy_set_header        Host $http_host;

                        gzip on;
                        gzip_min_length 1100;
                        gzip_buffers 16 8k;
                        gzip_comp_level 3;
                        gzip_types application/x-javascript text/css;

                        expires         31d;
                }

        }

        location  /logs/ {
                autoindex       on;
                alias           /var/log/nginx/maps.api.2gis.ru/;
                if ($not_admins) {
                        return  404;
                }
        }

}
```