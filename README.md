# K8s Web App

A simple static page served by Nginx that shows which Pod answered the request.

Docker Hub: https://hub.docker.com/r/mahmoudkhadr/k8s-web-app

## Run with Docker
    docker build -t mahmoudkhadr/k8s-web-app:v1 .
    docker run -d --name web -p 8080:80 mahmoudkhadr/k8s-web-app:v1
Open http://localhost:8080

## Push to Docker Hub
    docker login
    docker push mahmoudkhadr/k8s-web-app:v1

## Deploy on Kubernetes
    kubectl apply -f k8s/
    kubectl get pods
Open http://localhost:30080 (Docker Desktop) or run `minikube service web-app-service`.
