# Kubernetes-Cluster-Management-3
We’ll create a simple 2-tier app:
Backend: Python Flask API
Frontend: HTML page served by Nginx
Goal: Deploy both on Kubernetes cluster, manage with Deployment and Service.
Step 1: Set Up Your Environment
Install Kubernetes locally (if not done)
Use Minikube or Kind:
# Install minikube
minikube start
kubectl get nodes
✅ Make sure the node status is Ready.
Install Docker (needed for building container images)
Step 2: Create Your App
Backend (Flask)
Create folder backend/
Create app.py:
from flask import Flask
app = Flask(__name__)
@app.route("/")
def hello():
    return "Hello from Backend!"
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
    
    Create requirements.txt:
Flask

Create Dockerfile for backend:

FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
Frontend (Nginx HTML Page)
Create folder frontend/
Create index.html:
<!DOCTYPE html>
<html>
<head><title>Frontend</title></head>
<body>
<h1>Hello from Frontend!</h1>
<p>This connects to the Backend API.</p>
</body>
</html>
Create Dockerfile for frontend:
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
Step 3: Build Docker Images
# Backend
docker build -t backend-app ./backend
# Frontend
docker build -t frontend-app ./frontend
Step 4: Push Images to Docker Hub
Create Docker Hub account if you don’t have one.
Tag and push images:
docker tag backend-app <YourDockerHubUsername>/backend-app:1.0
docker push <YourDockerHubUsername>/backend-app:1.0
docker tag frontend-app <YourDockerHubUsername>/frontend-app:1.0
docker push <YourDockerHubUsername>/frontend-app:1.0
Step 5: Create Kubernetes YAMLs
Backend Deployment
backend-deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: <YourDockerHubUsername>/backend-app:1.0
        ports:
        - containerPort: 5000
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
  type: ClusterIP

Frontend Deployment

frontend-deployment.yaml:

apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: <YourDockerHubUsername>/frontend-app:1.0
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
Step 6: Deploy on Kubernetes
kubectl apply -f backend-deployment.yaml
kubectl apply -f frontend-deployment.yaml
kubectl get pods
kubectl get svc
Access frontend app:
minikube service frontend-service
