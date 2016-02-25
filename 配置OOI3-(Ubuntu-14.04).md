建立supervisor的配置文件：

    vim /etc/supervisor/conf.d/ooi3.conf

文件内容如下：

    [program:ooi3]
    command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py
    environment=OOI_SECRET_KEY="这里输入32个大小写英文字母和数字"
    directory=/srv/ooi3
    autostart=true
    autorestart=true
    user=www-data

建立nginx的配置文件

    vim /etc/nginx/sites-available/ooi3.conf

文件内容如下：

    server {
      listen 80;
      server_name 这里写你的域名;
    
      location = /favicon.ico {
        alias /srv/ooi3/static/img/favicon.ico;
      }
      location ^~ /static/ {
        alias /srv/ooi3/static/;
      }
    
      location ~ /kcs/resources/image/world/(.*)\.png$ {
        proxy_connect_timeout 1m;
        proxy_read_timeout 1m;
        proxy_pass http://127.0.0.1:9999;
      }
      location /kcs/ {
        proxy_pass http://203.104.209.102;
      }
    
      location / {
        gzip_vary on;
        gzip_proxied any;
        gzip_types text/html text/plain text/javascript text/css application/javascript application/x-javascript;
    
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Scheme $scheme;
        proxy_connect_timeout 1m;
        proxy_read_timeout 1m;
        proxy_pass http://127.0.0.1:9999;
      }
    
      add_header X-Powered-By Kitakami;
      access_log /var/log/nginx/ooi3.access.log;
      error_log /var/log/nginx/ooi3.error.log;
    }

启用改配置文件：

    ln -s /etc/nginx/sites-available/ooi3.conf /etc/nginx/sites-enable/

启动supervisor和nginx服务：

    service supervisor restart
    service nginx restart
