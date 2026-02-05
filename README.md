# Project 3: Kubernetes CI/CD Demo App

## Overview
This project demonstrates deploying a containerized FastAPI application on **Kubernetes** using **Minikube**. 
It Covers:
- Docker containerization 
- kubernetes Deployment and Service 
- Scaling replicas dynamically
- Rolling Updates (zero downtime)
- Self-healing pods
- Debugging & logs

This project showcases real-world DevOps skills for **portfolio & interviews**.

---

## Problem
We need a robust deployment pipeline for a web applications that ensures:
1. High availability (scaling & self-healing)
2. Continuous updates without downtime (rolling updates)
3. Easy debugging and monitoring

---

## Tech Stack
- Python 3 + FastAPI
- Docker
- Kubernetes (Minikube)
- Bash / Git

---

## Project Structure
project3-kuebernetes-app/
                         main.py
          |
   Dockerfile
          |
   deployment.yaml
          |
   service.yaml
          |
   README.md

---

## Phase 1 - Kubernetes Deployment 
1. Build docker image inside Minikube

```bash 
eval $(/c/Users/abc/Downloads/minkiube.exe docker-env)
docker build -t project3-app:v1 .
```
2. Deploy App
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods -o wide
kubectl get svc
```

3. Access App in Browser
``` bash
/c/Users/abc/Downloads/minikube.exe service project3-service
```

Or via port-forward
```bash
kubectl port-forward svc/project3-service 8000:8000
#Open http://localhost:8000
```

## Phase 2 - Portfolio-Ready Features
1. Rolling Updates (Zero Downtime)
```bash
# Update main.py
docker build -t project3-app:v2 .
kubectl apply -f deployment.yaml
kubectl rollout status deployment/project3-deployment
kubectl get pods -o wide 
```
- Old pods Terminates automatically 
- New pods start - Zero Downtime

2. Scaling Replicas 
```bash
kubectl scale deployment project3-deployment --replicas=4 
kubectl get pods -o wide 
```
3. Self Healing
```bash
kubectl delete pod -l app=project3
kubectl get pods -o wide
```
- Kubernetes recreates deleted pods automatically
4. Debugging & Logs
```bash
kubectl logs <pod-name>
kubectl logs -f <pod-name> # follw live logs
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```
5. Access update app
```bash
/c/Users/abc/Downloads/minikube.exe service project3-service 
```

## Screenshots 
1. Browser running app 
[App is running in browser](images/project3-ss4.png)

2. Pods running replicas 
[kubectl get pods -o wide](images/project3-ss1.png)

3. rollout status 
[kubectl rollout status deployment/project3-deployment](images/project3-ss5.png)
---

## How to Run Locally
1. Install Minikube & Docker 
2. Clone this repo:
```bash
git clone 
https://github.com/<your-username>/project3-k8s-app.git
cd project3-k8s-app
```
3. Follow Phase 1 commands to deploy
4. Make changes -> follow phase 2 workflow to update & scale 

## Key Takeaways 
- Demonstrates real-world kubernetes deployment skills
- Show ability to update, scale, and maintain apps with zero downtime
- Debugging & logs provide visibility into running pods 
- Perfect for portfolio or intervies demonstration
