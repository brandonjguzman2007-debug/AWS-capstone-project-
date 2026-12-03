# 03 – Cost Estimate (15%)

The rubric takes points off for each missing component. Price **every billable piece** of the design you built.
The submission doc also says to assume a **non-production, low-traffic** environment.

## Setup

1. Go to https://calculator.aws, choose **Create estimate**, and set the Region to **US East (N. Virginia)**.
2. Add the services below. Give each one a **Description** (for example "Application servers"). Descriptions show up in the summary and read well to a grader.
3. Choose **View summary**, then **Edit** next to "My Estimate". Rename it to include your **Cal Poly Pomona username**, for example `bguzman – ACA Capstone`.
4. Choose **Share**, acknowledge the warning, and copy the link into the submission doc.
5. Take a screenshot that shows the **12-month total** and **every service row**. Paste it into the submission doc.

## Services to add

The prices below are approximate on-demand us-east-1 rates. The calculator's own numbers are authoritative, so use whatever it shows.

| # | Service (search name) | Description | Configuration | ≈ Monthly |
|---|---|---|---|---|
| 1 | **Amazon EC2** | Application servers (ASG) | Linux, Shared tenancy, Workload: Consistent, **2 instances**, **t2.micro**, On-Demand, 100% utilization. EBS: gp3, **8 GB** each | ~$18.20 (2 × $8.47 + 2 × $0.64) |
| 2 | **Elastic Load Balancing** → Application Load Balancer | ExampleALB | 1 ALB, minimal traffic (e.g. 1 GB/month processed, a few new connections per second) | ~$16.50 |
| 3 | **Amazon VPC** → NAT Gateway | NAT gateway | 1 NAT gateway, about 1–5 GB data processed/month | ~$32.90 |
| 4 | **Amazon VPC** → Public IPv4 addresses | Public IPs (ALB × 2, NAT EIP × 1) | **3** in-use public IPv4 addresses | ~$10.95 |
| 5 | **Amazon RDS for MySQL** | Database | db.t3.micro, **Single-AZ or Multi-AZ (must match your build and diagram)**, On-Demand, 100% utilized, General Purpose SSD 20 GB, backup storage 0 GB extra | Single-AZ ~$14.70 / Multi-AZ ~$29.42 |
| 6 | **AWS Secrets Manager** | RDS master credentials | 1 secret, 30 days. About 300 API calls/day (the PHP code calls Secrets Manager on every page load) | ~$0.45 |

**Approximate totals:**
- Multi-AZ RDS: about **$108/month, about $1,300 for 12 months**.
- Single-AZ RDS: about **$94/month, about $1,125 for 12 months**.

### Free items (you can mention them in the doc instead of adding rows)

The following cost nothing:

- IAM role
- Security groups
- Launch template
- Auto Scaling itself (you pay only for the instances)
- Internet gateway
- Target group
- CloudWatch basic metrics
- ASG group metrics
- The `aws/secretsmanager` KMS key

Writing one sentence about this shows the grader you didn't forget those components.

## Tips for full marks

- **Don't forget the NAT gateway and the public IPv4 addresses.** These are the rows students miss most often.
  The NAT gateway is usually the single largest line item.
- If you set ASG max = 4, you can add a note: "estimate assumes the steady-state desired capacity of 2; scale-out to 4 would add ~$8.50/instance-month."
- Under the screenshot, add 2–3 sentences of assumptions: Region, On-Demand pricing, 730 hours/month, low traffic, non-production.
