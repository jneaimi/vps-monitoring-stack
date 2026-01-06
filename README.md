# VPS Monitoring Stack

Complete monitoring solution for VPS applications using Grafana, Prometheus, and Loki.

## 📊 What's Included

This monitoring stack provides comprehensive observability for your VPS:

- **Prometheus** - Metrics collection and time-series database
- **Grafana** - Visualization and dashboards
- **Loki** - Log aggregation and querying
- **Promtail** - Log collection agent
- **Node Exporter** - System metrics (CPU, memory, disk, network)
- **cAdvisor** - Docker container metrics

## 🚀 Quick Start

### Local Testing

```bash
# Clone and navigate to project
cd monitoring

# Copy environment file
cp .env.example .env

# Start all services
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f
```

### Access Services

- **Grafana:** http://localhost:3000 (admin/admin)
- **Prometheus:** http://localhost:9090
- **Loki:** http://localhost:3100

## 📚 Documentation

- **[Multi-Server Deployment](DEPLOYMENT.md)** - Deploy across multiple servers with centralized Grafana
- **[Research Findings](docs/research-findings.md)** - Industry research and best practices
- **[Deployment Guide](docs/deployment-guide.md)** - Complete deployment instructions

## 🎯 Features

### System Monitoring
- CPU, memory, and disk usage
- Network traffic and I/O
- System load and uptime

### Container Monitoring
- Per-container resource usage
- Container health and status
- Docker events and logs

### Application Monitoring
- Request rates and latency
- Error rates and status codes
- Custom business metrics

### Log Aggregation
- Centralized log collection
- Log parsing and filtering
- Full-text log search

## 🔧 Configuration

### Environment Variables

Copy `.env.example` to `.env` and customize:

```env
# Ports
PROMETHEUS_PORT=9090
GRAFANA_PORT=3000
LOKI_PORT=3100

# Grafana Admin
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=change-me
GRAFANA_ROOT_URL=https://grafana.yourdomain.com
```

### Add Your Applications

Edit `prometheus/prometheus.yml` to add your services:

```yaml
scrape_configs:
  - job_name: 'my-service'
    static_configs:
      - targets: ['host.docker.internal:8000']
        labels:
          service: 'my-service'
```

## 📊 Pre-Built Dashboards

Import these dashboards in Grafana:

| Dashboard | ID | Description |
|-----------|----|-----------|
| Node Exporter Full | 1860 | Complete system metrics |
| Docker Monitoring | 179 | Container metrics |
| Loki Logs | 13639 | Log exploration |
| FastAPI Observability | 16110 | FastAPI metrics |

## 🚢 Deployment

### Coolify Deployment (Recommended)

1. Create git repository and push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   gh repo create monitoring --private --push
   ```

2. In Coolify Dashboard:
   - Add Resource → Docker Compose
   - Select your repository
   - Add environment variables
   - Deploy

See [Deployment Guide](docs/deployment-guide.md) for detailed instructions.

## 🔍 Monitoring Your FastAPI Services

### Step 1: Add Instrumentation

```bash
# Add dependency
uv add prometheus-fastapi-instrumentator
```

### Step 2: Instrument App

```python
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI(title="My Service")

# Add metrics
Instrumentator().instrument(app).expose(app)
```

### Step 3: Configure Prometheus

Add to `prometheus/prometheus.yml`:

```yaml
- job_name: 'my-fastapi-service'
  static_configs:
    - targets: ['host.docker.internal:8000']
```

## 📁 Project Structure

```
monitoring/
├── docker-compose.yml           # Full stack (with Grafana)
├── docker-compose.agents.yml    # Agents only (no Grafana)
├── .env.example                 # Environment template
├── README.md                    # This file
├── DEPLOYMENT.md                # Multi-server deployment guide
├── docs/
│   ├── research-findings.md     # Research and validation
│   └── deployment-guide.md      # Deployment instructions
├── prometheus/
│   ├── prometheus.yml           # Prometheus config
│   └── alerts.yml              # Alert rules
├── loki/
│   └── loki-config.yml         # Loki configuration
├── promtail/
│   └── promtail-config.yml     # Log collection config
└── grafana/
    └── provisioning/
        ├── datasources/        # Auto-configured datasources
        └── dashboards/         # Dashboard providers
```

## 🐛 Troubleshooting

### Services Not Starting

```bash
# Check logs
docker compose logs

# Check specific service
docker compose logs prometheus
```

### Prometheus Targets Down

1. Verify service names in `prometheus.yml`
2. Check network connectivity
3. Ensure services are running: `docker compose ps`

### Grafana Can't Connect

- Use service names (e.g., `prometheus:9090`) in Docker Compose
- Use `host.docker.internal` for external services
- Verify datasource configuration in Grafana

See [Deployment Guide](docs/deployment-guide.md) for more troubleshooting.

## 📈 Performance

**Resource Requirements:**
- Minimum: 2GB RAM, 10GB disk
- Recommended: 4GB+ RAM, 20GB+ disk

**Data Retention:**
- Prometheus: 30 days (configurable)
- Loki: 30 days (configurable)

## 🔐 Security

**Default Configuration:**
- Change default Grafana password
- Use environment variables for secrets
- Consider adding authentication proxy
- Enable HTTPS for production

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

Built using best practices from:
- [Grafana Labs](https://grafana.com/)
- [Prometheus Community](https://prometheus.io/)
- [Coolify Documentation](https://coolify.io/docs)

---

**Need Help?** Check the [Deployment Guide](docs/deployment-guide.md) or open an issue.
