# NexaPlay Monitoring Project — Daily Journal

## Day 1 — Monday
**What I did today:**

**What I learned:**

**What confused me:**

**Pre-Assessment score:** ___/10

---

<!-- Add one entry every day through to Day 10 -->
# Week 1 Observability Journal

## Summary

This project involved designing and deploying a containerised observability stack using FastAPI, Prometheus, Alertmanager, and Grafana. The goal was to monitor application health, detect failures, and trigger alerts automatically.

---

## System Components

### FastAPI

The FastAPI application serves as the monitored service. It exposes metrics through a `/metrics` endpoint, which allows Prometheus to collect performance and health data.

---

### Prometheus

Prometheus is responsible for scraping metrics from the FastAPI application at regular intervals. It stores time-series data and evaluates alert rules based on the collected metrics.

---

### Alert Rules

Alert rules define the conditions under which alerts should be triggered. Two rules were implemented:

* **ServiceDown**: Fires when the application is unreachable (`up == 0`)
* **HighErrorRate**: Fires when 5xx errors exceed 5% over time

The `for` field ensures alerts only fire after sustained conditions, reducing false positives.

---

### Alertmanager

Alertmanager receives alerts from Prometheus and routes them to a configured receiver. In this project, alerts are sent to a webhook endpoint for verification.

---

### Grafana

Grafana provides visual dashboards by connecting to Prometheus as a data source. It enables real-time monitoring of application metrics and system behaviour.

---

## How the System Works

FastAPI exposes metrics → Prometheus scrapes metrics → alert rules evaluate conditions → alerts are sent to Alertmanager → notifications are delivered → Grafana visualises the data.

---

## Challenges Faced

* Ensuring Prometheus correctly loaded alert rule files
* Fixing Docker volume mount issues for configuration files
* Resolving YAML syntax and indentation errors
* Debugging missing alert notifications due to missing Alertmanager configuration

---

## Testing and Validation

Alerts were tested by simulating failure scenarios:

* Stopping the FastAPI container to trigger ServiceDown
* Generating 500 errors to test HighErrorRate

Alerts were verified in Prometheus and confirmed via webhook notifications.

---

## Lessons Learned

* Understanding how Prometheus evaluates rules based on scraped data
* Importance of correct file paths and volume mounting in Docker
* Debugging distributed systems requires checking each component in the pipeline
* Alerting systems must be tested using real failure scenarios

---

## Conclusion

The observability stack is fully operational and demonstrates real-world monitoring, alerting, and troubleshooting workflows. This project provides practical experience with DevOps tools and system observability.

