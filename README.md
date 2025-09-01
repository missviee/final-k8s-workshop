# Kubernetes Workshop - WordPress + MySQL
This repository contains Kubernetes manifests for deploying a WordPress application with a MySQL database.  
It also includes monitoring setup with Grafana and Prometheus.

---

## Project Structure
- `manifests/` → Raw Kubernetes YAMLs (Deployments, Services, PVCs, StatefulSets, Ingress).
- `charts/` → Helm chart wrapping the Kubernetes resources.
- `screenshots/` → Screenshots of the running system and monitoring dashboards.

---

## Prerequisites
- **Minikube** (tested on Minikube v1.34+).
- `kubectl` installed and configured.
- `helm` (v3+) installed.
- `docker` installed.
- AWS CLI configured (for pushing images to **Amazon ECR**).

---

## Components
- WordPress Deployment + Service + Ingress  
- MySQL StatefulSet + Service + PersistentVolumeClaim  
- Grafana & Prometheus (via kube-prom-stack) to monitor container uptime  

---

## 1. Build and Push Docker Images to Amazon ECR
Authenticate Docker to ECR and push images:

```bash
aws ecr get-login-password --region <your-region> \
  | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<your-region>.amazonaws.com

docker build -t wordpress:latest -f manifests/Dockerfile.wordpress .
docker build -t mysql:latest -f manifests/Dockerfile.mysql .

docker tag wordpress:latest <account-id>.dkr.ecr.<your-region>.amazonaws.com/wordpress:latest
docker tag mysql:latest <account-id>.dkr.ecr.<your-region>.amazonaws.com/mysql:latest

docker push <account-id>.dkr.ecr.<your-region>.amazonaws.com/wordpress:latest
docker push <account-id>.dkr.ecr.<your-region>.amazonaws.com/mysql:latest

```
Update your Kubernetes manifests to use these ECR image URLs.

### 2. Install NGINX Ingress Controller
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
```
Verify
```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```
### 3. Deploy the Database
```bash
kubectl apply -f manifests/mysql-pvc.yaml
kubectl apply -f manifests/mysql-service.yaml
kubectl apply -f manifests/mysql-statefulset.yaml
```
### 4. Deploy WordPress
```bash
kubectl apply -f manifests/wordpress-deployment.yaml
kubectl apply -f manifests/wordpress-service.yaml
kubectl apply -f manifests/wordpress-ingress.yaml
```
### 5. Verify
```bash
kubectl get pods
kubectl get svc
kubectl get ingress

Access (port-forward option)
kubectl port-forward svc/wordpress 8080:80
open http://localhost:8080
```

## Notes
If you are running this on a remote Kubernetes cluster (e.g., on EC2), you may need to use SSH port-forwarding to access services locally.

Terminal 1:
```bash
kubectl port-forward svc/wordpress 8080:80
```
Terminal 2:
```bash
curl http://localhost:8080
```
From your local machine with SSH port-forwarding:
```bash
ssh -i <your-keypair>.pem -L 8080:localhost:8080 ubuntu@<your-public-ip>
```
Keep another terminal running:
```bash
kubectl port-forward svc/wordpress 8080:80
```
Now you can open http://localhost:8080 in your local browser.

### 6. Monitoring (kube-prometheus-stack)
Port-forward Grafana:
```bash
kubectl port-forward svc/kube-prometheus-grafana 3000:80 -n monitoring
```
Then open http://localhost:3000
(default user/pass = admin/prom-operator)

Grafana Query Example:
max by (pod, container) (kube_pod_container_status_ready{namespace="default"})

## Create a Panel
### 1. Open Grafana → Dashboards → New Panel
### 2. Select Prometheus as the data source
### 3. Paste the query above
### 4. Choose Graph/Time series visualization
### 5. Save the dashboard as "Container Uptime"

### 7. Helm Chart Packaging
```bash
cd charts/wordpress-mysql
helm install wordpress-mysql .
```
## Screenshots

Here are some screenshots from the Kubernetes project:

![WordPress running](./screenshots/wordpress-load.png)
![Welcome to Grafana](./screenshots/welcome-to-grafana.png)
![All components running](./screenshots/all-running-final-check.png)
![WordPress login](./screenshots/welcome-to-wordpress.png)
![Grafana state 1](./screenshots/grafana-state-1.png)
![Grafana state 2](./screenshots/grafana-state-2.png)
![Grafana state 3](./screenshots/grafana-state-3.png)
![Grafana working](./screenshots/grafana-working1.png)
![Grafana working (alt)](./screenshots/grafana-working-2.png)
![WordPress HTML](./screenshots/html-wordpress.png)
![Account](./screenshots/account.png)
![Welcome account](./screenshots/welcome-account.png)
![Duvie WordPress](./screenshots/duvie-wordpress.png)
![All running](./screenshots/allrunning.png)

---
## Definition of Done
- Application is reachable and running
- Grafana panel exists for container uptime
- Repo contains all Kubernetes resources with Helm support

Created by Duvie, 2025 

