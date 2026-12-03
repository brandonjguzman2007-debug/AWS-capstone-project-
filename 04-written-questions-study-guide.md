# 04 – Written Questions Study Guide (35%, 3.5 pts each)

> **Important:** the submission doc says *"No points will be awarded for copying answers from the internet or GenAI."*
> This file is a **checklist of facts and points** each answer needs. Write your answers **in your own words**, in full paragraphs.
> Tie each answer back to what *you* built (your subnets, your SGs, your ASG numbers, what happened during your import).
> Specific details from your own work are what make an answer "full marks" and not "lacking some detail".
> They are also proof the work is yours.

The rubric rewards **complete + detailed**. A good target is **2–4 solid paragraphs per question**. Answer **every sub-part** of a question.
Several questions have 2–4 sub-questions, and skipping one drops you to "lacking detail".

---

## Q1 – ALB vs NLB vs GWLB vs CLB

Cover each load balancer type: **OSI layer**, **protocols**, **routing ability**, **targets**, **typical use case**.

- **ALB:**
  - Layer 7. HTTP, HTTPS, HTTP/2, gRPC, WebSockets.
  - Content-based routing on path, host header, HTTP headers, query string, method and source IP.
  - Targets: instances, IP addresses, Lambda functions.
  - TLS termination (with ACM certificates and SNI), redirects, fixed responses, sticky sessions.
  - Integrates with AWS WAF, and can authenticate users (Cognito/OIDC).
  - Uses security groups.
  - Best for websites and microservices.
- **NLB:**
  - Layer 4. TCP, UDP, TLS.
  - Very high throughput (millions of requests per second) and very low latency.
  - **Static IP / Elastic IP per AZ**, and it preserves the client source IP.
  - Good for long-lived connections, gaming, IoT, non-HTTP protocols.
  - Backs **PrivateLink** endpoint services. Can front an ALB.
- **GWLB:**
  - Layer 3 (IP packets). Uses the **GENEVE** protocol on port 6081.
  - Deploys and scales **third-party virtual appliances**: firewalls, IDS/IPS, deep packet inspection.
  - Transparent "bump in the wire". Traffic is steered to it through route tables and **GWLB endpoints**.
- **CLB:**
  - **Previous generation.** Basic Layer 4 and Layer 7.
  - Instances are registered directly (no target groups).
  - No host/path routing, no Lambda/IP targets, and limited features.
  - Was built for EC2-Classic. AWS recommends migrating to ALB/NLB.
- **Tie-in:** you chose an ALB because this is an HTTP website. It can later route `/query` vs static content, add HTTPS, and add WAF.

## Q2 – Desired / Min / Max and why use an ASG at all

- **Desired capacity:** the number of instances the ASG tries to keep running *right now*. Scaling policies change this number.
- **Minimum:** the floor. The ASG never scales in below it.
- **Maximum:** the ceiling. Scaling out can never exceed it. It's also a cost guardrail.
- The rule is: min ≤ desired ≤ max.
- **Primary benefit even when the three values are equal: self-healing.** The ASG continuously checks health.
  If an instance fails (hardware fault, crash, AZ problem, someone terminates it), it **automatically terminates and replaces** it from the launch template.
  It also registers the new instance with the target group automatically. No human is needed.
- Other benefits worth a sentence each:
  - It **spreads instances across AZs** and rebalances them.
  - Every instance is identical, because they all come from the launch template.
  - **Instance refresh** makes rolling updates possible.
  - You can turn on scaling later just by changing the numbers.
- If you actually used **2/2/4 with CPU target tracking at 60%**, say so, and explain how desired moves between 2 and 4.

## Q3 – EC2 vs ELB health checks

- **EC2 health check (default):**
  - Uses the instance **state** (running vs stopped/terminated) and the **EC2 status checks**.
  - The **system status check** covers AWS-side issues: host hardware, power, network.
  - The **instance status check** covers OS-level issues: kernel panic, exhausted memory, broken network config, corrupted file system.
  - It knows nothing about the **application**. Apache or PHP can be dead while the instance shows "healthy".
- **ELB health check:**
  - The **target group** sends requests to each target (HTTP to path `/` on port 80, every *interval* seconds, with a *timeout*).
  - It counts consecutive successes or failures against the **healthy/unhealthy thresholds**. Success codes are 200 by default.
  - When enabled on the ASG, an instance is unhealthy if **either** check fails. The ASG then **replaces** it (after the **health check grace period**).
