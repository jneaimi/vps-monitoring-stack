# Multi-Server Deployment Guide

Deploy monitoring across multiple servers with centralized Grafana.

## Architecture

```
┌─────────────────────────────────────┐
│  Server 1 (Main Monitoring Hub)     │
│  - Grafana ← Central Dashboard      │
│  - Prometheus                       │
│  - Loki                             │
│  - Node Exporter                    │
│  - cAdvisor                         │
└─────────────────────────────────────┘
           ↑ queries metrics from
    ┌──────┴────────┬────────────┐
    │               │            │
┌───┴────┐    ┌─────┴──┐   ┌────┴────┐
│Server 2│    │Server 3│   │Server N │
│- Prom  │    │- Prom  │   │- Prom   │
│- Loki  │    │- Loki  │   │- Loki   │
│- Node  │    │- Node  │   │- Node   │
│- cAdv  │    │- cAdv  │   │- cAdv   │
└────────┘    └────────┘   └─────────┘
```

## Files

- **`docker-compose.yml`** - Full stack with Grafana (for Server 1)
- **`docker-compose.agents.yml`** - Agents only, no Grafana (for Servers 2-N)

## Deployment Steps

### Server 1 (Main - with Grafana)

#### 1. Push to Git Repository
```bash
git init
git add .
git commit -m "Monitoring stack"
gh repo create monitoring-stack --private --push
```

#### 2. Deploy in Coolify
- **Resources** → **Docker Compose**
- **Repository:** Your monitoring-stack repo
- **Docker Compose File:** `docker-compose.yml` (default)
- **Environment Variables:**
  ```env
  PROMETHEUS_PORT=9090
  GRAFANA_PORT=3000
  LOKI_PORT=3100

  GRAFANA_ADMIN_USER=admin
  GRAFANA_ADMIN_PASSWORD=YourSecurePassword123!
  GRAFANA_ROOT_URL=https://grafana.yourdomain.com
  ```
- **Domains:**
  - Grafana: `grafana.yourdomain.com` (public)
  - Prometheus: `prometheus-server1.yourdomain.com` (expose for queries)
  - Loki: `loki-server1.yourdomain.com` (expose for queries)
- **Deploy**

### Servers 2-N (Agents Only)

#### In Coolify (for each additional server):

1. **Switch to Server 2** in Coolify dropdown
2. **Resources** → **Docker Compose**
3. **Same Repository:** Your monitoring-stack repo
4. **Docker Compose File:** `docker-compose.agents.yml` ← **Important!**
5. **Environment Variables:**
   ```env
   PROMETHEUS_PORT=9090
   LOKI_PORT=3100
   ```
6. **Domains:**
   - Prometheus: `prometheus-server2.yourdomain.com`
   - Loki: `loki-server2.yourdomain.com`
7. **Deploy**

Repeat for Server 3, 4, 5... N

## Configure Central Grafana

### Add Datasources for Each Server

1. **Login to Grafana** (Server 1): `https://grafana.yourdomain.com`

2. **Add Prometheus Datasources:**
   - Configuration → Data sources → Add data source → Prometheus
   - **Name:** `Prometheus-Server1`
   - **URL:** `http://prometheus:9090` (local)
   - Save & test

   - Add data source → Prometheus
   - **Name:** `Prometheus-Server2`
   - **URL:** `https://prometheus-server2.yourdomain.com`
   - Save & test

   - Repeat for each server...

3. **Add Loki Datasources:**
   - Add data source → Loki
   - **Name:** `Loki-Server1`
   - **URL:** `http://loki:3100` (local)
   - Save & test

   - Add data source → Loki
   - **Name:** `Loki-Server2`
   - **URL:** `https://loki-server2.yourdomain.com`
   - Save & test

   - Repeat for each server...

### Create Dashboards

**Option 1: Import Pre-built Dashboards (per server)**
- Dashboards → Import → Dashboard ID **1860** (Node Exporter)
- Select datasource: `Prometheus-Server1`
- Import
- Repeat for Server2, Server3...

**Option 2: Create Combined Dashboard**
- Create new dashboard
- Add panel with query:
  ```promql
  # CPU usage across all servers
  100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
- Select all Prometheus datasources
- Use `${datasource}` variable to switch between servers

## Security Notes

### Option A: Public with Authentication (Easier)
- Expose Prometheus/Loki publicly with subdomains
- ✅ Easy setup
- ❌ Publicly accessible endpoints (read-only, but still exposed)

### Option B: VPN/Private Network (More Secure)
- Use Tailscale/WireGuard to create private network
- Use internal IPs in Grafana datasources
- ✅ Not publicly accessible
- ❌ More complex setup

### Option C: Coolify Internal Network (Best if all in same Coolify)
- If all servers managed by same Coolify instance
- Use internal service names
- ✅ No public exposure
- ❌ Only works if centrally managed

## Quick Test

After deployment, verify each server:

```bash
# Server 1
curl https://prometheus-server1.yourdomain.com/api/v1/status/config
curl https://loki-server1.yourdomain.com/ready

# Server 2
curl https://prometheus-server2.yourdomain.com/api/v1/status/config
curl https://loki-server2.yourdomain.com/ready
```

In Grafana → Explore:
- Select `Prometheus-Server2` datasource
- Query: `up`
- Should show all targets from Server 2

## Updating Configuration

### Update App Targets (e.g., add new FastAPI service)

1. **Edit `prometheus/prometheus.yml`** in your repo
2. **Git commit and push**
3. **Coolify auto-deploys** (if enabled) or manually redeploy
4. Prometheus reloads config automatically

### Add New Server

1. Deploy `docker-compose.agents.yml` to new server via Coolify
2. In Grafana: Add 2 new datasources (Prometheus + Loki)
3. Done!

## Resource Requirements

**Per Server:**
- Minimum: 1GB RAM, 5GB disk (agents only)
- With Grafana (Server 1): 2GB RAM, 10GB disk

**For Many Servers:**
- Server 1 (Grafana): 4GB+ RAM (handles queries from all servers)
- Servers 2-N: 1-2GB RAM each

## Troubleshooting

### Grafana Can't Connect to Remote Prometheus

1. Check Prometheus is exposed: `curl https://prometheus-server2.yourdomain.com/api/v1/status/config`
2. Check SSL certificate is valid
3. Check firewall rules allow HTTPS
4. Test from Server 1: `docker exec grafana wget -O- https://prometheus-server2.yourdomain.com/-/ready`

### High Network Traffic

- Queries from Grafana to remote Prometheus can be bandwidth-intensive
- Consider longer scrape intervals for remote servers
- Use recording rules to pre-aggregate data

### Data Not Showing for Remote Server

1. Check datasource is "working" (green) in Grafana
2. Verify time range in dashboard
3. Check if metrics exist: Explore → `up{job="node-exporter"}`
4. Check Prometheus targets: `https://prometheus-serverX.yourdomain.com/targets`
