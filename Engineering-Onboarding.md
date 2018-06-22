# HCA DCP Organization

Broad's [HCA DCP Org. Google Site](https://sites.google.com/broadinstitute.org/hca-dcp-org) gives a good overview of the values and organization of DCP.

# Biology

* Read high-level overviews of the project from [MIT Technology Review](https://www.technologyreview.com/s/603499/10-breakthrough-technologies-2017-the-cell-atlas/) and Nature [[0](https://www.nature.com/news/how-to-build-a-human-cell-atlas-1.22239), [1](https://www.nature.com/news/the-human-cell-atlas-from-vision-to-reality-1.22854)].
* Read the [HCA Whitepaper](https://www.humancellatlas.org/files/HCA_WhitePaper_18Oct2017.pdf), which has good background on the project, its leadership, its strategy, its challenges, and the parts of the body that will be indexed there. Make sure to ask for and read a recent revision of the DCP overview section at the end.
* Read [Sarah Teichmann's review of Single Cell RNA-seq](https://pdfs.semanticscholar.org/2542/9d073fa94f74f51346e143a4adb6b9da7f04.pdf) (Optional)

# Development practices

## Reading
* Read the [DCP Glossary](https://docs.google.com/document/d/1DmSoUxfblKMZTb7fkI7mQ0a4dHHXpTTNJ4Ho7Fm9hDY/edit#heading=h.3h18f3unlez7) to be familiarized with common terms.
* Read the [DCP Overview](https://docs.google.com/document/d/1gufaG-aRI0Zp98W5ztXVQknDFo1TBalBcyP1eG7JWig/edit) to see an overview DCP's architecture.
* Check out the [DCP organizational website](https://sites.google.com/broadinstitute.org/hca-dcp-org/home) for an organization of important documents and information.

## Deployment
* Read the AWS serverless python framework [Chalice](https://github.com/aws/chalice)
* Try out [Terraform for AWS](https://www.terraform.io/docs/providers/aws/) ([tutorial here](https://www.terraform.io/intro/index.html))
* Try out Andrey's [Aegea](https://github.com/kislyuk/aegea) project for working with AWS
* Familiarize yourself with our [Travis CI Console](https://travis-ci.org/HumanCellAtlas/)

# Operations

For more on operations and processes refer to the [DCP Operations and Processes](https://github.com/HumanCellAtlas/wiki/wiki/%5BDRAFT%5D-DCP-Operations-and-Processes) page. Included below are fundamentals for DCP operators.

# Infosec

* The living [HCA InfoSec training presentation](https://docs.google.com/presentation/d/1RwPSSVNh3uGw5yWl6BDDZiH17V1ov7IHmGv0B0GgM4s/edit)

## Developing defensively
* PagerDuty's [InfoSec training presentation](https://sudo.pagerduty.com/for_engineers/) contains a good introduction to common exploits and strategies to defend against them
* The [OWASP Top10](https://www.owasp.org/index.php/Top_10-2017_Top_10) goes into more detail on these vulnerabilities

## Secrets Management
* Best practice is to store secrets in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/)

## Permissions
* Enable two factor authentication on your Github account

# AWS

## Reading and learning checklist
* [Lambda](https://aws.amazon.com/lambda/) documentation; pay special attention to the [best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) and [gotchas](https://theburningmonk.com/2018/01/im-afraid-youre-thinking-about-aws-lambda-cold-starts-all-wrong/)
* [Step Functions](https://aws.amazon.com/step-functions/) documentation
* Familiarize yourself with the [Cost Explorer](https://console.aws.amazon.com/cost-reports/home).
* Familiarize yourself with the [CloudWatch Management Console](https://console.aws.amazon.com/cloudwatch/home).
