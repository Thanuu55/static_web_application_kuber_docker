# static_web_application_kuber_docker
# 🚀 Kubernetes Cluster Application (Maven + Docker + Kubernetes)

## 📌 Project Overview

This project demonstrates a complete **end-to-end deployment pipeline** using:

* Docker (Containerization)
* Kubernetes (Cluster Deployment)
* Nginx (Web Server)
* GitHub (Version Control)

---

## 🖥️ System Requirements

### 🔹 Master Node

* RAM: 15 GB
* CPU: 2 Core
* Instance: c7 flexlarge
* Terminal: MobaXterm

### 🔹 Worker Node

* RAM: 15 GB
* CPU: 2 Core
* Instance: c7 flexlarge
* Terminal: MobaXterm

---

## ☸️ Kubernetes Cluster Setup

### 🔹 Master Node Setup

```bash
sudo su -
apt update
curl -sL https://tinyurl.com/mt346aen | bash
```

Copy join command:

```bash
kubeadm join 172.31.39.174:6443 --token 7kys91.numzurqmjn61d2ec \
--discovery-token-ca-cert-hash sha256:c12d5b10ff69cf12793a6d590853f932accefb224cce9c53a0439f02da2bdef
```

---

### 🔹 Worker Node Setup

```bash
sudo su -
apt update
curl -sL https://tinyurl.com/yvmvxmzb | bash

kubeadm join 172.31.39.174:6443 --token 7kys91.numzurqmjn61d2ec \
--discovery-token-ca-cert-hash sha256:c12d5b10ff69cf12793a6d590853f932accefb224cce9c53a0439f02da2bdef
```

---

## 🌐 Nginx Application Setup

Create `index.html` and `Dockerfile`

### Dockerfile

```dockerfile
FROM nginx:alpine

RUN rm -rf /usr/share/nginx/html/*

COPY index.html /usr/share/nginx/html/

CMD ["nginx", "-g", "daemon off;"]

EXPOSE 80
```

---

## 🐳 Docker Installation & Fix

```bash
apt install docker.io -y

apt --fix-broken install -y
apt upgrade -y
sudo dpkg --configure -a

dpkg --get-selections | grep hold

sudo apt-get install -y docker-ce docker-ce-cli containerd.io

systemctl status docker
```

---

## 🐳 Docker Build & Push

```bash
docker build -t app .
docker images

docker tag app thanushrii/app

docker login -u thanushrii

docker push thanushrii/app:latest
```

---

## 📄 Kubernetes YAML (thanu.yml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flipkart
  labels:
    app: web
spec:
  replicas: 1
  selector:
    matchLabels:
      env: prod
  template:
    metadata:
      labels:
        env: prod
    spec:
      containers:
        - name: login
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: flipkart-svc
spec:
  type: NodePort
  selector:
    env: prod
  ports:
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30007
```

---

## 🚀 Deployment Commands

```bash
kubectl apply -f thanu.yml
kubectl delete -f thanu.yml
```

---

## 📌 Author

Thanu Project Setup

---
