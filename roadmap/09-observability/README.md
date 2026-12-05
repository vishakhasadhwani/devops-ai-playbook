# Lab 9: Observability

Previous: [Lab 8](../08-ai-inference/) · [Roadmap](../../README.md#layer-9-observability) · Next: [Progress checklist](../../PROGRESS.md)

**Goal.** Build a CPU and memory dashboard yourself, then learn what you'd watch on a GPU and on an inference server.

---

## Lab 9.1: Prometheus and Grafana with Docker Compose

Run this on a small cloud VM (or locally first):

```yaml
# docker-compose.yml
services:
  node-exporter:
    image: prom/node-exporter
    ports: ["9100:9100"]
  prometheus:
    image: prom/prometheus
    ports: ["9090:9090"]
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml"]
  grafana:
    image: grafana/grafana
    ports: ["3000:3000"]
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
```

```bash
docker compose up -d
curl -s localhost:9100/metrics | head -30     # raw metrics, exactly what Prometheus scrapes
```

Open Prometheus at `localhost:9090` and try:

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)          # CPU %
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100   # memory %
```

## Lab 9.2: Build the dashboard

In Grafana (`localhost:3000`, default login `admin` / `admin`): add Prometheus as a data source (`http://prometheus:9090`), then build two panels from the queries above. Generate load and watch the panels change:

```bash
docker run --rm -it alpine sh -c 'yes > /dev/null & yes > /dev/null & sleep 60'
```

## Lab 9.3: Metrics, logs, traces

For the uptime checker from Layer 2, write down:
- One **metric** you'd expose (e.g. `checks_failed_total`).
- One **log line** you'd want when it fails.
- What a **trace** would show if it called three services in a row.

## Lab 9.4: GPU metrics from the DCGM exporter

Read the [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) README and find the metric names for:
- GPU utilization
- GPU memory used
- GPU temperature
- Power draw

Which one would you alert on first, and at what value?

## Lab 9.5: Measure inference metrics

Using Ollama from Lab 8, measure TTFT yourself:

```bash
time curl -s -N http://localhost:11434/api/generate \
  -d '{"model":"llama3.2:1b","prompt":"Count to 50.","stream":true}' | head -1
```

`head -1` stops at the first streamed token, so the elapsed time is the time to first token. Run it twice. The first run also includes loading the model from disk (remember Lab 4.6), which is why cold starts matter in production. Now explain the difference between:
- Time to first token (TTFT)
- Time per output token (TPOT) / inter-token latency (ITL)
- Throughput (tokens per second)
- Requests per second

## Lab 9.6: Monitoring a real application

Run the monitoring stage of the [DevOps + AIOps project](../../devops-aiops-project/): Prometheus, a ServiceMonitor and a Grafana dashboard for real microservices on Kubernetes.

---

## Self-check

1. Metrics vs logs vs traces: what question does each one answer?
2. What does "Prometheus scrapes an exporter" mean?
3. Write a PromQL query for CPU usage.
4. What is DCGM?
5. Which GPU metric would you alert on first?
6. TTFT vs inter-token latency: which one does a chat user feel first?
7. Why can throughput go up while latency gets worse?

---

This is the last lab. Mark the remaining boxes in [PROGRESS.md](../../PROGRESS.md) and keep up the weekly review of the inference project you chose in Layer 8.
