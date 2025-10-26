# Observability Demo Project

This is an observability demo project built with Docker Compose. It integrates an Nginx proxy, BAAS (Boolean as a Service) application, OpenTelemetry components, Prometheus, Loki, and Grafana.

## Architecture Overview

Here's what my observability setup looks like:

![Observability Network Overview](img/overview.png)

## How to Run This Project

Let's get this thing running! Here's what you need to do:

### 1. Install BAAS Dependencies

First, hop into the BAAS directory and install the Node packages:

```bash
cd baas
npm install
```

### 2. Start Everything with Docker Compose

Now go back to the root directory and fire up all the services:

```bash
cd ..
docker-compose up -d
```

### 3. Check Out the Dashboards

Once everything's running, you can access:
- **Grafana**: http://localhost:3000 (username: `admin`, password: `admin`)

## Where BAAS Comes From

The `Bass Service` in this project is based on this awesome open-source repo:

**Original Repository**: [https://github.com/bullgit/baas](https://github.com/bullgit/baas)

I taken it and added OpenTelemetry SDK integration and metrics collection capabilities, so it can expose Prometheus-format metrics.

## Project Structure

```
observability-demo/
├── baas/                    # BAAS service (modified from bullgit/baas)
│   ├── index.js            # Main app file (with OpenTelemetry integration)
│   ├── instrumentation.js  # OpenTelemetry configuration
│   └── package.json        # Dependencies
├── nginx/                  # Nginx configuration
├── img/                    # Architecture diagrams
├── screenshots/            # Project screenshots
├── docker-compose.yml      # Docker Compose config
├── otel-collector-config.yml  # OpenTelemetry Collector config
├── prometheus.yml          # Prometheus config
└── README.md              # This file!
```
## Tech Stack
- **Application**: Node.js
- **Proxy**: Nginx
- **Observability**: OpenTelemetry SDK, OpenTelemetry Collector
- **Metrics Storage**: Prometheus
- **Log Storage**: Loki
- **Visualization**: Grafana
- **Containerization**: Docker, Docker Compose
