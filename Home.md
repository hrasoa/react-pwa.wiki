Folder structure:
```
app/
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

production.yml
```yml
version: "2"
services:
  app:
    command: [npm, "start"]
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

Commands:
```shell
$ docker-sync start
$ docker-compose up -d
```
```shell
$ docker-compose run app npm run build:prod
$ docker-compose -f docker-compose.yml -f production.yml up -d
```