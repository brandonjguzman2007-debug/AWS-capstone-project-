# Highly Available Web Application on AWS

Capstone project for the AWS Academy Cloud Architecting course at Cal Poly Pomona (Fall 2026).
Built with teammate Allyson M.

I deployed a multi-tier web application for a fictional client, the Example Social Research Organization. The site keeps running if a server or an Availability Zone fails, and its database credentials are never hard-coded.

![Architecture diagram](architecture-diagram.png)

## What I built

| Layer | AWS services | Why |
| --- | --- | --- |
| Network | VPC in us-east-1 with public, private, and database subnets across 2 Availability Zones, Internet Gateway, NAT Gateway | Web servers and the database sit in private subnets with no direct internet access |
| Traffic | Application Load Balancer | Spreads visitors across healthy servers in both Availability Zones |
| Compute | EC2 instances in an Auto Scaling Group (desired 2, min 2, max 4), built from a Launch Template | Keeps 2 servers running at all times and replaces any that fail |
| Database | Amazon Aurora (MySQL compatible) with a primary and a standby in separate Availability Zones | Database survives an Availability Zone outage |
| Security | AWS Secrets Manager, IAM role, Session Manager | App reads database credentials at runtime; servers are managed without open SSH ports |

## How a request flows

1. A visitor's request comes in through the Internet Gateway to the Application Load Balancer.
2. The load balancer forwards it to a healthy EC2 instance in a private subnet.
3. The instance uses its IAM role to pull the database credentials from Secrets Manager.
4. The instance queries the Aurora database and returns the page.

## Cost estimate

Estimated with the AWS Pricing Calculator for a low-traffic, non-production setup in US East (N. Virginia).

| Service | Monthly cost (USD) |
| --- | --- |
| Amazon Aurora MySQL | 83.34 |
| Elastic Load Balancing | 22.27 |
| Amazon EC2 | 15.18 |
| Amazon VPC | 10.95 |
| AWS Secrets Manager | 0.40 |
| **Total per month** | **132.14** |
| **Total for 12 months** | **1,585.68** |

[View the full estimate](https://calculator.aws/#/estimate?id=b40f96b47a5b6f2e3a8bd29dcae0bc8f6a5de7c4)

![Cost estimate](cost-estimate.png)

## Design decisions

- **Auto Scaling Group instead of standalone EC2:** Even at a fixed size, the group replaces a failed server automatically, and it can grow to 4 instances when traffic rises.
- **Launch Template over Launch Configuration:** Templates support versions, so updating the AMI means creating a new version instead of rebuilding the whole config.
- **Secrets Manager over Parameter Store:** Credentials stay encrypted at rest and can rotate automatically without code changes.
- **Session Manager over SSH:** No port 22 open to the internet and no key pairs to manage.
- **Aurora instead of RDS MySQL:** The lab account didn't have permission to create an RDS MySQL database, so I deployed Aurora with MySQL compatibility. Aurora is the biggest line in the cost estimate; with permission, RDS MySQL would have been the cheaper fit for a site this size.

## How I'd scale it next

- **Database under load:** Most site traffic is reads, so add Aurora Read Replicas with Aurora Auto Scaling.
- **Web servers under load:** Raise the Auto Scaling Group's maximum or move to a larger instance type.
- **Large media downloads:** Store images and video in S3 and serve them through CloudFront instead of from the EC2 servers.

## Skills used

AWS networking (VPC, subnets, routing, NAT), load balancing, auto scaling, relational databases, high availability across Availability Zones, IAM, secrets management, cost estimation, architecture diagramming (draw.io)
