### Event Monitoring and Alerting with Prometheus - Study Notes

---

## 1. **Visualize Prometheus Metrics in Grafana**
Grafana is used to create dashboards to visualize Prometheus metrics.

### Steps to visualize Prometheus metrics in Grafana:
1. Install Grafana:
   ```bash
   sudo apt-get install -y grafana
   ```

2. Add Prometheus as a data source:
   - Go to **Configuration** > **Data Sources** > **Add Data Source**.
   - Select **Prometheus** and configure with Prometheus URL (e.g., `http://localhost:9090`).

3. Create a dashboard:
   - Go to **Create** > **Dashboard** > **Add Panel**.
   - Enter a PromQL query in the query editor, e.g.:
     ```promql
     node_cpu_seconds_total{mode="idle"}
     ```

4. Save the dashboard and monitor the metrics in real-time.

---

## 2. **Instrument Custom Applications for Prometheus Monitoring**
You can instrument custom applications using the Prometheus client libraries.

### Example in Python:
1. Install the Prometheus client library:
   ```bash
   pip install prometheus_client
   ```

2. Instrument your Python application:
   ```python
   from prometheus_client import start_http_server, Counter
   import time

   # Create a counter metric
   REQUEST_COUNT = Counter('app_requests_total', 'Total Requests')

   def process_request():
       REQUEST_COUNT.inc()
       time.sleep(2)  # Simulate request processing

   if __name__ == '__main__':
       start_http_server(8000)  # Expose metrics at localhost:8000/metrics
       while True:
           process_request()
   ```

3. Access the metrics:
   - Go to `http://localhost:8000/metrics`.

---

## 3. **Alert on Unhealthy Systems with Alertmanager**
Alertmanager handles alerts sent by Prometheus and forwards them via email, Slack, etc.

### Configuring Alertmanager:
1. **Configure Alertmanager in `prometheus.yml`:**
   ```yaml
   alerting:
     alertmanagers:
       - static_configs:
           - targets:
             - localhost:9093
   ```

2. **Create alert rules (`alert.rules`):**
   ```yaml
   groups:
   - name: instance_health
     rules:
     - alert: InstanceDown
       expr: up == 0
       for: 5m
       labels:
         severity: critical
       annotations:
         summary: "Instance {{ $labels.instance }} is down"
   ```

3. **Start Alertmanager:**
   ```bash
   ./alertmanager --config.file=alertmanager.yml
   ```

---

## 4. **Use Prometheus to Monitor System Health**
Prometheus can scrape metrics from different system components like CPU, memory, disk, etc.

### Example Prometheus configuration for node-exporter (system metrics):
```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```
- Use **node-exporter** to collect system metrics:
  ```bash
  ./node_exporter
  ```

### Common system health metrics:
- CPU: `node_cpu_seconds_total`
- Memory: `node_memory_MemAvailable_bytes`
- Disk: `node_filesystem_avail_bytes`

---

## 5. **Configure Prometheus**
Prometheus requires proper configuration to scrape and store metrics.

### Example Prometheus configuration (`prometheus.yml`):
```yaml
global:
  scrape_interval: 15s  # How often to scrape targets

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'my_app'
    static_configs:
      - targets: ['localhost:8000']  # Custom app metrics
```

- Use `promtool` to validate the configuration:
  ```bash
  promtool check config prometheus.yml
  ```

---

## 6. **Load Metrics for Common Systems into Prometheus**
Common exporters are used to gather metrics for various systems.

### Example exporters:
- **Node Exporter**: Monitors system metrics (CPU, memory, disk).
- **Blackbox Exporter**: Monitors external endpoints (HTTP, DNS, etc.).
- **MySQL Exporter**: Monitors MySQL databases.

### Node Exporter Example:
1. Download and run node exporter:
   ```bash
   wget https://github.com/prometheus/node_exporter/releases/download/v1.3.1/node_exporter-1.3.1.linux-amd64.tar.gz
   tar -xvf node_exporter-1.3.1.linux-amd64.tar.gz
   ./node_exporter
   ```

2. Add node exporter to `prometheus.yml`:
   ```yaml
   - job_name: 'node'
     static_configs:
       - targets: ['localhost:9100']
   ```

---

## 7. **Design Complex PromQL Queries**

PromQL is the query language used by Prometheus to extract and analyze metrics.

### Example PromQL Queries:
1. **Rate of CPU usage**:
   ```promql
   rate(node_cpu_seconds_total{mode="idle"}[5m])
   ```

2. **Memory usage across instances**:
   ```promql
   node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
   ```

3. **HTTP request error rate**:
   ```promql
   rate(http_requests_total{status="500"}[5m])
   ```

4. **Disk space usage**:
   ```promql
   node_filesystem_avail_bytes / node_filesystem_size_bytes * 100
   ```

---

## 8. **Run Prometheus in Production**

### Best practices for running Prometheus in production:
1. **Use external storage**: Prometheus stores data locally by default. Consider using remote storage (e.g., Thanos, Cortex) for scalability.
2. **High Availability (HA)**: Run multiple instances of Prometheus with load balancing.
3. **Service Discovery**: Use service discovery for dynamic targets (e.g., Consul, Kubernetes).
4. **Retention policies**: Manage disk space by configuring data retention:
   ```yaml
   storage.tsdb.retention.time: 15d
   ```

5. **Monitoring Prometheus**:
   - Use **Prometheus self-monitoring** (e.g., `prometheus_http_requests_total`) to monitor its performance.

---

**References:**
- [Prometheus Documentation](https://prometheus.io/docs)
- [Grafana Documentation](https://grafana.com/docs)

---

This concise overview should cover all the essential topics for your Prometheus skill assessment. Focus on understanding and practicing each concept, especially PromQL queries and configuring the Prometheus ecosystem.