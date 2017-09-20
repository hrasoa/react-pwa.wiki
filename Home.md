SSL:
chrome://flags/#allow-insecure-localhost
```
openssl req -x509 -sha256 -newkey rsa:2048 -keyout cert.key -out cert.pem -days 1024 -nodes -subj '/CN=localhost'
```

Folder structure:
```
app/
certs/
docker-compose.yml
docker-sync.yml
production.yml
nginx.conf
```

docker-compose.yml
```yml
version: "2"
services:
  nginx:
    image: nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/nginx.conf
    volumes_from:
      - app
    links:
      - app:app
    command: [nginx, -c, /nginx.conf]

  app:
    image: hrasoa/node
    user: devel
    ports:
      - "3000:3000"
      - "3001:3001"
    command: [npm, run, "start:dev"]
    volumes:
      - app-sync:/var/www:nocopy # will be mounted on /var/www

# that the important thing
volumes:
  app-sync:
    external: true
```

docker-sync.yml
```yml
version: "2"

options:  
  verbose: true

syncs:
  #IMPORTANT: ensure this name is unique and does not match your other application container name
  app-sync: #tip: add -sync and you keep consistent names as a convention
    src: './app'
    sync_strategy: unison
    sync_userid: '100'
    sync_excludes: [ '.git', '.DS_STORE', '.idea' ]
```

production.yml
```yml
version: "2"
services:
  nginx:
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.prod.conf:/nginx.conf
      - ./certs:/etc/nginx/ssl
  app:
    command: [npm, start]
```

nginx.conf
```rc
daemon off;
worker_processes 4;

events {
    worker_connections 1024;
}

http {
    upstream node-app {
        server app:3000;
    }

    upstream node-api {
        server app:3001;
    }

    server {
        listen 80;
        server_name localhost;

        location / {
            proxy_pass  http://node-app;
            proxy_redirect  off;
        }

        location /api {
            proxy_pass http://node-api;
        }
    }
}
```
nginx.prod.conf
```
daemon off;
worker_processes 4;

events {
    worker_connections 1024;
}

http {
    gzip on;
    gzip_static on;
    gzip_http_version 1.0;
    gzip_disable "MSIE [1-6].";
    gzip_vary on;
    gzip_comp_level 9;
    gzip_proxied any;
    gzip_types text/plain text/css application/x-javascript text/xml application/xml application/xml+rss text/javascript application/javascript;

    upstream node-app {
        server app:3000;
    }

    upstream node-api {
        server app:3001;
    }

    server {
        listen 80;
        listen [::]:80;
        server_name localhost;
        return 301 https://$host$request_uri;
    }

    server {
        listen [::]:443 ssl http2;
        listen 443 ssl http2;

        ssl                         on;
        ssl_certificate             /etc/nginx/ssl/cert.pem;
        ssl_certificate_key         /etc/nginx/ssl/cert.key; 

        server_name                 localhost;       

        location ~* \.(jpeg|jpg|gif|png|ico|css|bmp|js|gz|map|json)$ {
            include  /etc/nginx/mime.types;
            root /var/www/clientBuild/;
        }

        location / {            
            proxy_pass http://node-app;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme; 
            proxy_set_header Host $http_host;
            proxy_set_header X-NginX-Proxy true;
            proxy_read_timeout 5m;
            proxy_connect_timeout 5m;
            proxy_redirect off;
        }

        location /api {
            proxy_pass http://node-api;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme; 
            proxy_set_header Host $http_host;
            proxy_set_header X-NginX-Proxy true;
            proxy_read_timeout 5m;
            proxy_connect_timeout 5m;
            proxy_redirect off;
        }
    }
}
```

Commands:
```shell
$ docker-sync start
$ docker-compose up -d
```
```shell
$ docker-compose run app npm run build:prod
$ docker-compose -f docker-compose.yml -f production.yml up -d
```