---
title: "Monitoring Stack & Dashboard Build"
date: 2026-08-02
author: "Luis Munoz"
version: 0.0.1
tags:
  - Grafana
  - Prometheus
  - Node-Exporter
  - cAdvisor
  - How-To
---

## Prerequisites

Docker + Compose installed.

Guide for installing Docker & Compose on an Ubuntu host: [Docker Setup with Compose for Ubuntu](https://computingforgeeks.com/install-docker-compose-ubuntu-debian/)

## Summary

I've been running my home lab without monitoring for a while now, and since I've been working on more Data Analytics projects lately, I took full advantage of the momentum and did a quick detour into the world of metrics capturing and visual monitoring.

_For this project the goals are simple:_

1. Successfully deploy all needed services in Docker containers
2. Make sure Grafana & Prometheus are reachable via IP
3. Make sure all data sources are properly linked
4. Try not to overwhelm myself with all these graphs

As always, I like to get as close to enterprise level as I can, but of course at the best possible budget: FREE. For this I went with the following stack.

_Tech Stack:_

- Proxmox --> Hypervisor
- Docker --> Containerization platform
- cAdvisor --> Produces metrics (from the containers)
- Node-Exporter --> Produces metrics (from the host)
- Prometheus --> Collects and stores metrics in its own time-series database (TSDB), queried with PromQL
- Grafana --> Dashboards & graphs

The metrics pipeline consists of these four roles:

> [!NOTE]
> The _Tech Stack_ section explains where our containers sit given the pipeline model below.

> [!NOTE]
> Prometheus handles steps 2 and 3 from the list below.

1. Something produces metrics
2. Something collects those metrics
3. Something stores those metrics
4. Something visualizes those metrics

---

## Step-by-Step

1. Make the directory on your host. In my case this is the Linux VM where I run Docker from.

```bash
mkdir ~/monitoring && cd ~/monitoring
```

2. Create the compose file.

```bash
touch compose.yml
```

3. Configure your compose file.

The compose file boils down to these attributes and their options. Note that not all services (containers) are the same. Some use fewer attributes.

```
name:

services:
  - name of the service
  - container name
  - pid
  - restart policy
  - ports
  - volumes
  - command
  - devices
  - privileged

volumes:
  - any "named" volumes from the services being deployed
```

**Below is a compose file you can use:**

```yaml
name: monitoring_deployment
##############################
services: # List of services
  ################################ Services: Grafana ####################################

  grafana: # Service name
    image: grafana/grafana:latest # specifies the image to start the container from
    container_name: grafana # specifies a custom container name instead of a generated default
    restart: unless-stopped # policy the platform applies on container termination
    ports: # port attribute with the port number to open
      - "3000:3000" # open port 3000
    volumes: # named volume for persistent data storage
      - grafana_storage:/var/lib/grafana
  ############################# Services: Prometheus ##################################

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - prometheus_storage:/prometheus
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  ############################ Services: Node-Exporter ###############################

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    pid: host
    volumes:
      - /:/host:ro,rslave
    command:
      - "--path.rootfs=/host"
    ports:
      - "9100:9100"
    restart: unless-stopped
  ######################### Services: cAdvisor #################################

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"
    restart: unless-stopped
    privileged: true
    devices:
      - "/dev/kmsg:/dev/kmsg"

################################ Storage Volumes ############################
volumes:
  grafana_storage: {}
  prometheus_storage: {}
```

4. Create your Prometheus config file.

The gist of the Prometheus config file:

```
global:          <- defines global attributes (e.g. scrape_interval)
scrape_configs:  <- defines each scrape job (job name & targets)
```

**Below is a Prometheus config file you can use:**

```yaml
global:
  scrape_interval: 15s # polls every 15 seconds

scrape_configs:
  - job_name: "prometheus" # prometheus scraping itself
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]
```

5. Once both files are airtight, deploy the services.

```bash
docker compose up -d # deploys the services in the background and leaves your terminal accessible
docker ps            # brings up a list of the containers and their status
```

6. Verify Grafana and Prometheus are reachable.

Navigate to:

```
http://[host_device_IP]:[container_port]
```

**Example:**

```
http://10.10.1.11:9090  <- Prometheus
http://10.10.1.11:3000  <- Grafana
```

7. Log in to Grafana [admin/admin] and set a new password.
   1. Connections --> Data Sources --> Add Data Source --> Prometheus
   2. Dashboards --> New --> Import
      - 1860: for Node-Exporter
      - 14282: for cAdvisor

8. Done.

![Grafana cAdvisor Dashboard](assets/grafana_cadvisor_dashboard.png)

![Grafana Node-Exporter Dashboard](assets/grafana_node-exporter_dashboard.png)

![Portainer Dashboard](assets/portainer_dashboard.png)
