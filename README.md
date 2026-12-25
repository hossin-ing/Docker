# Node.js app on Docker and Kubernetes

A small Express web server that returns a message with the hostname,
so you can see which pod answered the request.

## Run with Docker

```bash
docker build -t k8s-web-server:1.2 .
docker run -p 3000:3000 k8s-web-server:1.2
```

Open http://localhost:3000

## Deploy to Kubernetes

The deployment runs 4 replicas, using the image
`hossin91/k8s-web-server:1.2` from Docker Hub.

```bash
kubectl apply -f deploy-recreat-service.yml
kubectl apply -f recreate-servic.yml
kubectl get pods
kubectl get service recreate-service
```

## What I learned

- Writing a Dockerfile
- Kubernetes Deployments and NodePort Services
- The Recreate update strategy
