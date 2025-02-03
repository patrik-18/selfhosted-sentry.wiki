# Introduction

This Wiki page describes how did I designed and partially implemented a self-hosted version Sentry on AWS using Kubernetes (EKS). This approach ensures greater control over data, security, and cost optimization while maintaining scalability for high event volumes.
Given the requirement to handle 200M traceable requests per month with 1% failure rate (2M errors/month) and 200K session replays, I have designed an architecture that meets these demands efficiently.



# 1. Deployment Overview

## Infrastructure as Code (IaC)
Based on the first question, I have implemented the entire infrastructure using Terraform to ensure repeatability, scalability, and version control. The infrastructure is provisioned as code to prevent configuration drift and enable automated deployments.

![Self-hosted Sentry Infra](https://github.com/patrik-18/selfhosted-sentry/blob/main/others/infra_sentry.png)

## AWS Services Used
- EKS (Elastic Kubernetes Service) → Runs Sentry’s application components
- RDS (PostgreSQL) → Stores all transactional data
- ElastiCache (Redis) → Caches frequently accessed data to reduce database load
- S3 → Stores session replay data
- Load Balancer (ALB) → Routes traffic securely to the Sentry web service



## Networking and Security Design
- A VPC with private subnets ensures that RDS and ElastiCache are not exposed to the public
- Security groups and IAM roles enforce the principle of least privilege
- Ingress through ALB allows only HTTPS traffic with appropriate authentication controls with a big scalability option


## Implemetation
- [Terraform modules](https://github.com/patrik-18/selfhosted-sentry/tree/main/terraform/modules) for VPC, EKS, RDS, and ElastiCache (terraform/modules/*)
- Security Group and IAM configurations (terraform/modules/security)


## CI/CD Pipeline for Automated Deployment

I designed a CI/CD pipeline using GitHub Actions to automate infrastructure deployment, application updates, and rollback strategies.

- Terraform Plan & Apply → Automates AWS infrastructure provisioning
- Helm Deployment → Deploys Sentry onto EKS using Helm charts
- Post-Deployment Verification → Ensures pods are healthy and services are accessible


#  2. Application Monitoring & Performance Optimization

## 2.1 Service Level Indicators (SLIs) & Objectives (SLOs)
To ensure high availability and performance, I would track these following SLIs:
- Availability: Sentry API must be available (e.g.: 99.95% of the time)
- Error Rate: Percentage of failed requests (e.g.: must not exceed 1%)
- Latency: API response time (e.g.: should be under 500ms, this time can vary based on the real measurement on PROD environment)

## 2.2 Monitoring Stack
As the monitoring tool for availability, I would choose the BetterStack, as it has a few free features, also the pricing (pay as you go) is defined very friendly for a small amount of alarms, heartbeats or playwright checks or any advanced monitoring features for the future. Also is good to have monitoring, at least for the basics outside of the AWS.

For our EKS cluster we will use Prometheus as the main metrics collection system. Prometheus will scrape metrics from EKS, Sentry pods, and key services, Grafana will provide real-time dashboards to visualize Sentry's performance, error rates, and resource usage.

We will use AWS CloudWatch to monitor infrastructure components like RDS, ElastiCache, Load Balancer (ALB), and VPC networking. From the CloudWatch we can use default or custom metrics, which we can use for advanced monitoring of AWS resources and its performance (CPU usage, slow queries, memory, network latency and many more).

### Summary

- BetterStack Monitoring → Monitors uptime and sends alerts for failures
- Prometheus + Grafana → Tracks EKS and application metrics
- AWS CloudWatch → Monitors database and networking health


# 3. Cost Estimation & Compare with Sentry Cloud

From the official [Sentry pricing web page](https://sentry.io/pricing/) I calculated the price around **$1 040/monthly**. As I put there values from the assignment:
- 200M traceable requests monthly
- 2M errors
- 200K session replays

For some values I couldn't type exact number so the price is only my best estimate. Also I counted with annual bill as its more affordable.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b1845548-7fff-1f07-749f-cf1ff6c84d25"><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Below is an estimated monthly cost breakdown for the AWS-hosted Sentry setup:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Service | AWS Cost Estimate
-- | --
Amazon EKS (2 nodes) | $150/month
Amazon RDS (PostgreSQL) | $200/month
ElastiCache (Redis) | $75/month
S3 (Session Replays) | $50/month
ALB & Data Transfer | $75/month
Total Cost | $550/month

In contrast with the Sentry official, the self-hosted setup could be much more cheaper.

# 4. Risks & Mitigation Strategies

### Security Risks
* Risk: Unauthorized access to user logs
* Mitigation: IAM policies, AWS Secrets Manager, private subnets, VPN configuration

### Performance Bottlenecks
* Risk: High latency due to database load
* Mitigation: Auto-scaling, Redis caching, PostgreSQL connection pooling

### Operational Overhead
* Risk: Managing updates and scaling
* Mitigation: Helm upgrades, automated monitoring alerts, autoscaling nodes


# 5. Scaling for a 50% Traffic Increase

To support 300M requests/month, I designed the system to be horizontally scalable:

- EKS Autoscaling → Increase/decrease nodes count dynamically (min_size=2, max_size=6)
- RDS Read Replicas → Reduce load on the primary database
- ElastiCache Scaling → Increase Redis memory size dynamically
- Ingress Load Balancing → AWS ALB can handle increased traffic very effectively


# Conclusion

In this solution of self-hosted Sentry application I used terraform as a IaC to describe all infrastructure resources in AWS.

The key infrastructure components are EKS where the Sentry app is hosted, ElastiCache (Redis) which speeds up application requests by caching frequently accessed data and database instance RDS (PostgreSQL) which stores all application data such as errors, users, and projects. These resources along with VPC and Network resources I also implemented and tested basic functionality in my AWS test account.

The extended version of my solution also counting with ALB, R53, S3 and few more components to have a solution fully ready and completed based on the requirements.  


The code itself is stored in GitHub repo. Deployment process is done by GitHub Action, where I implemented few workflows: TF plan/apply/destroy to manage deployment of terraform code and Deploy EKS workflow to deploy Sentry app into EKS cluster via Helm chart.


Sentry app is installed with its three components: Kafka which is used for message queue to handle large event ingestion for real-time processing, ClickHouse that handles event ingestion and analytics for Sentry, and Zookeeper which manages Kafka clusters. 

I could also use the built in database but as the task was focused to do scalable solution (and also because I like more native cloud solution) I choose implement it with RDS. The Elasticache (Redis) is used for more recent logs, files, messages. If the record is not found in Redis, app then querries RDS. Also there is S3 bucket which should be used only for large files (screenshot, crash report, minidump, ...) that don’t fit in Redis or PostgreSQL and for old records based on retention period. 



This implementation provides: 
- there's around 40-50% cost savings compared to Sentry Cloud
- Highly available and secure architecture
- Seamless scalability to handle future traffic growth

By self-hosting Sentry on AWS with EKS, RDS, and ElastiCache, I ensured a cost-efficient, scalable, and production-ready error tracking system. This approach gives us full control over error tracking and observability while leveraging AWS scalability and managed services to reduce operational overhead.