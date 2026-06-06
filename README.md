# 🚀 Complete Observability Stack for Ubuntu Servers

> A production-ready monitoring stack using Grafana, Prometheus, Node Exporter, Process Exporter, Loki, and Tempo for monitoring Frappe, ERPNext, MariaDB, Redis, and general Linux servers.

---

# 📖 Overview

This repository provides a complete observability stack for Ubuntu/Debian servers.

The stack includes:

| Component               | Purpose                          |
| ----------------------- | -------------------------------- |
| Grafana                 | Visualization & Dashboards       |
| Prometheus              | Metrics Storage & Query Engine   |
| Node Exporter           | Hardware & OS Metrics            |
| Process Exporter        | Process-Level CPU/RAM Monitoring |
| Loki                    | Centralized Log Aggregation      |
| Tempo                   | Distributed Tracing              |
| Alertmanager (Optional) | Alert Routing & Notifications    |

---

# 🎯 Objectives

Monitor:

* CPU Usage
* Memory Usage
* Disk Usage
* Disk I/O
* Network Traffic
* MariaDB Performance
* Redis Performance
* Frappe / ERPNext Workers
* Background Jobs
* Application Logs
* Request Traces

Answer questions such as:

* Why is the server slow?
* Is MariaDB causing the bottleneck?
* Are Frappe workers overloaded?
* Is Redis saturated?
* What happened before a crash?

---

# 🏗️ Architecture

```text
                       ┌──────────────┐
                       │   Grafana    │
                       │   :3000      │
                       └──────┬───────┘
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
      Prometheus          Loki             Tempo
        :9090            :3100             :3200
            │
            │ Scrapes
            ▼
 ┌──────────────────────────────┐
 │        Exporters             │
 ├──────────────────────────────┤
 │ Node Exporter      :9100     │
 │ Process Exporter   :9256     │
 │ MySQL Exporter     :9104     │
 │ Redis Exporter     :9121     │
 └──────────────────────────────┘
```

---

# Phase 1: Preparation & Security

## Create Prometheus User

```bash
sudo adduser --no-create-home --shell /bin/false prometheus
```

### Why?

Prometheus should never run as root.

The account:

* Cannot login
* Has no home directory
* Is dedicated to monitoring services

---

## Create Required Directories

```bash
sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus

sudo chown -R prometheus:prometheus \
    /etc/prometheus \
    /var/lib/prometheus
```

### Purpose

| Directory           | Usage            |
| ------------------- | ---------------- |
| /etc/prometheus     | Configurations   |
| /var/lib/prometheus | Metrics Database |

---

# Phase 2: Exporters

Exporters collect metrics and expose them via HTTP.

Prometheus scrapes them periodically.

---

## Node Exporter

### Purpose

Collect:

* CPU
* RAM
* Disk
* Filesystem
* Network
* Load Average

### Install

Download latest release:

https://github.com/prometheus/node_exporter/releases

Move binary:

```bash
sudo mv node_exporter /usr/local/bin/
```

---

### Service File

`/etc/systemd/system/node_exporter.service`

```ini
[Unit]
Description=Node Exporter

[Service]
User=prometheus
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

---

### Enable

```bash
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

---

### Verify

```text
http://SERVER_IP:9100/metrics
```

---

## Process Exporter

### Purpose

Track resource usage per process.

Examples:

* Frappe workers
* Redis
* MariaDB

---

### Install

Download latest release:

https://github.com/ncabatoff/process-exporter/releases

Move binary:

```bash
sudo mv process-exporter /usr/local/bin/
```

---

### Create Config

`/etc/process-exporter/config.yml`

Example for a Frappe stack:

```yaml
process_names:
  - name: "redis_cache"
    cmdline:
      - "redis_cache.conf"

  - name: "redis_queue"
    cmdline:
      - "redis_queue.conf"

  - name: "frappe_web"
    cmdline:
      - "bench serve"

  - name: "frappe_socketio"
    cmdline:
      - "socketio.js"

  - name: "frappe_watch"
    cmdline:
      - "bench watch"

  - name: "frappe_scheduler"
    cmdline:
      - "bench schedule"

  - name: "frappe_worker"
    cmdline:
      - "bench worker"

  - name: "mariadb"
    cmdline:
      - "mariadbd"
```

---

### Service File

```ini
[Unit]
Description=Process Exporter

[Service]
User=prometheus
ExecStart=/usr/local/bin/process-exporter \
  --config.path=/etc/process-exporter/config.yml

[Install]
WantedBy=multi-user.target
```

---

### Verify

```text
http://SERVER_IP:9256/metrics
```

