# Monitoring Stack Research Findings

Research conducted on: 2026-01-06

## Executive Summary

The **Grafana + Prometheus + Loki** stack is the industry-standard monitoring solution for 2025/2026. This stack provides comprehensive observability with metrics collection (Prometheus), log aggregation (Loki), and visualization (Grafana).

---

## Stack Components Validation

### 1. Core Monitoring Stack

**Validated Stack:**
- **Prometheus** - Time-series metrics collection and storage
- **Grafana** - Visualization and dashboarding
- **Loki** - Log aggregation (lightweight alternative to ELK)
- **Promtail** - Log collection agent for Loki
- **Node Exporter** - System-level metrics (CPU, RAM, disk, network)
- **cAdvisor** - Docker container metrics

**Latest Versions (2025):**
- Grafana Loki: 3.4.1
- Grafana Promtail: 3.4.1
- Modern configurations include health checks and resource limits

**Source:** [Grafana Loki Docker Documentation](https://grafana.com/docs/loki/latest/setup/install/docker/)

---

## Best Practices (2025)

### Docker Compose Configuration

**Inter-Container Communication:**
- Use **service names** for DNS resolution within Docker Compose network
- Example: Use `prometheus:9090` instead of `localhost:9090`
- For external services: Use `http://host.docker.internal:PORT`

**Source:** [Monitoring Stack with Prometheus, Grafana, and Loki](https://devopswithamol.medium.com/monitoring-stack-with-prometheus-grafana-and-loki-using-docker-ed3759f0628b)

**Resource Management:**
- Include CPU and memory limits: `cpus: '0.01'`, `mem_limit: 512M`
- Add health checks for all services
- Use persistent volumes for data retention

**Network Architecture:**
- Create dedicated `monitoring` network
- Use bridge driver for Docker Compose deployments

---

## FastAPI Integration

### Instrumentation Library

**Recommended:** `prometheus-fastapi-instrumentator`

**Features:**
- Automatic `/metrics` endpoint exposure
- Tracks request count, latency, error rates
- Zero-code instrumentation possible
- Production-ready with customization options

### Scrape Configuration

**Scrape Interval Recommendations:**
- **High-traffic apps:** 5-10 seconds for near real-time insights
- **Standard apps:** 15-30 seconds (default)
- **Low-priority systems:** 30-60 seconds to reduce storage overhead

**Source:** [Building a Powerful Observability Stack for FastAPI](https://dimasyotama.medium.com/building-a-powerful-observability-stack-for-fastapi-with-prometheus-grafana-loki-426822422fd6)

### Pre-Built Dashboards

**Available Resources:**
- [FastAPI Observability Dashboard](https://grafana.com/grafana/dashboards/16110-fastapi-observability/)
- Community dashboards on Grafana Labs
- Ready-to-import JSON configurations

**Sources:**
- [Getting Started: Monitoring FastAPI with Grafana and Prometheus](https://dev.to/ken_mwaura1/getting-started-monitoring-a-fastapi-app-with-grafana-and-prometheus-a-step-by-step-guide-3fbn)
- [FastAPI Observability Lab (Dec 2025)](https://pub.towardsai.net/fastapi-observability-lab-with-prometheus-and-grafana-complete-guide-f12da15a15fd)

---

## Coolify Deployment

### Simplified Deployment Options

**Option 1: One-Click Grafana (Recommended for Simple Setups)**
- Grafana is available as a **one-click service** in Coolify
- Steps:
  1. Create a project in Coolify
  2. Add a resource
  3. Select Grafana from the service list
  4. Deploy with one click

**Option 2: Docker Compose (Recommended for Complete Stack)**
- Deploy entire monitoring stack in a single Docker Compose file
- Coolify supports Docker Compose deployments natively
- Advantages: Single deployment, coordinated services, shared network

**Source:** [Grafana | Coolify Docs](https://coolify.io/docs/services/grafana)

### Configuration for Coolify

**Datasource URL Configuration:**
- **Within Docker Compose:** `http://prometheus:9090`
- **External to Compose:** `http://host.docker.internal:9090`

**Important Note:** When configuring Grafana datasources in Coolify, use service names for containers in the same Docker Compose stack.

**Sources:**
- [Deploy Prometheus and Grafana in Coolify](https://peturgeorgievv.com/blog/deploy-prometheus-and-grafana-in-coolify-code-example)
- [Deploy Loki and Grafana with Coolify](https://crockettford.dev/blog/deploy-grafana-loki-with-coolify)

### Container Monitoring in Coolify

**cAdvisor Integration:**
- No one-click service available for cAdvisor
- Deploy via Docker Compose method
- Requires privileged mode for full container metrics

**Available Repository:**
- [Coolify Container Resource Monitoring](https://github.com/haydnjm/coolify-container-resource-monitoring)
- Provides ready-to-use configurations

---

## Three Pillars of Observability

Modern observability is built on three pillars:

1. **Metrics** (Prometheus)
   - Quantitative measurements
   - Time-series data
   - Aggregatable and queryable

2. **Logs** (Loki)
   - Event records
   - Contextual information
   - Debugging and troubleshooting

3. **Traces** (Optional: Tempo/Jaeger)
   - Request flow tracking
   - Distributed system insights
   - Performance bottleneck identification

**Source:** [FastAPI Observability](https://github.com/blueswen/fastapi-observability)

---

## Key Learnings

### What We'll Monitor

1. **System Metrics (Node Exporter)**
   - CPU usage, load average
   - Memory usage and swap
   - Disk space and I/O
   - Network traffic

2. **Container Metrics (cAdvisor)**
   - Container CPU and memory
   - Container network I/O
   - Container filesystem usage
   - Per-container resource limits

3. **Application Metrics (FastAPI + Prometheus)**
   - Request rate and latency
   - Error rates (4xx, 5xx)
   - Response time percentiles (p50, p95, p99)
   - Custom business metrics

4. **Logs (Loki + Promtail)**
   - Application logs
   - System logs
   - Container logs
   - Structured and unstructured logs

---

## Implementation Approach

### Step 1: Deploy Monitoring Stack
- Use Docker Compose for complete stack deployment
- Configure all services with health checks
- Set up persistent volumes for data retention

### Step 2: Instrument Applications
- Add `prometheus-fastapi-instrumentator` to FastAPI services
- Expose `/metrics` endpoint
- Configure Prometheus to scrape the endpoint

### Step 3: Configure Grafana
- Auto-provision Prometheus and Loki datasources
- Import pre-built dashboards
- Create custom dashboards for business metrics

### Step 4: Set Up Alerting
- Define alert rules in Prometheus
- Configure notification channels in Grafana
- Test alert delivery

---

## Retention and Storage

**Recommended Retention Periods:**
- **Prometheus metrics:** 30 days (configurable)
- **Loki logs:** 30 days (configurable)
- **Grafana dashboards:** Persistent (database)

**Storage Considerations:**
- Use Docker volumes for data persistence
- Monitor disk usage on VPS
- Set up retention policies to manage storage costs

---

## Additional Resources

### Documentation
- [Grafana Loki Docker Install](https://grafana.com/docs/loki/latest/setup/install/docker/)
- [Monitoring with Prometheus, Loki & Grafana](https://www.turbogeek.co.uk/prometheus-loki-grafana-monitoring-stack/)

### Tutorials
- [Setting Up a Monitoring Stack in Docker Compose](https://blog.diegocornejo.com/setting-up-a-monitoring-stack-in-docker-compose)
- [FastAPI Observability Practical Guide](https://blog.greeden.me/en/2025/12/16/fastapi-observability-practical-guide-grow-an-api-you-can-see-with-structured-logs-metrics-traces-and-error-monitoring/)

### GitHub Repositories
- [docker-compose-grafana](https://github.com/andregri/docker-compose-grafana)
- [grafana-prometheus-loki](https://github.com/maiobarbero/grafana-prometheus-loki)
- [fastapi-observability](https://github.com/blueswen/fastapi-observability)
- [fastapi-prometheus-grafana](https://github.com/Kludex/fastapi-prometheus-grafana)

---

## Conclusion

The Grafana + Prometheus + Loki stack is:
- ✅ **Industry standard** for 2025/2026
- ✅ **Production-ready** with extensive community support
- ✅ **Coolify-compatible** with straightforward deployment
- ✅ **FastAPI-friendly** with dedicated instrumentation libraries
- ✅ **Cost-effective** (all open-source components)
- ✅ **Scalable** from small VPS to large clusters

**Next Steps:** Follow the deployment guide to set up the monitoring stack on your Coolify-managed VPS.
