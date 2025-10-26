# Monitoring (Prometheus + Grafana) — monitoring/

This folder contains helper manifests and values to integrate this demo with `kube-prometheus-stack` and Grafana.

Files:
- `values-kube-prometheus.yaml` — opinionated Helm values for `kube-prometheus-stack` to enable Grafana provisioning and sidecar dashboards.
- `service-monitors.yaml` — example `ServiceMonitor` resources for `nginx`, `wordpress` (php-fpm exporter), and `mysql`.
- `grafana-dashboard-wordpress.json` — a small example Grafana dashboard focused on WordPress/nginx metrics (starter template).

Usage

1) Install kube-prometheus-stack with the provided values (from repo root):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f monitoring/values-kube-prometheus.yaml
```

2) Deploy example ServiceMonitors (these assume exporters are reachable via the services named `nginx`, `wordpress`, `mysql` — adapt as needed):

```bash
kubectl apply -f monitoring/service-monitors.yaml -n wordpress
```

3) Import dashboards or use Grafana sidecar (if enabled in values):

- If the Grafana sidecar for dashboards is enabled in `values-kube-prometheus.yaml`, put dashboards in `monitoring/dashboards/` and the sidecar will pick them up.
- Alternatively, import `monitoring/grafana-dashboard-wordpress.json` through Grafana UI.


