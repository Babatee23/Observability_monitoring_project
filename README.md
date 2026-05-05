# NexaPlay Monitoring Project

## The Application

A simulated NexaPlay game server built with FastAPI.
It is already instrumented with Prometheus metrics.

Available endpoints:

GET  /health              — Health check
GET  /player/login        — Simulates a player login
GET  /matchmaking/find    — Simulates matchmaking
GET  /game/session        — Simulates an active game session
GET  /metrics             — Prometheus metrics endpoint

POST /admin/incident/start  — Triggers the incident scenario
POST /admin/incident/reset  — Resets the server to normal

## Your Job

The application is already instrumented. Everything else is yours to build:

- Dockerfile and docker-compose.yml
- Prometheus configuration and alert rules
- Grafana dashboard
- Alertmanager notification routing
- AWS S3 export script
- GitHub Actions validation workflow
- Runbook and incident report

## Getting Started

1. Read the full case study document before writing a single line
2. Complete the Pre-Assessment first
3. Get the app running — that is Day 1
fastapi-monitoring/
├── README.md
├── JOURNAL.md
├── compose.yaml
...
# Observability Monitoring Project

## Overview

This project demonstrates a complete observability stack using:

* FastAPI (application)
* Prometheus (metrics collection)
* Alertmanager (alert routing)
* Grafana (visualisation)
* Docker Compose (orchestration)

The system monitors application health, evaluates alert rules, and sends notifications when issues occur.

---

## Architecture

FastAPI → Prometheus → Alert Rules → Alertmanager → Webhook → Grafana

---

## Features

* Metrics exposed via `/metrics` endpoint
* Prometheus scraping and rule evaluation
* Alerting for:

  * Service downtime (ServiceDown)
  * High error rate (HighErrorRate)
* Alert notifications via webhook (Webhook.site)
* Grafana dashboard for visual monitoring
* Containerised deployment using Docker Compose

---

## Project Structure

```
.
├── app/                     # FastAPI application
├── prometheus/              # Prometheus config + rules
│   ├── prometheus.yml
│   └── rules/
│       └── alerts.yml
├── alertmanager/            # Alertmanager config
│   └── alertmanager.yml
├── grafana/                 # Grafana provisioning (optional)
├── compose.yaml             # Docker Compose file
├── README.md
└── JOURNAL.md
```

---

## Getting Started

### 1. Clone repository

```
git clone <your-repo-url>
cd observability-monitoring-project
```

### 2. Start services

```
docker compose up -d
```

---

## Access Services

* FastAPI: http://localhost:8000
* Metrics: http://localhost:8000/metrics
* Prometheus: http://localhost:9090
* Grafana: http://localhost:3000
* Alertmanager: http://localhost:9093

---

## Testing Alerts

### ServiceDown

```
docker compose stop fastapi
```

Wait ~1 minute → alert fires.

Restore:

```
docker compose start fastapi
```

---

### HighErrorRate

Trigger errors via test endpoint (e.g. `/error`) multiple times.

---

## Technologies Used

* Docker / Docker Compose
* Prometheus
* Alertmanager
* Grafana
* FastAPI (Python)

---

## Author

Babatola Adeniyi

