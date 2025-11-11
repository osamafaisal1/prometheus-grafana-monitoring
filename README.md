🧱 Project: Linux Server Monitoring using Prometheus & Grafana
📌 Objective

To monitor real-time system metrics like CPU, Memory, Disk, and Network usage using Prometheus and visualize them with Grafana dashboards.

🧩 Architecture Diagram
+-----------------+       Scrape Metrics        +---------------------+
|   Node Exporter | -------------------------> |     Prometheus       |
| (Ubuntu Server) |                           | (Data Collector)     |
+-----------------+                            +---------------------+
                                                    |
                                                    | Query Data (HTTP)
                                                    v
                                             +---------------------+
                                             |       Grafana       |
                                             | (Dashboard + Alerts)|
                                             +---------------------+

⚙️ Technologies Used

🐧 Ubuntu 24.04 LTS

📊 Prometheus (Monitoring)

🧠 Node Exporter (Metric Exporter)

📈 Grafana (Visualization)

🔗 Systemd Services

🧠 Step-by-Step Setup
🪜 1. Install Node Exporter

sudo useradd --no-create-home --shell /bin/false node_exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvf node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/

Create service file:
sudo nano /etc/systemd/system/node_exporter.service

Paste:
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target

Enable and start:

sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter

Check:
curl http://localhost:9100/metrics

🪜 2. Install Prometheus
sudo useradd --no-create-home --shell /bin/false prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.53.1/prometheus-2.53.1.linux-amd64.tar.gz
tar xvf prometheus-2.53.1.linux-amd64.tar.gz
sudo cp prometheus-2.53.1.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-2.53.1.linux-amd64/promtool /usr/local/bin/

Config file:
sudo mkdir /etc/prometheus
sudo nano /etc/prometheus/prometheus.yml

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']

3. Install Grafana
sudo apt install -y apt-transport-https software-properties-common wget
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt update
sudo apt install grafana -y
sudo systemctl enable grafana-server
sudo systemctl start grafana-server

Open:
http://localhost:3000

Login → admin / admin → add Prometheus datasource

🪜 4. Add Dashboard
Go to Create → Dashboard → Add new panel
Paste these queries:
CPU: 100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
Memory: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
Disk: (node_filesystem_size_bytes{mountpoint="/"} - node_filesystem_free_bytes{mountpoint="/"}) / node_filesystem_size_bytes{mountpoint="/"} * 100
Network: rate(node_network_receive_bytes_total[5m])
Save dashboard ✅

🚀 How It Works

1. Node Exporter → Collects system metrics

2. Prometheus → Scrapes metrics and stores time-series data

3. Grafana → Connects to Prometheus to visualize real-time performance

🎯 Outcome

You can now monitor:

-> CPU utilization (%)

-> Memory usage (%)

-> Disk usage (%)

-> Network traffic (bytes/sec)

💡 Future Scope

Add alerting rules in Prometheus (email/Slack alerts)

Integrate multiple server exporters (DB, app servers)

Host Grafana publicly via Nginx reverse proxy

🧑‍💻 Author

Osama Faisal
📍 Bangalore, India
📧 osamafaisal321@gmail.com
💼 LinkedIn | GitHub