- **Why turn on ELB in production:** it checks what users actually experience, which is whether the web page responds.
- **What goes wrong without it** when the ALB can't reach an instance that EC2 reports as healthy:
  - The ALB stops sending traffic to it (marks the target unhealthy).
  - The ASG still counts it as healthy, so it is **never replaced**.
  - You silently run at reduced capacity. Remaining instances take more load, and you pay for an instance that serves nothing.
  - Someone has to notice and fix it by hand.
  - If every target ends up like this, the site goes down. (When all targets are unhealthy, the ALB "fails open" and sends traffic to all of them anyway, which returns errors.)
  - Target tracking might even launch *more* instances while the broken one stays.

## Q4 – Launch Configuration vs Launch Template

- **Launch configuration:**
  - The legacy option, used **only** by Auto Scaling.
  - **Immutable**: you can't edit it. To change anything you create a new one and point the ASG at it.
  - No versions, no history.
  - Missing newer features: mixed instance types, Spot + On-Demand mix, newer instance types released after 2022, some IMDSv2 and networking options, Capacity Reservations.
  - **AWS has discontinued it**: new accounts can't create launch configurations.
- **Launch template:**
  - **Versioned**: v1, v2… plus *Default* and *Latest* pointers.
  - A new version can inherit from an older one and change one field.
  - Usable by ASG, EC2 RunInstances, EC2 Fleet and Spot Fleet.
  - Supports mixed-instances policies and all current features.
  - IAM can control who uses which version.
- **Changing the AMI (the key part of the question):**
  - *With a template:* create a **new version** with only the new AMI ID changed. Set it as Default (or have the ASG use `$Latest`). Then run an **Instance Refresh** to roll out with a minimum healthy percentage, so there's no downtime.
  - **Rollback** is just switching back to the previous version, and the history is kept for auditing.
  - *With a configuration:* you copy it, create a whole new launch configuration, edit the ASG to use it, and replace instances. You have no built-in rollback or version history.

## Q5 – RDS Multi-AZ vs Aurora vs Aurora Serverless (plus DynamoDB)

Give **pros and cons for each** option. A table followed by paragraphs works well.

- **RDS for MySQL Multi-AZ:**
  - Pros:
    - Fully managed: patching, backups, point-in-time restore.
    - Standard MySQL, so the app works unchanged.
    - A **synchronous standby in another AZ** with automatic failover in about 1–2 min.
    - Cheapest of the HA options at small scale.
  - Cons:
    - The standby in the instance deployment **can't serve reads**.
    - You pay for 2 instances.
    - Failover means a short outage.
    - Read scaling needs separate **async read replicas**.
    - Storage is EBS-based and is provisioned or autoscaled in steps.
- **Aurora (MySQL-compatible):**
  - Pros:
    - Cloud-native storage: **6 copies across 3 AZs**, auto-grows up to 128 TiB.
    - **Up to 15 low-lag read replicas** behind a **reader endpoint**.
    - Faster failover (often under 30 s), and higher throughput than standard MySQL.
    - Backtrack and Global Database.
  - Cons:
    - Higher cost: a larger minimum instance class (db.t3/t4g.medium), plus I/O charges (Standard) or a higher price (I/O-Optimized).
    - Overkill for a 214-row dataset.
    - Some version lag behind community MySQL, and more lock-in.
- **Aurora Serverless v2:**
  - Pros:
    - Capacity scales automatically in fine-grained **ACUs**, and you pay per ACU-second.
    - Great for spiky or unpredictable traffic.
    - Can **auto-pause to 0 ACUs** when idle.
    - Still has Aurora's HA storage.
  - Cons:
    - More expensive per hour than a provisioned instance under steady load.
    - Resuming from pause takes seconds (a cold start).
    - Still pays for Aurora storage and I/O.
    - You must tune the min/max ACU settings.
- **DynamoDB:**
  - Pros:
    - Serverless NoSQL key-value store with single-digit-millisecond latency at any scale.
    - Multi-AZ by default, with on-demand or provisioned capacity.
    - Global tables and DAX caching.
    - No servers or patching.
  - Cons:
    - **Not relational and no SQL.** The PHP app uses `mysqli` and SQL queries, so you'd **rewrite the app and remodel the data**.
    - Ad hoc queries and scans are expensive or awkward. You design around access patterns up front.
    - No joins. 400 KB item limit.
- **Conclusion for this use case:** small, read-heavy, relational data, and code that already speaks MySQL. RDS MySQL is the best fit and lowest cost. Add Multi-AZ for availability.