---

# Optional Exporters

---

## MySQL Exporter

Useful for:

* Query rates
* Slow queries
* Connections
* Buffer pool usage

Port:

```text
9104
```

---

## Redis Exporter

Useful for:

* Memory usage
* Evictions
* Cache hit rate
* Commands/sec

Port:

```text
9121
```

---

# Phase 3: Prometheus

Prometheus stores all collected metrics.

---

## Install

Download latest release:

https://github.com/prometheus/prometheus/releases

Move binaries:

```bash
sudo mv prometheus /usr/local/bin/
sudo mv promtool /usr/local/bin/
```

Move directories:

```bash
sudo mv consoles /etc/prometheus/
sudo mv console_libraries /etc/prometheus/
```

---

## Configuration

`/etc/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: "prometheus"
    static_configs:
      - targets:
          - localhost:9090

  - job_name: "node_exporter"
    static_configs:
      - targets:
          - localhost:9100

  - job_name: "process_exporter"
    static_configs:
      - targets:
          - localhost:9256

  - job_name: "mysql_exporter"
    static_configs:
      - targets:
          - localhost:9104

  - job_name: "redis_exporter"
    static_configs:
      - targets:
          - localhost:9121
```

---

## Service File

```ini
[Unit]
Description=Prometheus

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus

[Install]
WantedBy=multi-user.target
```

---

## Verify

```text
http://SERVER_IP:9090/targets
```

All targets should be:

```text
UP
```

---

# Phase 4: Grafana

Grafana provides the visualization layer for the observability stack.

Rather than documenting installation steps that may change over time, it is recommended to follow the official Grafana installation documentation for your operating system and deployment method.

## Installation

Follow the official Grafana installation guide:

https://grafana.com/grafana/download

For Ubuntu/Debian servers, Grafana provides an official APT repository and installation instructions that are kept up to date by the Grafana team.

## Verify Installation

Once Grafana is installed and running, access:

```text
http://SERVER_IP:3000
```

Default credentials:

```text
Username: admin
Password: admin
```

Grafana will prompt you to change the password during the first login.

---

## Add Prometheus as a Data Source

After logging in:

1. Navigate to **Connections → Data Sources**
2. Click **Add data source**
3. Select **Prometheus**
4. Configure the URL:

```text
http://localhost:9090
```

5. Click **Save & Test**

If successful, Grafana should display:

```text
Data source is working
```

---

# Phase 5: Loki (Logs)

Loki stores logs efficiently.

---

## Benefits

Collect logs from:

* Frappe
* ERPNext
* Nginx
* MariaDB
* Redis
* Systemd

Search directly in Grafana.

---

## Install Promtail

Promtail ships logs to Loki.

Example targets:

```text
/var/log/syslog
/home/frappe/frappe-bench/logs/*.log
/var/log/nginx/*.log
```

---

# Phase 6: Tempo (Tracing)

Tempo stores distributed traces.

Useful for:

* Slow requests
* API latency
* Performance bottlenecks

Common integrations:

* OpenTelemetry
* Jaeger
* Zipkin

---

# Phase 7: Dashboard Setup

## Add Prometheus Data Source

Grafana → Connections → Data Sources

URL:

```text
http://localhost:9090
```

---

## Recommended Dashboards

### Node Exporter Full

Dashboard ID:

```text
1860
```

---

### Named Processes

Dashboard ID:

```text
249
```

---

### MySQL Dashboard

Import a community MySQL dashboard.

---

### Redis Dashboard

Import a community Redis dashboard.

---

# Phase 8: Catching the Culprit

During a slowdown:

1. Check Node Exporter Dashboard
2. Confirm CPU spike
3. Open Process Exporter Dashboard
4. Identify top CPU consumer
5. Correlate with logs in Loki
6. Trace requests using Tempo

Result:

You can determine whether the bottleneck is:

* Frappe
* MariaDB
* Redis
* Disk I/O
* Network
* Application Code

---

# Useful Ports

| Service          | Port |
| ---------------- | ---- |
| Grafana          | 3000 |
| Prometheus       | 9090 |
| Node Exporter    | 9100 |
| Process Exporter | 9256 |
| MySQL Exporter   | 9104 |
| Redis Exporter   | 9121 |
| Loki             | 3100 |
| Tempo            | 3200 |

---

# Future Enhancements

* Alertmanager
* Slack Alerts
* Telegram Alerts
* Discord Alerts
* Blackbox Exporter
* Uptime Monitoring
* OpenTelemetry Instrumentation
* Kubernetes Support

---

# License

MIT
