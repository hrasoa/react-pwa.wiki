    
    $ minikube start --vm-driver=xhyve
    $ kubectl config use-context minikube
    $ eval $(minikube docker-env)
    $ docker build -t node:local --build-arg APP_ENV=production .
    $ docker build -t nginx:local ./docker/nginx/
    $ docker build -t mysql:local ./docker/mysql/
    $ kubectl apply -f k8s/services/
    $ kubectl apply -f k8s/development/mysql.yml
    $ kubectl apply -f k8s/development/app.yml -f k8s/development/ingress.yml