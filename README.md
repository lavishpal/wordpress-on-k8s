# WordPress on Kubernetes 

This repo run WordPress, MySQL and Nginx on a local Kubernetes cluster (minikube) using Helm and custom Docker images.

This repository contains:

- `dockerfiles/` — Dockerfiles for `wordpress`, `nginx`, and `mysql` images used in the demo.
- `helm/` — a minimal Helm chart with templates for `mysql`, `wordpress`, `nginx`, PV/PVC, and namespace.


---

## Prerequisites

- minikube (>= v1.30)
- kubectl
- helm (v3)
- docker (or use minikube's built-in docker)

Confirm versions:

```bash
minikube version
kubectl version --client
helm version
docker --version
```

---

## Project layout

```
dockerfiles/
  Dockerfile.mysql
  Dockerfile.nginx
  Dockerfile.wordpress
helm/
  Chart.yaml
  values.yaml
  templates/
    my-sql.yaml
    namespace.yaml
    nginx.yaml
    pv-pvc.yaml
    wordpress.yaml
```

Key templates to review:
- `helm/templates/wordpress.yaml` — Deployment for WordPress. An `initContainer` (provided) populates `/var/www/html` on the PVC when it's empty.
- `helm/templates/nginx.yaml` — ConfigMap with an `nginx.conf` and nginx Deployment. Uses an upstream pointing at the `wordpress` service (PHP-FPM).

---

## Build and load images

Build/push images to a registry (Docker Hub / private registry)

```bash
# example tags; update to your Docker Hub / registry
docker build -f dockerfiles/Dockerfile.wordpress -t lavishpal/wordpress-custom:latest .
docker build -f dockerfiles/Dockerfile.nginx -t lavishpal/nginx-custom:latest .
docker build -f dockerfiles/Dockerfile.mysql -t lavishpal/mysql-custom:latest .

docker push lavishpal/wordpress-custom:latest
docker push lavishpal/nginx-custom:latest
docker push lavishpal/mysql-custom:latest
```
---

## Deploy with Helm

Deploy the chart (this will create the `wordpress` namespace if it does not exist):

```bash
helm upgrade --install my-release ./helm -n wordpress --create-namespace
```

Watch resources:

```bash
kubectl get pods -n wordpress -w
kubectl get pvc -n wordpress
```

Verify the release:

```bash
helm list -A
helm status my-release -n wordpress
```

---

## Accessing the site

Use `minikube service` to get a URL (may require the minikube terminal to be open when using the Docker driver):

```bash
minikube service nginx -n wordpress --url
```

Or you can use port-forwarding:

```bash
kubectl port-forward -n wordpress svc/nginx 8080:80
# open http://127.0.0.1:8080
```
---


## Monitoring (Prometheus + Grafana)

You can add cluster monitoring using the Prometheus community Helm chart `kube-prometheus-stack` (it includes Prometheus, Alertmanager and Grafana). 
Below are example commands to install the stack and access Grafana.

1) Add Helm repos and update:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

2) Install kube-prometheus-stack into the `monitoring` namespace:

```bash
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

Note: `kube-prometheus-stack` includes Grafana. If you prefer to install Grafana separately:

```bash
helm upgrade --install grafana grafana/grafana -n monitoring --create-namespace \
  --set adminUser=admin --set adminPassword="admin" --set service.type=NodePort
```

3) Verify the monitoring pods:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

4) Access Prometheus:
```bash
# Port forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090

# Access: http://localhost:9090
```
<img width="1464" height="774" alt="Screenshot 2025-10-27 at 2 06 47 AM" src="https://github.com/user-attachments/assets/62ba63ca-8225-4e3e-a4ef-a1e03774922f" />

   
4) Access Grafana:

```bash
# if Grafana is installed by kube-prometheus-stack, find the grafana service name first
kubectl get svc -n monitoring
# port-forward the grafana service 
kubectl port-forward -n monitoring svc/grafana 3000:80
# then open http://127.0.0.1:3000 in your browser
```

To get Grafana admin password (when installed by the chart), check the secret:

```bash
kubectl get secret -n monitoring
kubectl get secret -n monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```
<img width="1464" height="774" alt="Screenshot 2025-10-27 at 2 28 20 AM" src="https://github.com/user-attachments/assets/21606227-aee3-4541-b16b-6da1c06eb8dc" />


5) Import a dashboard:

- Open Grafana UI, Login as admin.
- Create/import dashboards. You can import community dashboards (search by name e.g., "NGINX" or "MySQL"), or add a JSON dashboard file.

Tip: The kube-prometheus-stack exposes many cluster metrics; you can use the built-in dashboards or author a dashboard that queries Prometheus for metrics scraped from your workloads.

---
