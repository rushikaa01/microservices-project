# Microservices CI/CD DevOps Project

## Stack
- Docker
- Jenkins
- Kubernetes
- Spring Boot
- Node.js

## Flow
Git → Jenkins → Build → Docker → Push → Kubernetes Deploy

## Run Locally

Build services
mvn clean package
npm install

Deploy
kubectl apply -f k8s/

## Author
DevOps Portfolio Project