```
server {
        listen 80;
        listen [::]:80;
        server_name stats.needforkill.ru;

        root /var/www/stats.needforkill.ru;

        location ^~ /nfkstats.php {
                # allow only ip addresses you want to get statistics from
                # some examples:
                allow 192.0.2.20;
                allow 198.51.100.194;
                deny all;

                include snippets/fastcgi-php.conf;
                fastcgi_param PATH_INFO $path_info;
                fastcgi_index index.php;
                fastcgi_param REMOTE_ADDR $http_x_real_ip;
                fastcgi_read_timeout 10;
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;

                # max uploaded demo size
                client_max_body_size 8M;
        }

        location / {
                return 301 https://$host$request_uri;
        }
}

server {
        listen 443 ssl;
        listen [::]:443 ssl;
        server_name stats.needforkill.ru;

        ssl_certificate /etc/letsencrypt/live/stats.needforkill.ru/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/stats.needforkill.ru/privkey.pem;
        ssl_trusted_certificate /etc/letsencrypt/live/stats.needforkill.ru/chain.pem;

        # older tls are required for ndm-adapter program to work on older systems (win 7-)
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_dhparam /etc/nginx/certs/dhparams.pem;
        ssl_ciphers EECDH+ECDSA+AESGCM:EECDH+aRSA+AESGCM:EECDH+ECDSA+SHA384:EECDH+ECDSA+SHA256:EECDH+aRSA+SHA384:EECDH+aRSA+SHA256:EECDH:EDH+aRSA:!aNULL:!eNULL:!LOW:!RC4:!3DES:!MD5:!EXP:!PSK:!SRP:!SEED:!DSS:!CAMELLIA;
        ssl_prefer_server_ciphers off;
        ssl_ecdh_curve secp384r1;
        ssl_session_timeout 1d;
        ssl_session_cache shared:SSL:30m;
        ssl_session_tickets off;
        ssl_stapling on;
        ssl_stapling_verify on;

        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";

        root /var/www/stats.needforkill.ru;
        index index.php;
        charset utf-8;

        location ~ /(cron|inc|langs|mods)/.*$ {
                return 403;
        }

        location ^~ /nfkstats.php {
                # nfk servers won't send stats using https anyway, so we can just return 403
                return 403;
        }

        location ^~ /do/new_seasonJGA {
                # url to generate a new season, better do some kind of auth
                auth_basic 'requires auth';
                auth_basic_user_file /etc/nginx/basic-auth.conf;
                deny all;
                try_files $uri /index.php;
        }

        location / {
                if (!-e $request_filename){ rewrite ^(.*)$ /index.php; }
                try_files $uri /index.php;
        }

        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_param PATH_INFO $path_info;
                fastcgi_index index.php;
                fastcgi_param REMOTE_ADDR $http_x_real_ip;
                fastcgi_read_timeout 10;
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
        }

        location ^~ /images {
                expires 1h;
        }

}
```