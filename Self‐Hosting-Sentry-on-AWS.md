# Introduction

This Wiki page describing how did I designed and partially implemented a self-hosted version Sentry on AWS using Kubernetes (EKS). This approach ensures greater control over data, security, and cost optimization while maintaining scalability for high event volumes.
Given the requirement to handle 200M traceable requests per month with 1% failure rate (2M errors/month) and 200K session replays, I have designed an architecture that meets these demands efficiently.



# 1. Deployment Overview

## Infrastructure as Code (IaC)
Based on the first question, I have implemented the entire infrastructure using Terraform to ensure repeatability, scalability, and version control. The infrastructure is provisioned as code to prevent configuration drift and enable automated deployments.


## AWS Services Used
- EKS (Elastic Kubernetes Service) → Runs Sentry’s application components
- RDS (PostgreSQL) → Stores all transactional data
- ElastiCache (Redis) → Caches frequently accessed data to reduce database load
- S3 → Stores session replay data
- Load Balancer (ALB) → Routes traffic securely to the Sentry web service



## Networking and Security Design
- A VPC with private subnets ensures that RDS and ElastiCache are not exposed to the public
- Security groups and IAM roles enforce the principle of least privilege
- Ingress through ALB allows only HTTPS traffic with appropriate authentication controls


## Implematation
- [Terraform modules](https://github.com/patrik-18/selfhosted-sentry/tree/main/terraform/modules) for VPC, EKS, RDS, and ElastiCache (terraform/modules/*)
- Security Group and IAM configurations (terraform/modules/security)


## CI/CD Pipeline for Automated Deployment

I designed a CI/CD pipeline using GitHub Actions to automate infrastructure deployment, application updates, and rollback strategies.

- Terraform Plan & Apply → Automates AWS infrastructure provisioning
- Helm Deployment → Deploys Sentry onto EKS using Helm charts
- Post-Deployment Verification → Ensures pods are healthy and services are accessible


#  2. Application Monitoring & Performance Optimization

## 2.1 Service Level Indicators (SLIs)
- To ensure high availability and performance, I track the following SLIs:
- Uptime: Sentry API must be available 99.95% of the time.
- Failure Rate: Must not exceed 1%.
- Latency: API response time should be under 500ms

## 2.2 Monitoring Stack
- BetterStack Monitoring → Monitors uptime and sends alerts for failures
- Prometheus + Grafana → Tracks EKS and application metrics
- AWS CloudWatch → Monitors database and networking health


# 3. Cost Estimation & Compare with Sentry Cloud
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b1845548-7fff-1f07-749f-cf1ff6c84d25"><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Below is an estimated monthly cost breakdown for the AWS-hosted Sentry setup:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Service | AWS Cost Estimate
-- | --
Amazon EKS (2 nodes) | $150/month
Amazon RDS (PostgreSQL) | $200/month
ElastiCache (Redis) | $75/month
S3 (Session Replays) | $50/month
ALB & Data Transfer | $75/month
Total Cost | $550/month

</div><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In contrast, </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Sentry Cloud</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> pricing for similar traffic and replays would be </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">~$1500-$2000/month</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Self-hosting saves 60-70% of costs</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> but requires </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ongoing operational effort</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span></b>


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

- EKS AutoscalingI → ncrease/decrease node count dynamically (min_size=2, max_size=6)
- RDS Read Replicas → Reduce load on the primary database
- ElastiCache Scaling → Increase Redis memory size dynamically
- Ingress Load Balancing → AWS ALB can handle increased traffic very effectively


# Conclusion
By self-hosting Sentry on AWS with EKS, RDS, and ElastiCache, I ensured a cost-efficient, scalable, and production-ready error tracking system.

This implementation provides: 
- 60-70% cost savings compared to Sentry Cloud
- Highly available and secure architecture
- Seamless scalability to handle future traffic growth

This approach gives us full control over error tracking and observability while leveraging AWS scalability and managed services to reduce operational overhead.