# Purpose

This document summarizes DCP's monitoring systems.

## What is a monitoring system and why do we need it?

DCP is a distributed system. To understand if anything is broken and why it is broken in a distributed system, a monitoring system is required. A monitoring system includes.

* Metrics
* Alerting sytems
* Dashboards

Under the broader umbrella of "[Observability](https://medium.com/@copyconstruct/monitoring-and-observability-8417d1952e1c)", log aggregation is also included in this list.

# Systems by purpose

## Configuration of monitoring
Configuration and deployment strategies for configuration live in [`dcp-monitoring`](https://github.com/HumanCellAtlas/dcp-monitoring). This includes the following:
* Health checks
* Alerts
* [Log-based metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringPolicyExamples.html)
* Dashboard templating for Grafana

## Dashboarding (and general plotting)
Dashboarding is provided via two deployments of [Grafana](https://grafana.com/)
* [https://metrics.dev.data.humancellatlas.org/](https://metrics.dev.data.humancellatlas.org/) covers the `dev`, `integration`, and `staging` deployment environments
* [https://metrics.data.humancellatlas.org/](https://metrics.data.humancellatlas.org/) covers the `prod` deployment environment

The grafana deployment code lives in the [metrics](https://github.com/HumanCellAtlas/metrics) repo.

## Log Aggregation

All application logs are set to [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)