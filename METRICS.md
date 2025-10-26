# Required Metrics for WordPress, Apache and Nginx

This document lists the recommended metrics to collect for monitoring WordPress (PHP-FPM + MySQL), Apache (if used), and Nginx, plus Kubernetes and cluster-level metrics to visualize in Grafana via Prometheus.

The goal: actionable observability for availability, performance, capacity planning, and alerting.

## High-level categories

- Availability: HTTP 5xx/4xx rates, service up/down
- Performance: request latency, PHP-FPM execution time, MySQL query latency
- Capacity: CPU, memory, disk, filesystem usage, PVC consumption
- Reliability: error rates, slow queries, restarts
- Resource topology: per-pod/node breakdown, labels to identify environments

---

## WordPress (PHP + PHP-FPM)

Notes: WordPress itself does not export Prometheus metrics — use exporters or sidecars:
- php-fpm_exporter (exposes PHP-FPM metrics)
- php-fpm-status (fastcgi status) via exporter
- php application metrics: instrument with Prometheus client libraries or use middleware for request durations

Useful metrics:

- php_fpm_process_count (gauge) — number of php-fpm processes
- php_fpm_active_processes (gauge)
- php_fpm_failed_requests (counter)
- php_fpm_request_duration_seconds (histogram) — distribution of request handling time
- php_fpm_slow_requests_total (counter)
- php_memory_usage_bytes (gauge)
- php_process_cpu_seconds_total (counter)

WordPress-specific (collected by instrumented plugin or synthetic checks):
- wp_page_render_time_seconds (histogram)
- wp_requests_total (counter) — per-path or aggregated
- wp_logged_in_users (gauge)

Alerts (examples):
- High php_fpm_request_duration_seconds p95 > 1s for 5m
- php_fpm_failed_requests increase > threshold in 5m

---

## MySQL (required for WordPress)

Use `mysqld_exporter` (Prometheus exporter for MySQL)

Key metrics:
- mysql_global_status_threads_connected (gauge)
- mysql_global_status_threads_running (gauge)
- mysql_global_status_slow_queries (counter)
- mysql_global_status_questions (counter) — queries per second
- mysql_global_status_innodb_buffer_pool_bytes_data (gauge)
- mysql_global_status_innodb_buffer_pool_read_requests (counter)
- mysql_global_status_innodb_buffer_pool_reads (counter)
- mysql_up (probe)

Alerts:
- mysql_up == 0
- slow_queries rate spike
- low buffer pool hit ratio: 1 - (innodb_buffer_pool_reads / innodb_buffer_pool_read_requests) < 0.95

---

## Nginx

Use `nginx-prometheus-exporter` or `nginx-vts-exporter` or the official nginx stub_status with an exporter.

Key metrics:
- nginx_connections_active (gauge)
- nginx_connections_accepted_total (counter)
- nginx_connections_handled_total (counter)
- nginx_connections_reading (gauge)
- nginx_connections_writing (gauge)
- nginx_connections_waiting (gauge)
- nginx_http_requests_total (counter)
- nginx_http_request_duration_seconds (histogram)
- nginx_ingress_controller_requests (counter) — per-host/path status code breakdown
- nginx_upstream_response_time_seconds (histogram)
- nginx_upstream_status (counter) — upstream 5xx/4xx

Alerts:
- nginx_connections_active > threshold
- nginx_http_requests_total 5xx rate spike

---

## Apache (if used)

If your stack uses Apache instead of Nginx, use `apache_exporter` (mod_status) or the exporter provided by Prometheus community.

Key metrics:
- apache_scoreboard (gauge)
- apache_requests_total (counter)
- apache_bytes_sent_total (counter)
- apache_up (probe)
- apache_request_duration_seconds (histogram)

Alerts:
- apache_up == 0
- apache_requests_total 5xx rate spike

---

## Kubernetes & Cluster metrics (must-have)

- Node CPU usage: node_cpu_seconds_total (per mode)
- Node memory usage: node_memory_MemAvailable_bytes, node_memory_MemTotal_bytes
- Pod CPU / memory: container_cpu_usage_seconds_total (rate), container_memory_working_set_bytes
- kube_pod_container_status_restarts_total (counter)
- kube_pod_status_phase (gauge) — CrashLoop alerts
- kube_deployment_status_replicas_unavailable
- kube_persistentvolumeclaim_info & pvc capacity/usage (via kubelet or kubelet_volume_stats)
- kube_node_status_condition (Ready)
- kubelet_volume_stats_used_bytes / capacity
- network: container_network_receive_bytes_total / transmit

Alerts:
- node memory pressure or kube_node_status_condition Ready is false
- pod restart spike or OOMKilled events
- PVC near capacity (usage > 80%)

---

## Visualization / Dashboards

- Grafana dashboards to create/import:
  - Nginx overview: active connections, requests per second, upstream errors, response time histograms
  - PHP/PHP-FPM dashboard: active workers, request durations, slow requests, memory/CPU
  - MySQL overview: connections, QPS, slow queries, buffer pool usage
  - Kubernetes cluster: node CPU/memory, pod resource heatmap, PVC utilization

Use templating variables in Grafana for `namespace`, `pod`, `service` and `instance` to make dashboards reusable across environments.

---

## Exporters and where to run them

- mysql_exporter: run as sidecar or separate Deployment with a Service, annotated for Prometheus (ServiceMonitor)
- nginx_exporter: run as sidecar (same pod as nginx) or daemonset for node-level nginx (if running on host)
- php-fpm exporter: sidecar in wordpress pod or separate deployment targeting php-fpm port
- node-exporter: run as DaemonSet (already included in kube-prometheus-stack)
- kube-state-metrics: included in kube-prometheus-stack

ServiceMonitor resources are the recommended way to have `kube-prometheus-stack` discover and scrape these exporters.

---

## Best practices

- Use ServiceMonitors (CRD) instead of raw scrape_configs when running kube-prometheus-stack.
- Label and annotate workloads for scrape discovery (e.g., `prometheus.io/scrape: "true"`, `prometheus.io/port`).
- Use relabeling rules to drop high-cardinality labels.
- Keep dashboards parameterized (namespace/pod selectors).
- Alert on symptoms (error rates, latency), not only on numeric thresholds.
- Keep exporters up-to-date and run them with minimal privileges.

---

If you want, I can generate a set of `ServiceMonitor` manifests and example Grafana dashboard JSON files and commit them under `monitoring/` in this repo. These will be ready to deploy with `kube-prometheus-stack`.