## Q6 – Secrets Manager use case, benefits, and comparison with Parameter Store

- **Use case:** store, retrieve and **rotate** credentials such as DB passwords and API keys, so they are **never hard-coded** in source code, AMIs, user data or config files.
- **Development benefits:**
  - The app fetches credentials at runtime through an API/SDK call.
  - Rotating the password needs **no code change or redeploy**.
  - The same code works across dev, test and prod.
  - Your build shows this directly: `get-parameters.php` looks up the secret on every page load.
- **Security benefits:**
  - Encrypted with **KMS**.
  - Access controlled by **IAM** and resource policies. Here, only the EC2 instance role can read it.
  - **Automatic rotation**. RDS-managed master secrets rotate on a schedule, every 7 days by default.
  - Every access is logged in **CloudTrail**.
  - Versioning (AWSCURRENT / AWSPREVIOUS) and cross-Region replication.
  - Relevant to the scenario's **attempted ransomware breach**: credentials no longer sit on a server where an attacker could find them.
- **Parameter Store comparison:**
  - Part of Systems Manager. Stores hierarchical configuration plus **SecureString** (KMS-encrypted) values.
  - **Standard parameters are free** (4 KB limit). Advanced parameters are $0.05/month (8 KB, with parameter policies).
  - **No built-in rotation.** You'd have to build it with Lambda and EventBridge.
  - No native RDS integration.
- **Secrets Manager pricing:** $0.40/secret/month plus $0.05 per 10,000 API calls.
- **Why Secrets Manager wins here:**
  - RDS **creates and rotates** the master secret natively ("Managed in AWS Secrets Manager").
  - The provided PHP code is written to read a Secrets Manager `rds!` secret.
  - Rotation directly addresses the security concern in the scenario.
  - The cost is trivial (about $0.40/month).

## Q7 – Other ways to connect to EC2 and their security pros/cons

Methods from the ACA labs:

- **SSH with a key pair (.pem/.ppk)**, either directly to an instance with a public IP, or **through a bastion (jump) host** in a public subnet for private instances.
  - Pros: universal and works without AWS agents.
  - Cons:
    - Port 22 must be open (restrict it to admin IPs, never 0.0.0.0/0).
    - Private keys can be lost, shared or stolen.
    - The bastion is extra attack surface and cost, and must be patched.
    - Auditing is weak: you can't easily see who ran what.
- **EC2 Instance Connect** (browser or CLI).
  - Pros:
    - Pushes a **one-time public key valid for 60 seconds**, controlled by IAM and logged in CloudTrail.
    - No long-lived keys.
    - An **EC2 Instance Connect Endpoint** can reach private instances without a public IP.
  - Cons:
    - Still SSH, and still needs port 22 from the service's IP range or the endpoint.
    - Only supported AMIs work.
- **Session Manager** (what you used).
  - Pros:
    - **No inbound ports at all.** No SSH keys, no bastion.
    - Access is granted and revoked with IAM.
    - Full session logging to CloudWatch Logs or S3, and CloudTrail records it.
    - Works for instances in private subnets.
  - Cons:
    - Needs the SSM agent and an instance role with `AmazonSSMManagedInstanceCore`.
    - Needs outbound access to SSM endpoints (NAT gateway or VPC endpoints).
    - An overly broad IAM policy could give too many people shell access.
- Also worth naming: **EC2 Serial Console** for break-glass troubleshooting, and **RDP** for Windows.

## Q8 – What would you change?

Pick **3–5 changes** and justify each one (problem → change → benefit → cost/trade-off). Strong candidates:

- **The NAT gateway is a single point of failure.** There's only one, in AZ 1. If AZ 1 fails, the instances in AZ 2 can't reach Secrets Manager or the RDS API, so the site breaks there too.
  - Fix: add a **second NAT gateway** in Public subnet 2.
  - Better fix: add **VPC interface endpoints** for Secrets Manager, RDS and SSM. That traffic then stays private, and the NAT gateway may be avoidable.
- **HTTPS:** an ACM certificate on the ALB, a 443 listener, and an 80→443 redirect.
- **AWS WAF** on the ALB to protect against SQL injection and bots. The scenario mentions a breach attempt.
- **CloudFront** in front of the ALB to cache static and mostly-read pages, with Shield Standard DDoS protection.
- **Code and security findings** (these show you actually read the code):
  - `get-parameters.php` **writes the DB password to the Apache error log** (`error_log('Settings are: ' ... $pw)`).
  - It calls the RDS and Secrets Manager APIs **on every page load**.
  - It picks the **first** DB instance and the **first** `rds!` secret, which is fragile if a second database is ever added.
  - Fixes: pass explicit IDs, cache the secret with the Secrets Manager caching client, and remove the password logging.
