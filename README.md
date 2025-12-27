# Hands-on Monitoring Project: Prometheus & Grafana on Kubernetes using Helm

This project demonstrates how to set up a full monitoring stack using **Prometheus** and **Grafana** on a Kubernetes cluster created with **Kind**.
We first explore **default Kubernetes metrics**, and then deploy a **Voting App** to observe real-time application performance metrics inside Grafana.

This guide is written so that a newcomer can follow the steps and successfully implement the setup end-to-end.

---

## Project Flow

1. Create an EC2 instance (monitoring workstation)
2. Install Docker, Kind, kubectl, Helm
3. Create a 3-node Kind cluster
4. Install Prometheus & Grafana via Helm
5. Access dashboards & import metrics view
6. Deploy Voting Application on Kubernetes
7. Monitor real-time workload performance in Grafana

---

## Step-1: Create EC2 Instance

Instance details:

* Name — `monitoring-project`
* OS — Ubuntu
* Type — `m7i-flex-large`
* Select Key Pair
* Security Group:

  * SSH
  * HTTP
  * HTTPS
* Storage — 25 GB
* Launch Instance

<img width="984" height="1070" alt="image" src="https://github.com/user-attachments/assets/b266d4ee-14f4-472c-b80a-3f8ce8b8d928" />

---

## Step-2: Connect to Instance & Install Tools

```bash
sudo su
sudo apt update
```

Clone this project repo:

```bash
git clone https://github.com/arnab-logs/monitoring-project-prometheus-grafana-helm.git
cd monitoring-project-prometheus-grafana-helm
```

### Run installation script (Docker + Kind + Kubectl)

```bash
chmod +x install.sh
./install.sh
```

The script installs:

* Docker
* Kind (detects architecture)
* kubectl

---

## Step-3: Create Kind Cluster

Create a cluster config file:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    image: kindest/node:v1.33.1
  - role: worker
    image: kindest/node:v1.33.1
  - role: worker
    image: kindest/node:v1.33.1
  - role: worker
    image: kindest/node:v1.33.1
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
```

Purpose:

* Creates **3 worker nodes**
* Forwards **ports 80 & 443** to host machine

Create cluster:

```bash
kind create cluster --name monitorcluster --config kind-config.yml
```

<img width="2018" height="382" alt="image" src="https://github.com/user-attachments/assets/cdd022e9-a9e0-4ec9-9ca7-5d5dbe2a11bb" />

---

## Step-4: Install Helm

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

---

## Step-5: Install Prometheus & Grafana using Helm

Create monitoring namespace:

```bash
kubectl create namespace monitor
```

Add repo:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Install kube-prometheus-stack:

```bash
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitor \
  --set prometheus.service.nodePort=30000 \
  --set grafana.service.nodePort=31000 \
  --set grafana.service.type=NodePort \
  --set prometheus.service.type=NodePort
```

Check pods:

```bash
kubectl get po -o wide -n monitor
```

<img width="2938" height="438" alt="image" src="https://github.com/user-attachments/assets/a8025818-9fd5-4e57-a122-878f335549d0" />

---

## Step-6: Expose Prometheus & Grafana

Port-forward services:

```bash
kubectl port-forward svc/prometheus-stack-kube-prom-prometheus 9090:9090 -n monitor --address=0.0.0.0 &
kubectl port-forward svc/prometheus-stack-grafana 3000:80 -n monitor --address=0.0.0.0 &
```

Update EC2 inbound rules:

* Allow **9090** → Prometheus
* Allow **3000** → Grafana

<img width="2938" height="1244" alt="image" src="https://github.com/user-attachments/assets/aa416a0a-5d62-481c-ba22-e0dd7a2b0435" />

Open:

```
http://<ec2-ip>:9090
```
<img width="2938" height="1244" alt="image" src="https://github.com/user-attachments/assets/7ad71126-d825-4d30-b6cd-c96426c5d4bb" />

```
http://<ec2-ip>:3000
```
<img width="2938" height="1244" alt="image" src="https://github.com/user-attachments/assets/8ade517e-ec66-4b08-b27f-ecca703bc744" />

Note: In production, authentication must be enabled.

Retrieve Grafana password:

```bash
kubectl --namespace monitor get secrets prometheus-stack-grafana \
-o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

<img width="2938" height="1244" alt="image" src="https://github.com/user-attachments/assets/06ef3641-ac6a-4499-b5b3-138664f6036a" />

---

## Step-7: Import Kubernetes Dashboard in Grafana

Grafana → Dashboards → Import

Enter Dashboard ID:

```
15661
```

Select datasource: **Prometheus**

<img width="2938" height="1244" alt="image" src="https://github.com/user-attachments/assets/0aaf6469-56ce-426d-ba83-21d06a1aa860" />

---

## Step-8: Deploy Voting Application

Move to folder:

```bash
cd k8s-specifications
```

This contains:

```
db-deployment.yaml
redis-deployment.yaml
result-deployment.yaml
vote-deployment.yaml
worker-deployment.yaml
db-service.yaml
redis-service.yaml
result-service.yaml
vote-service.yaml
```

Deploy app:

```bash
kubectl apply -f .
```

<img width="2128" height="344" alt="image" src="https://github.com/user-attachments/assets/2e10b34d-f92e-4c26-a41e-9b0629aac340" />

Check pods:

```bash
kubectl get po
```
<img width="2128" height="242" alt="image" src="https://github.com/user-attachments/assets/b9f59cf3-911d-4993-94ff-a48e873b34d5" />

---

## Step-9: Expose Voting App

Port-forward services:

```bash
kubectl port-forward svc/vote 5000:5000 -n default --address=0.0.0.0 &
kubectl port-forward svc/result 5001:5001 -n default --address=0.0.0.0 &
```

Add EC2 inbound rules:

* 5000 — Vote App
* 5001 — Result App

<img width="2914" height="596" alt="image" src="https://github.com/user-attachments/assets/966dfa29-60af-4c45-9ed2-155d99030d04" />

Open in browser:

```
http://<ip>:5000  (Voting UI)
```
<img width="2914" height="966" alt="image" src="https://github.com/user-attachments/assets/e39328bd-f4ab-43c9-9c8b-d806c7b2cee0" />

```
http://<ip>:5001  (Results UI)
```
<img width="2914" height="1394" alt="image" src="https://github.com/user-attachments/assets/5a7e6cc4-2506-4e4f-9bf4-ae4695944a50" />

Cast a vote 🐶🐱

---

## Step-10: Monitor Application Metrics in Grafana

Go to:

Grafana → Dashboard → Kubernetes / Networking Pods

Select namespace:

```
default
```

Check pod placement:

```bash
kubectl get po -n default -o wide
```

Observe:

* Traffic spike on worker node
* Live network & resource metrics
* Real-time workload behavior

<img width="2914" height="1758" alt="image" src="https://github.com/user-attachments/assets/493f75e8-cce7-4bf8-9209-9b5b0504a1cd" />

<img width="2914" height="1758" alt="image" src="https://github.com/user-attachments/assets/63172b4a-bd14-4ad6-becf-4a48a4339715" />

---

Key Learning Outcomes

* Understand Kubernetes monitoring workflow
* Install Prometheus & Grafana using Helm
* Access & explore default cluster metrics
* Deploy real application workload
* Visualize real-time performance data
* Observe pod-level network traffic

This mirrors how organizations monitor workloads in production using Prometheus & Grafana.
