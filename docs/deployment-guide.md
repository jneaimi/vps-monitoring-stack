# Monitoring Stack Deployment Guide

Complete guide for deploying the monitoring stack to a Coolify-managed VPS.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Local Testing](#local-testing)
3. [Coolify Deployment](#coolify-deployment)
4. [Instrumenting FastAPI Services](#instrumenting-fastapi-services)
5. [Grafana Configuration](#grafana-configuration)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required
- ✅ VPS with Docker installed (managed by Coolify)
- ✅ Coolify Cloud account with project access
- ✅ Git repository for the monitoring project
- ✅ Basic understanding of Docker and Docker Compose

### Recommended
- 📊 At least 2GB RAM on VPS (4GB+ recommended)
- 💾 10GB+ free disk space
- 🌐 Domain name for Grafana access (optional but recommended)

---

## Local Testing

Before deploying to production, test the stack locally.

### Step 1: Clone and Configure

```bash
# Navigate to the monitoring project
cd /path/to/monitoring

# Create environment file
cp .env.example .env

# Edit .env with your preferences
nano .env
```

### Step 2: Start the Stack

```bash
# Start all services
docker compose up -d

# Check service status
docker compose ps

# View logs
docker compose logs -f
```

### Step 3: Verify Services

Open your browser and verify:
- **Grafana:** http://localhost:3000 (admin/admin)
- **Prometheus:** http://localhost:9090
- **Prometheus Targets:** http://localhost:9090/targets (all should be "UP")
- **Loki:** http://localhost:3100/ready (should return "ready")
- **Node Exporter:** http://localhost:9100/metrics
- **cAdvisor:** http://localhost:8080

### Step 4: Configure Grafana

1. Login to Grafana (http://localhost:3000)
2. Change default password when prompted
3. Verify datasources:
   - Go to **Configuration → Data Sources**
   - You should see Prometheus and Loki (auto-provisioned)
   - Click "Test" on each to verify connection

4. Import pre-built dashboards:
   - Go to **Dashboards → Import**
   - Use these dashboard IDs:
     - **Node Exporter Full:** 1860
     - **Docker Container & Host Metrics:** 179
     - **Loki Logs:** 13639
     - **FastAPI Observability:** 16110 (after instrumenting your service)

### Step 5: Stop Services (after testing)

```bash
docker compose down
# Keep volumes: docker compose down
# Remove volumes: docker compose down -v
```

---

## Coolify Deployment

### Method 1: Docker Compose Deployment (Recommended)

This method deploys the entire stack as a single Docker Compose service in Coolify.

#### Step 1: Create Git Repository

```bash
# Initialize git (if not already done)
cd /path/to/monitoring
git init
git add .
git commit -m "Initial commit: Monitoring stack"

# Create GitHub repository and push
gh repo create monitoring --private --source=. --remote=origin --push
```

#### Step 2: Deploy to Coolify

1. **Login to Coolify Dashboard**
2. **Create New Project** (or use existing)
3. **Add New Resource → Docker Compose**
4. **Configure:**
   - **Repository:** Select your monitoring repository
   - **Branch:** main/master
   - **Docker Compose File:** `docker-compose.yml`
   - **Environment Variables:** Add from `.env.example`

5. **Environment Variables to Set:**
   ```env
   # Ports (adjust if conflicts exist)
   PROMETHEUS_PORT=9090
   GRAFANA_PORT=3000
   LOKI_PORT=3100
   NODE_EXPORTER_PORT=9100
   CADVISOR_PORT=8080

   # Grafana Admin Credentials
   GRAFANA_ADMIN_USER=admin
   GRAFANA_ADMIN_PASSWORD=your-secure-password-here

   # Grafana Public URL (set to your domain)
   GRAFANA_ROOT_URL=https://grafana.yourdomain.com

   # Optional: Grafana Plugins
   GRAFANA_PLUGINS=
   ```

6. **Deploy**
   - Click "Deploy"
   - Wait for deployment to complete
   - Check logs for any errors

#### Step 3: Configure Domain (Optional but Recommended)

1. **Add Domain in Coolify:**
   - Go to your monitoring service
   - Add domain (e.g., `grafana.yourdomain.com`)
   - Enable SSL/TLS (Let's Encrypt)

2. **Update DNS:**
   - Add A record pointing to your VPS IP
   - Wait for DNS propagation

#### Step 4: Verify Deployment

```bash
# Check if services are running
curl http://your-vps-ip:3000/api/health

# Check Prometheus targets
curl http://your-vps-ip:9090/api/v1/targets
```

### Method 2: One-Click Grafana + Separate Services (Alternative)

This method uses Coolify's one-click Grafana service with separate Prometheus deployment.

#### Step 1: Deploy Grafana (One-Click)
1. In Coolify: **Add Resource → Service**
2. Select **Grafana** from the list
3. Configure and deploy

#### Step 2: Deploy Prometheus Stack
1. Create a separate Docker Compose with Prometheus, Loki, Promtail, Node Exporter, cAdvisor
2. Deploy as Docker Compose resource
3. Configure Grafana to use `http://host.docker.internal:9090` for Prometheus

**Note:** Method 1 is recommended for easier management and service discovery.

---

## Instrumenting FastAPI Services

Add monitoring to your Exchange Rate Service (or any FastAPI application).

### Step 1: Add Dependencies

Add to `pyproject.toml`:
```toml
[project]
dependencies = [
    # ... existing dependencies
    "prometheus-fastapi-instrumentator>=7.0.0",
]
```

Or with uv:
```bash
cd /path/to/exchange-rate-service
uv add prometheus-fastapi-instrumentator
```

### Step 2: Instrument FastAPI App

Edit `src/main.py`:

```python
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI(
    title="Exchange Rate Service",
    # ... other config
)

# Add Prometheus instrumentation
Instrumentator().instrument(app).expose(app)

# ... rest of your code
```

### Step 3: Verify Metrics Endpoint

```bash
# Start your service
uv run uvicorn src.main:app --reload

# Check metrics
curl http://localhost:8000/metrics
```

You should see Prometheus metrics output.

### Step 4: Update Prometheus Configuration

In your monitoring project, edit `prometheus/prometheus.yml`:

```yaml
scrape_configs:
  # ... existing configs

  # Your FastAPI service
  - job_name: 'exchange-rate-service'
    scrape_interval: 10s
    static_configs:
      - targets: ['host.docker.internal:8081']  # Adjust port
        labels:
          service: 'exchange-rate-service'
          app: 'fastapi'
```

### Step 5: Redeploy Monitoring Stack

```bash
# If running locally
docker compose restart prometheus

# If on Coolify, commit and push
git add prometheus/prometheus.yml
git commit -m "Add exchange-rate-service scrape config"
git push
# Coolify will auto-deploy
```

### Step 6: Verify in Prometheus

1. Open Prometheus UI: http://your-vps-ip:9090
2. Go to **Status → Targets**
3. Look for `exchange-rate-service` - should show "UP"

---

## Grafana Configuration

### Access Grafana

- **Local:** http://localhost:3000
- **Production:** https://grafana.yourdomain.com
- **Default credentials:** admin/admin (change on first login)

### Import Dashboards

#### Method 1: Import by ID

1. Go to **Dashboards → Import**
2. Enter dashboard ID:
   - **1860** - Node Exporter Full
   - **179** - Docker Container & Host Metrics
   - **13639** - Loki Logs
   - **16110** - FastAPI Observability
3. Select **Prometheus** or **Loki** as datasource
4. Click **Import**

#### Method 2: Import from JSON

1. Download dashboard JSON from [Grafana.com](https://grafana.com/grafana/dashboards/)
2. Go to **Dashboards → Import**
3. Upload JSON file or paste JSON content
4. Configure datasource
5. Click **Import**

### Create Custom Dashboard

1. **Dashboards → New Dashboard**
2. **Add Panel**
3. **Select Prometheus** as datasource
4. Write PromQL query, e.g.:
   ```promql
   # CPU usage
   100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

   # Memory usage percentage
   (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

   # Request rate (FastAPI)
   rate(http_requests_total[5m])

   # Error rate (FastAPI)
   rate(http_requests_total{status=~"5.."}[5m])
   ```
5. Customize visualization
6. **Save Dashboard**

### Set Up Alerts

1. Go to **Alerting → Alert rules**
2. **New alert rule**
3. Configure:
   - **Query:** PromQL expression
   - **Condition:** Threshold
   - **Contact point:** Email, Slack, Discord, etc.
4. **Save**

Example alert:
```promql
# Alert if CPU > 80% for 5 minutes
100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
```

---

## Troubleshooting

### Services Not Starting

**Check logs:**
```bash
# All services
docker compose logs

# Specific service
docker compose logs prometheus
docker compose logs grafana
```

**Common issues:**
- **Port conflicts:** Change ports in `.env` file
- **Permission errors:** Check volume permissions
- **Memory issues:** Increase VPS resources

### Prometheus Targets Down

**Symptoms:** Targets show "DOWN" in Prometheus UI

**Solutions:**
1. **Check service names:** Verify Docker Compose service names
2. **Check network:** Ensure all services are on same network
3. **Check firewall:** Ensure ports are accessible
4. **Check service health:** `docker compose ps`

**For external services:**
- Use `host.docker.internal:PORT` instead of `localhost:PORT`

### Grafana Can't Connect to Datasources

**Symptoms:** "Data source connection failed"

**Solutions:**
1. **Use service name:** In Docker Compose, use `http://prometheus:9090`, not `localhost`
2. **Check datasource config:** Verify URL in datasources.yml
3. **Test connection:** Click "Save & Test" button
4. **Check network:** Ensure Grafana and Prometheus are on same Docker network

### No Metrics from FastAPI Service

**Check:**
1. `/metrics` endpoint exists: `curl http://localhost:8000/metrics`
2. Prometheus can reach service: Check Prometheus targets
3. Service is instrumented correctly
4. Firewall allows connections

**Debug:**
```bash
# Check if FastAPI is exposing metrics
curl http://localhost:8000/metrics | grep http_requests_total

# Check Prometheus scrape config
docker compose exec prometheus cat /etc/prometheus/prometheus.yml
```

### High Resource Usage

**Symptoms:** High CPU or memory usage on VPS

**Solutions:**
1. **Adjust scrape intervals:** Increase from 15s to 30s or 60s
2. **Reduce retention:** Lower from 30d to 15d or 7d
3. **Limit metrics:** Use `metric_relabel_configs` to drop unnecessary metrics
4. **Increase VPS resources:** Upgrade RAM/CPU

---

## Next Steps

1. ✅ Deploy monitoring stack to Coolify
2. ✅ Instrument your FastAPI services
3. ✅ Import pre-built dashboards
4. ✅ Set up critical alerts
5. ✅ Create custom dashboards for business metrics
6. 📊 Monitor and iterate!

---

## Additional Resources

### Official Documentation
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)

### Community Dashboards
- [Grafana Dashboard Library](https://grafana.com/grafana/dashboards/)

### Support
- [Prometheus Community](https://prometheus.io/community/)
- [Grafana Community Forums](https://community.grafana.com/)
- [Coolify Documentation](https://coolify.io/docs)

---

**Happy Monitoring! 📊🚀**
