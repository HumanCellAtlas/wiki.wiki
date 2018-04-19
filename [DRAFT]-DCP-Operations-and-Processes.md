## Support Path

## Escalation Tree

## Observability

### Metrics

Both CloudWatch Metrics and log-based dashboarding via ElasticSearch and Kibana are currently provided.

* For CloudWatch Metrics, see the [CloudWatch Metrics Console](https://console.aws.amazon.com/cloudwatch/home) or the Grafana interface for the [dev](https://metrics.data.humancellatlas.org) or [prod](https://metrics.dev.data.humancellatlas.org).
* For log-based dashboarding via ElasticSearch visit the [dev](https://logs.dev.data.humancellatlast.org/_plugins/kibana) and [production](https://logs.data.humancellatlast.org/_plugins/kibana) Kibana dashboards.

A DCP-wide [health dashboard](https://metrics.data.humancellatlas.org/d/v4-0_FWiz/dcp-health-prod?refresh=1m&orgId=1) is provided via Grafana.

### Error Aggregation

The DCP logging system is integrated with [Airbrake](https://humancellatlas.airbrake.io/projects) to make exceptions and errors easier to digest.

### Alarms

Alarms are provided by CloudWatch Alarms. They are propagated to the Human Cell Atlas Slack.

## Service Level Objectives (SLOs)

Since DCP is in a pilot phase, development is focused on fulfilling readiness requirements before putting in firm SLOs
* There is a draft [production readiness checklist and SLOs](https://docs.google.com/document/d/1lhi0A7Bi6jTSAECrGuN4s4V3clkZXNtuNGsyTxvlzYM/edit?usp=sharing) document

## Release Process

The release process north star is being defined. We recognize that not all teams are ready to implement it fully.
* There is a [draft of the DCP-wide release process](https://docs.google.com/document/d/1HbSWuIABaavaHpCwaO0peA_uwTW5wBCdRnYoz7ZVQuQ/edit#) in progress
* The storage system (Blue Box) has a refined version of this process also in a [draft](https://docs.google.com/document/d/1zWWoBn7ocbkE2Br7QLGJiQqKQR1w-BxcEJ48FFLhgw4/edit#)