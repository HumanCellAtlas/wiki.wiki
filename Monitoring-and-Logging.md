# Document Purpose

This document summarizes DCP's monitoring and logging systems.

## What is a monitoring system and why do we need it?

DCP is a distributed system. To understand if anything is broken and why it is broken in a distributed system, a monitoring system is required. A monitoring system includes.

* Metrics
* Alerting sytems
* Dashboards
* Log aggregation\*

\*Included under the broader umbrella of "[Observability](https://medium.com/@copyconstruct/monitoring-and-observability-8417d1952e1c)".

# Systems by purpose

## Configuration of monitoring
Configuration and deployment strategies for configuration live in [`dcp-monitoring`](https://github.com/HumanCellAtlas/dcp-monitoring). This includes the following:
* [Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html)
* [Alerts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
* [Log-based metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringPolicyExamples.html)
* [Dashboard templating for Grafana](https://grafana.com/)
* [Data sources](http://docs.grafana.org/features/datasources/) for Grafana dashboards

## Dashboarding (and general plotting)
Dashboarding is provided via two deployments of [Grafana](https://grafana.com/)
* [https://metrics.dev.data.humancellatlas.org/](https://metrics.dev.data.humancellatlas.org/) covers the `dev`, `integration`, and `staging` deployment environments
* [https://metrics.data.humancellatlas.org/](https://metrics.data.humancellatlas.org/) covers the `prod` deployment environment

The Grafana deployment code lives in the [metrics](https://github.com/HumanCellAtlas/metrics) repo.

Grafana can pull metrics from all time series data sources in DCP. Some examples include those below.

* [CloudWatch Metrics](http://docs.grafana.org/features/datasources/)
* [ElasticSearch](https://www.elastic.co/)
* [Google Cloud Platform Stackdriver Monitoring](https://cloud.google.com/monitoring/)
* [Postgres](http://docs.grafana.org/features/datasources/postgres/)

All dashboards are configured in the [`dcp-monitoring`](https://github.com/HumanCellAtlas/dcp-monitoring) repository.

## Log Aggregation

All application logs are set to [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html). You can access these logs in the following ways.

* [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) - Archival storage of the data. Search is slow, but most log entries go back 90 days. Switch AWS accounts for different deployment environments.
    * [AWS account with profile `hca` CloudWatch Logs console](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logs:) - contains the logs for the `dev`, `integration`, and `staging` deployment environments
    * [AWS account with profile `hca-prod`  CloudWatch Logs console](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logs:) `hca-prod` - contains the logs for the `prod` deployment environment
    * Note that you must set the account yourself
* [ElasticSearch Kibana Interface](https://www.elastic.co/products/kibana) - ElasticSearch indexes 30 days of logs from CloudWatch Logs to enable querying
    * [`hca` AWS Account ElasticSearch Kibana](https://logs.dev.data.humancellatlas.org/_plugin/kibana) - contains the logs for the `dev`, `integration`, and `staging` deployment environments
    * [`hca-prod` AWS Account ElasticSearch Kibana](https://logs.data.humancellatlas.org/_plugin/kibana) - contains the logs for the `prod` deployment environment

## Public build and application statuses

To indicate the status of builds and application to the public there is the [status-api](https://github.com/HumanCellAtlas/status-api).

* [https://status.dev.data.humancellatlas.org/](https://status.dev.data.humancellatlas.org/) - returns build and application statuses in the `dev`, `integration`, and `staging` deployment environments
* [https://status.data.humancellatlas.org/](https://status.data.humancellatlas.org/) - returns build and application statuses in the `prod` deployment environment

There is a [draft overview page](https://humancellatlas.github.io/) that summarizes all of the major builds and applications.

| link | image |
|------|-------|
| `https://status.dev.data.humancellatlas.org/build/HumanCellAtlas/data-store/master.svg` | ![](https://status.dev.data.humancellatlas.org/build/HumanCellAtlas/data-store/master.svg) |
| `https://status.dev.data.humancellatlas.org/service/dss-health-check-dev.svg` | ![](https://status.dev.data.humancellatlas.org/service/dss-health-check-dev.svg) |