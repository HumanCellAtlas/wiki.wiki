# HCA DCP Organization

Broad's [HCA DCP Org. Google Site](https://sites.google.com/broadinstitute.org/hca-dcp-org) gives a good overview of the values and organization of DCP.

## People

We maintain a [roster with bios](https://docs.google.com/document/d/1Gwrn2KgGGiEV37g0vhWnBrGLRvAPp-xXgq569R5WuPY/edit?usp=sharing) of people involved in HCA engineering efforts.

## Calendar / Event

Subscribe to [this .ical link](https://calendar.google.com/calendar/ical/broadinstitute.org_3k1lsin0pb4utgg8d87plnhcc8%40group.calendar.google.com/public/basic.ics) for the public HCA DCP calendar.

# Biology

* Read high-level overviews of the project from [MIT Technology Review](https://www.technologyreview.com/s/603499/10-breakthrough-technologies-2017-the-cell-atlas/) and Nature [[0](https://www.nature.com/news/how-to-build-a-human-cell-atlas-1.22239), [1](https://www.nature.com/news/the-human-cell-atlas-from-vision-to-reality-1.22854)].
* Read the [HCA Whitepaper](https://www.humancellatlas.org/files/HCA_WhitePaper_18Oct2017.pdf), which has good background on the project, its leadership, its strategy, its challenges, and the parts of the body that will be indexed there. Make sure to ask for and read a recent revision of the DCP overview section at the end.
* Read [Sarah Teichmann's review of Single Cell RNA-seq](https://pdfs.semanticscholar.org/2542/9d073fa94f74f51346e143a4adb6b9da7f04.pdf) (Optional)

# Data Coordination Platform Component Overview

Major systems and their repositories are listed in the following subsections by functional area.

Run through the [self-led DCP tutorial](https://github.com/HumanCellAtlas/dcp/blob/master/DCP_Tutorial.md).

Read the [DCP Overview](https://docs.google.com/document/d/1gufaG-aRI0Zp98W5ztXVQknDFo1TBalBcyP1eG7JWig/edit) to see an overview DCP's architecture.

## Ingest

* [ingest-staging-manager](https://github.com/HumanCellAtlas/ingest-staging-manager): Interaction between upload and ingest
* [ingest-validator](https://github.com/HumanCellAtlas/ingest-validator): Interaction between upload and ingest
* [ingest-exporter](https://github.com/HumanCellAtlas/ingest-exporter): Interaction between ingest and the data store
* [ingest-core](https://github.com/HumanCellAtlas/ingest-core): API
* [ingest-kube-deployment](https://github.com/HumanCellAtlas/ingest-kube-deployment): Kubernetes Deployment
* [metadata-schema](https://github.com/HumanCellAtlas/metadata-schema): Metadata schema

## Upload

* [upload-service](https://github.com/HumanCellAtlas/upload-service): runs validation jobs on uploaded data and stores it in the data store

## Data Store

* [data-store](https://github.com/HumanCellAtlas/data-store): Storage and replication of data and metadata; query for metadata

## Analysis

* [lira](https://github.com/HumanCellAtlas/lira): Listens to storage service notifications and submits workflows to the Cromwell execution engine
* [falcon](https://github.com/HumanCellAtlas/falcon): Manages queued workflows in the Cromwell and launches them.
* [skylab](https://github.com/HumanCellAtlas/skylab): Analysis pipelines
* [skylab-analysis](https://github.com/HumanCellAtlas/skylab-analysis): Analysis and benchmarking reports for Skylab pipelines
* [pipeline-tools](https://github.com/HumanCellAtlas/pipeline-tools): DCP adapter pipelines and associated tools
* [sctools](https://github.com/HumanCellAtlas/sctools): Tools for single cell data analysis
* [cromwell-tools](https://github.com/broadinstitute/cromwell-tools): Tools for working with the Cromwell workflow engine
* [secondary-analysis](https://github.com/HumanCellAtlas/secondary-analysis): integration test scripts and other automation related to the Secondary Analysis Service

## DCP-wide systems

* [dcp](https://github.com/HumanCellAtlas/dcp) - integration tests and scale test
* [logs](https://github.com/HumanCellAtlas/logs) - the logs!
* [hca-infra](https://github.com/HumanCellAtlas/dcp-infra) - Cloud user management

## Tools

* [dcp-cli](https://github.com/HumanCellAtlas/dcp-cli)
# Development practices

## Context

* Read the [DCP Glossary](https://docs.google.com/document/d/1DmSoUxfblKMZTb7fkI7mQ0a4dHHXpTTNJ4Ho7Fm9hDY/edit#heading=h.3h18f3unlez7) to be familiarized with common terms.
* Check out the [DCP organizational website](https://sites.google.com/broadinstitute.org/hca-dcp-org/home) for an organization of important documents and information.

## Deployment
* [Software Release SOP](https://docs.google.com/document/d/1HbSWuIABaavaHpCwaO0peA_uwTW5wBCdRnYoz7ZVQuQ/edit)
* AWS serverless python framework [Chalice](https://github.com/aws/chalice)
* Try out [Terraform for AWS](https://www.terraform.io/docs/providers/aws/) ([tutorial here](https://www.terraform.io/intro/index.html))
* Try out Andrey's [Aegea](https://github.com/kislyuk/aegea) project for working with AWS
* Familiarize yourself with our [Travis CI Console](https://travis-ci.org/HumanCellAtlas/)

## Observability

### Log indexing

To enable you to quickly search through application logs and debug issues, we maintain 30 days of log data in an ElasticSearch cluster.

Logging clusters are divided by environment boundaries.

* https://logs.dev.data.humancellatlas.org/_plugin/kibana - logs in the development account, covers dev, integration, and staging DCP deployments
* https://logs.dev.data.humancellatlas.org/_plugin/kibana - logs in the prod account, covers the prod DCP deployment

### Metrics

The components in DCP generate metrics from heterogeneous metrics systems some of which are listed below.

* ElasticSearch Clusters
* AWS CloudWatch Metrics
* GCP Monitoring

In order to be able to present metrics from these different metrics systems side by side, we use the [Grafana](https://grafana.com/) metrics presentation layer.

Grafana deployments are divided by environment boundaries.

* https://metrics.dev.data.humancellatlas.org/ - consolidates metrics from our development accounts; spanning dev, integration, and staging environments
* https://metrics.data.humancellatlas.org/ - consolidates metrics from our production accounts and production environment

# Operations

For more on operations and processes refer to the [DCP Operations and Processes](https://github.com/HumanCellAtlas/wiki/wiki/DCP-Operations-and-Processes) page. Included below are fundamentals for DCP operators.

# Infosec

* The living [HCA InfoSec training presentation](https://docs.google.com/presentation/d/1RwPSSVNh3uGw5yWl6BDDZiH17V1ov7IHmGv0B0GgM4s/edit)
* Install and configure [git-secrets](https://github.com/awslabs/git-secrets) to prevent accidental commits of sensitive information into repositories.

## Developing defensively

* PagerDuty's [InfoSec training presentation](https://sudo.pagerduty.com/for_engineers/) contains a good introduction to common exploits and strategies to defend against them
* The [OWASP Top10](https://www.owasp.org/index.php/Top_10-2017_Top_10) goes into more detail on these vulnerabilities

## Secrets Management

* Best practice is to store secrets in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/)
* Enable [git-secrets](https://github.com/awslabs/git-secrets) to ensure that you don't accidentally commit secrets to code

## Permissions

* Enable two factor authentication on your Github account

# AWS

## Reading and learning checklist

* [Lambda](https://aws.amazon.com/lambda/) documentation; pay special attention to the [best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) and [gotchas](https://theburningmonk.com/2018/01/im-afraid-youre-thinking-about-aws-lambda-cold-starts-all-wrong/)
* [Step Functions](https://aws.amazon.com/step-functions/) documentation
* Familiarize yourself with the [Cost Explorer](https://console.aws.amazon.com/cost-reports/home).
* Familiarize yourself with the [CloudWatch Management Console](https://console.aws.amazon.com/cloudwatch/home).