- **Database:**
  - Multi-AZ, if you built Single-AZ.
  - Enforce **TLS** to the DB (`require_secure_transport`).
  - Longer backup retention and deletion protection.
- **Instance type:** t3.micro is cheaper and faster than the t2.micro the spec requires.
- **Operations:** require IMDSv2, add CloudWatch alarms with SNS notifications, and use a least-privilege IAM role.

## Q9 – Scaling scenarios (read-heavy)

**a) The database is taxed and the web servers are idle.**

- First, **measure**. Look at CloudWatch and Performance Insights: CPU, DatabaseConnections, ReadIOPS, and the top SQL.
- **Add a caching layer:** ElastiCache (Redis or Memcached) in a cache-aside pattern. The data rarely changes, so the hit rate is very high and the database barely gets touched.
- **Add RDS read replicas** (MySQL allows up to 15) and send the read queries to them. This needs a small code change to use a read endpoint.
  - Or migrate to **Aurora**, which has a **reader endpoint** and **replica auto scaling**.
- **Scale up** to a larger instance class. Expect a short interruption; Multi-AZ keeps it to a failover.
- Move to gp3 or Provisioned IOPS storage if the bottleneck is I/O.
- Use **RDS Proxy** if the problem is the number of connections from many app servers.
- Index or optimise queries. (Each query here is a full table scan, though the table only has 214 rows.)

**b) 32 app servers are taxed and the database is idle.**

- Raise the **ASG max** above 32, and tune the target-tracking value.
- **Scale up / change the instance family.** A t2.micro is burstable: under sustained load it **runs out of CPU credits and is throttled**. Move to t3/t4g unlimited, or compute-optimised c6i/c7g. Use a mixed-instances policy.
- **Offload work from the servers:**
  - Put **CloudFront** in front to cache pages, since the site is mostly reads.
  - Serve static assets (images, CSS) from **S3 + CloudFront**.
  - Turn on PHP OPcache.
- **Fix the per-request overhead.** Every page view makes RDS and Secrets Manager API calls through the NAT gateway. Caching the credentials cuts CPU, latency, API throttling risk and cost.
- Add **scheduled or predictive scaling** for known peaks.
- Check service quotas (the vCPU limit), and confirm the ALB isn't the bottleneck. The ALB scales automatically, but you can request pre-warming.

## Q10 – Adding 2 TB of images and videos

- **Store the media in Amazon S3.** Don't use EBS on the web servers, and don't store it as BLOBs in RDS.
  - S3 has 11 nines of durability and unlimited capacity.
  - It is decoupled from the EC2 fleet, so new instances don't need copies.
- **Storage classes:**
  - **S3 Intelligent-Tiering** for unknown access patterns, or Standard plus **lifecycle rules** that move old content to Standard-IA or Glacier Instant Retrieval.
  - Rough cost: 2 TB in Standard is about $47/month.
- **Delivery through CloudFront:**
  - Caching at edge locations worldwide gives low latency for researchers everywhere and lower load and cost.
  - Keep the bucket **private** and allow only CloudFront through **Origin Access Control (OAC)**.
  - Use **signed URLs or signed cookies** if only registered researchers should download. Add **Cognito** for researcher sign-up and sign-in.
- **Data transfer out is likely the biggest new cost.** Downloads of large video files add up fast.
- **Metadata:** add a table in the existing RDS database (or DynamoDB) with the title, country, culture, tags and S3 key. The PHP pages search that table and link to CloudFront URLs.
- **Video:** use **AWS Elemental MediaConvert** to transcode into adaptive-bitrate HLS for streaming, plus thumbnails.
- **Getting the initial 2 TB in:** S3 multipart upload, **AWS DataSync**, or S3 Transfer Acceleration. Snowball is overkill for 2 TB but worth naming as the option for much larger sets.
- **Ongoing uploads:** use **pre-signed URLs** so staff upload straight to S3, not through the web servers.
- **Security and operations:**
  - Turn on S3 Versioning and Block Public Access.
  - Optionally add Cross-Region Replication for disaster recovery.
  - Grant the EC2 IAM role s3:GetObject (or the permissions needed for pre-signing).
  - Put WAF on CloudFront.
- **Main point:** don't route large files through the ALB and EC2. That would overwhelm the app tier and the NAT gateway.
