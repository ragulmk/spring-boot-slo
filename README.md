# Splunk Log Analytics with OpenTelemetry

![CI](https://github.com/ragulmk/splunk-otel-logs/actions/workflows/ci.yml/badge.svg)

A local log analytics environment built using OpenTelemetry, Splunk,
Grafana Loki and Docker Compose.

The project focuses on collecting structured application logs,
routing them to multiple backends, and using them to investigate
application failures, performance degradation and authentication
events.

The log generator simulates four application services and supports
controlled incident scenarios for troubleshooting practice.

## Architecture

```mermaid
flowchart LR
    subgraph Services["Simulated Application Services"]
        GW[web-gateway]
        AU[auth-service]
        OR[orders-service]
        PA[payment-service]
    end

    Services -->|Structured JSON logs| F[(app.log)]
    F --> OC[OpenTelemetry Collector]
    OC -->|Splunk HEC| SP[Splunk]
    OC -->|OTLP| LK[Loki]
    LK --> GR[Grafana]
    SP --> D[Dashboards and Alerts]
