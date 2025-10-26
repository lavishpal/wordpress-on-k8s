# WordPress on Kubernetes 

A small demo to run WordPress, MySQL and Nginx on a local Kubernetes cluster (minikube) using Helm and custom Docker images.

This repository contains:

- `dockerfiles/` — Dockerfiles for `wordpress`, `nginx`, and `mysql` images used in the demo.
- `helm/` — a minimal Helm chart with templates for `mysql`, `wordpress`, `nginx`, PV/PVC, and namespace.

This README shows how to build the images (locally or push to a registry), deploy the Helm chart, verify the site, and troubleshoot common issues (notably 403/404 caused by an empty PVC hiding image files).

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

You can either build/push images to a registry (Docker Hub / private registry) or use the local minikube Docker daemon.

Option A — build & push (recommended if using a remote cluster):

```bash
# example tags; update to your Docker Hub / registry
docker build -f dockerfiles/Dockerfile.wordpress -t <youruser>/wordpress-custom:latest .
docker build -f dockerfiles/Dockerfile.nginx -t <youruser>/nginx-custom:latest .
docker build -f dockerfiles/Dockerfile.mysql -t <youruser>/mysql-custom:latest .

docker push <youruser>/wordpress-custom:latest
docker push <youruser>/nginx-custom:latest
docker push <youruser>/mysql-custom:latest
```

Option B — use minikube's Docker daemon (fast local workflow):

```bash
# configure shell to use minikube's docker daemon (zsh)
# run this in the same terminal where you later run `helm install` if using `--set image.pullPolicy=IfNotPresent`.
eval "$(minikube -p minikube docker-env)"

docker build -f dockerfiles/Dockerfile.wordpress -t lavishpal/wordpress-custom:latest .
docker build -f dockerfiles/Dockerfile.nginx -t lavishpal/nginx-custom:latest .
docker build -f dockerfiles/Dockerfile.mysql -t lavishpal/mysql-custom:latest .
```

If you used option A (pushing to a registry) make sure your images in the Helm `values.yaml` reference those tags.

If using Docker driver and you built images locally but want minikube to use them, either use `minikube image load` or the `eval "$(minikube docker-env)"` approach above.

---

## Deploy with Helm

Deploy the chart (this will create the `wordpress` namespace if it does not exist):

```bash
# from repo root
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

If that is inconvenient, use port-forwarding:

```bash
kubectl port-forward -n wordpress svc/nginx 8080:80
# open http://127.0.0.1:8080
```

When reachable you should see WordPress redirecting to the installer (HTTP 302 to `/wp-admin/setup-config.php`) unless `wp-config.php` already exists.

---

## Troubleshooting — 403 / 404 / nginx errors

Common cause (and the fix applied in this chart): mounting a PVC on `/var/www/html` hides any files baked into the image. If the PVC is empty, the container will not see the built-in files and requests return 403/404.

- nginx logs: `directory index of ... is forbidden` or php-fpm logs `404` for index.php.
- container logs show an attempted `cp /usr/src/wordpress/* ...` failing with `No such file or directory`.

Fixes implemented in this repo:
- `initContainer` in `helm/templates/wordpress.yaml` will populate `/var/www/html` from the official WordPress tarball when the PVC is empty and then chown files to UID 82 (www-data). This avoids rebuilds and ensures the webroot is populated.
How to debug manually:

kubectl get pods -n wordpress
# check logs
kubectl logs -n wordpress <nginx-pod>
kubectl logs -n wordpress <wordpress-pod>
# inspect files and ownership inside wordpress pod
kubectl exec -n wordpress -it <wordpress-pod> -- ls -la /var/www/html
kubectl exec -n wordpress -it <wordpress-pod> -- id
# inspect nginx config mounted from ConfigMap
kubectl exec -n wordpress -it <nginx-pod> -- cat /opt/openresty/nginx/conf/nginx.conf
```

If nginx shows `upstream "wordpress" may not have port 9000`, ensure the upstream block is defined and `fastcgi_pass` points to the upstream (example `fastcgi_pass wordpress-upstream;`) or directly to `wordpress:9000`.

---


---

## Monitoring (Prometheus + Grafana)

You can add cluster monitoring using the Prometheus community Helm chart `kube-prometheus-stack` (it includes Prometheus, Alertmanager and Grafana). Below are example commands to install the stack and access Grafana.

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

4) Access Grafana (port-forward example):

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
# Example (adjust secret name):
kubectl get secret -n monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

5) Import a dashboard:

- Open Grafana UI, Login as admin.
- Create/import dashboards. You can import community dashboards (search by name e.g., "NGINX" or "MySQL"), or add a JSON dashboard file.

Tip: The kube-prometheus-stack exposes many cluster metrics; you can use the built-in dashboards or author a dashboard that queries Prometheus for metrics scraped from your workloads.

---


- Update this README to include your Docker Hub/registry username and the exact image tags you want to use.
- Add a simple script to build & push all images, or a Makefile target for the common workflows.

Happy to refine this README with any additional project-specific info you want included.