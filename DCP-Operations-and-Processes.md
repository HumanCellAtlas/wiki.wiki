## Introduction

This document describes the processes and systems that are in place to support the operation of DCP services.  The information contained herein is designed to answer the following questions about operations:

 * What do we mean by "up and running"?
 * How do we find out when when things go wrong?
 * How do we deploy new changes to resolve discovered issues? 

Let us address each of these questions in turn:

*What do we mean by "up and running"?*

Service Level Objects (SLOs) for the systems should be created and measured so that we can determine if the systems is performing as expected.

*How do we find out when when things go wrong?*

There are several mechanisms through which we can find out our system is not operating as expected.
Firstly, we should be monitoring the system ourselves, collecting metrics on its operation and raising alarms when these metrics fall outside of expected ranges.  Second, we should collect feedback from our users.  A support system is required and a process to triage support issues and feed them to the correct engineers to address them.

*How do we deploy new changes to resolve discovered issues?*

When engineers have resolved issues or improved the system, we need a robust procedure to deploy these new changing to the production system.

The following sections expand on the above topics.

## Gitlab Wiki for Operations
The primary wiki used today related to all of DCP Ops including developer resources, runbooks, security, on-boarding and off-boarding is located in the Gitlab Wiki [here](https://allspark.dev.data.humancellatlas.org/dcp-ops/docs/wikis/home). 

## Support Path
Support is provided to queries written to [data-help@humancellatlas.org](mailto:data-help@humancellatlas.org). The support center is managed with Zendesk.

## Escalation Tree

The Escalation Tree answers the following questions.
* Who triages issues?
* How do they decide where issues should be escalated to?
* How fast should the response be?

Currently, triage is handled by a few product managers that are monitoring our Zendesk account. Data and metadata questions are routed to data wrangler and metadata teams. Technical issues are routed to the PM and EM of each DCP component.

As the volume of support queries increases, we will need to rotate designated people to respond to support queries. There is a proposal for how the escalation tree will work in the future in the [HCA DCP Helpdesk Proposal](https://docs.google.com/document/d/1aRmjj_cWdb_7boSmNucOX0rm0wszYf7Fn9FOMaXev6M/edit#heading=h.kcfh6rbnp548).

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
* There is a draft [production readiness checklist and SLOs](https://docs.google.com/document/d/1u7Xr4ibG4XympmVvIdYNxBkb2np1CMNy5X-rqHMq14Q/edit#heading=h.21etlupe79pl) document

## Release Process

The release process north star is being defined. We recognize that not all teams are ready to implement it fully.
* There is a [draft of the DCP-wide release process](https://docs.google.com/document/d/1HbSWuIABaavaHpCwaO0peA_uwTW5wBCdRnYoz7ZVQuQ/edit#) in progress
* The storage system (Blue Box) has a refined version of this process also in a [draft](https://docs.google.com/document/d/1zWWoBn7ocbkE2Br7QLGJiQqKQR1w-BxcEJ48FFLhgw4/edit#)