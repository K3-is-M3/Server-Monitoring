<h1>Monitoring Linux Servers using Prometheus, Node Exporter, and Grafana</h1>

<h2>Description</h2>
This project provides a comprehensive monitoring solution for Linux servers using Prometheus for metrics collection, Node Exporter for system-level statistics, and Grafana for interactive dashboards and visualization. It allows real-time monitoring of CPU, memory, disk, and network usage with alerting capabilities for infrastructure management.
<br />

<h2>Technologies Used</h2>

- <b>Grafana</b>
- <b>Prometheus</b>
- <b>Node Exporter</b>

<h2>Environments Used</h2>

- <b>Ubuntu Linux</b> 

---

<h2>Installation & Setup Walk-through:</h2>

- <b>For this setup you will need two Ubuntu Linux hosts/VMs(based on your preference or your machine setup), one will be the 'Monitoring Server' while the other one will be the 'CLient server'

### 1. Install Prometheus (Monitoring Server)
```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.49.0/prometheus-2.49.0.linux-amd64.tar.gz
tar xvfz prometheus-2.49.0.linux-amd64.tar.gz
sudo mv prometheus-2.49.0.linux-amd64 /usr/local/prometheus
```
Create a Prometheus config file at /usr/local/prometheus/prometheus.yml:
```

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

### 2. Install Grafana (Monitoring Server)
```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/enterprise/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install grafana-enterprise
sudo systemctl enable --now grafana-server
```
Access Grafana on http://<server-ip>:3000 (default login: admin / admin).

### 3. Install Node Exporter (on each Linux CLient/slave server that you intend to monitor)

Go to your browser and look up the Prometheus webpage, <a href="https://prometheus.io/download">here</a>. </br>
Scroll down til' you find the node_exporter section. You will see various listed exporters for different operating systems. Make sure you get the one matching your OS (Linux, darwin etc.) </br>
Right click on the exporter link and 'Copy link address'(on Chrome) or 'Copy link'(on Firefox).</br>
Go back to your terminal, use wget to download the node-exporter, decompress downloaded archive using tar as follows</br>

```
wget <paste your node-exporter link address here>
tar xvfz node_exporter-*.*.*.linux-amd64.tar.gz
sudo mv node_exporter-*.*.*.linux-amd64 /usr/local/node_exporter
```
The asterix (*) used in the commands are placeholders for the version of node_exporter, as they are many. Replace them with the version number of the node-exporter you downloaded! </br>

<h2>Systemd Service Files</h2>
- <b>CHange the content of the following files on the Monitoring and Client servers respectfully, to match what I have given you below</b>

Prometheus service (/etc/systemd/system/prometheus.service)
- ON MONITORING SERVER
```
[Unit]
Description=Monitoring system and time series database
Documentation=https://prometheus.io/docs/introduction/overview/ man:prometheus(1)
After=time-sync.target

[Service]
Restart=on-failure
User=prometheus
EnvironmentFile=/etc/default/prometheus
ExecStart=/usr/bin/prometheus $ARGS
ExecReload=/bin/kill -HUP $MAINPID
TimeoutStopSec=20s
SendSIGKILL=no

# systemd hardening-options  (optional but recommended)
AmbientCapabilities=
CapabilityBoundingSet=
DeviceAllow=/dev/null rw
DevicePolicy=strict
LimitMEMLOCK=0
LimitNOFILE=8192
LockPersonality=true
MemoryDenyWriteExecute=true
NoNewPrivileges=true
PrivateDevices=true
PrivateTmp=true
PrivateUsers=true
ProtectControlGroups=true
ProtectHome=true
ProtectKernelModules=true
ProtectKernelTunables=true
ProtectSystem=full
RemoveIPC=true
RestrictNamespaces=true
RestrictRealtime=true
SystemCallArchitectures=native

[Install]
WantedBy=multi-user.target

```
Node Exporter service (/etc/systemd/system/node_exporter.service)
- ON CLIENT SERVER
```
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=nobody
ExecStart=/usr/local/node_exporter/node_exporter
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

###Enable and start services
- Once set up, start the services
```
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus && sudo systemctl start prometheus
```
NOTE: Ensure firewall allows required ports (9090, 3000, 9100)
- On client server
```
sudo systemctl enable --now node_exporter && sudo systemctl start node_exporter
```

<h2>Multi-Node Prometheus Configuration Example</h2>
- <b>To monitor multiple servers, update /usr/local/prometheus/prometheus.yml (or /etc/prometheus/prometheus.yml depending on your configuration)</b>

```
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
# scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9100"]

  - job_name: 'Client_Server_1'
    static_configs:
      - targets: ['<IP>:9100']

  - job_name: 'Client_Server_2'
    static_configs:
      - targets: ['x.x.x.x:9100']
```
You can add your clients to that file, once done restart prometheus service
```
sudo systemctl restart prometheus
```

<h2>Connecting Prometheus and Grafana</h2>
In Grafana, go to Configuration → Data Sources → Add Data Source.

Choose Prometheus and set URL to:

```
http://localhost:9090
```
Save & Test. If successful you should see the following message 'Successfully queried the Prometheus API.'

Import the Node Exporter Full dashboard from Grafana’s dashboard library for detailed server metrics.

<h2>Key Features</h2>

- Collects real-time server metrics (CPU, RAM, Disk, Network). 

- Easy visualization with Grafana dashboards. 

- Scales to multiple nodes with Prometheus scrape configs. 

- Supports alerting for critical events (via Alertmanager or Grafana).

<h2>Next Steps</h2>

- Secure Grafana with authentication and TLS.

- Configure Prometheus Alertmanager for notifications.

- Add more exporters (e.g., MySQL, Nginx, Docker).
