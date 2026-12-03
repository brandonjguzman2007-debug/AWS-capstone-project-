# 02 – Architecture Diagram (15%)

The rubric gives full marks only when every required component is present and the diagram is legible.
"Missing one or two components" drops you to 10–15 points.

## Required components (from the rubric and the submission doc)

- [ ] AWS Cloud → Region (`us-east-1`) → **Project VPC**
- [ ] Availability Zone 1 and Availability Zone 2
- [ ] **All 6 subnets**, named as in the starting diagram: Public subnet 1/2, Private subnet 1/2, DB subnet 1/2
- [ ] **Internet gateway**
- [ ] **NAT gateway** (in Public subnet 1)
- [ ] **Application Load Balancer** (in the public subnets)
- [ ] **Auto Scaling group** (spanning Private subnet 1 + 2)
- [ ] **EC2 instances** (one per private subnet)
- [ ] **RDS database** (MySQL, in the DB subnets)
- [ ] **AWS Secrets Manager**
- [ ] **IAM role** used to access Secrets Manager

## Review of your current draft

What's already right: the nesting (Cloud → Region → VPC → AZs → subnets), the AWS 2024+ icons,
the ASG spanning both private subnets, and Secrets Manager and the IAM role placed **outside** the VPC.
That placement is correct because they are regional services.

Fix these before you submit:

1. **"Private subnet 3" → "Private subnet 2".** The starting diagram has no subnet 3. A grader will read this as an error.
2. **Move the ALB into the public subnets.** Right now it sits on the AZ border outside every subnet.
   Either stretch the ALB so it spans Public subnet 1 and Public subnet 2, or put an ALB icon in each
   public subnet joined by a dotted line. The spec says the ALB lives in the public subnets.
3. **Connect the NAT gateway.** It currently has no lines. Draw a dashed arrow from the EC2 instances
   (or the private subnets) → NAT gateway → Internet gateway. Label it *outbound: Secrets Manager / RDS API calls, updates*.
   This is how the private instances reach Secrets Manager, so it matters to the design.
4. **Label every icon.** Several icons have no text:
   - EC2: `EC2 – ExampleApp (t2.micro)`
   - Red hard hat: `IAM role (instance profile)`
   - Red Secrets Manager icon: `AWS Secrets Manager – rds!db-… secret`
   - MySQL: `Amazon RDS for MySQL – primary` / `standby`
5. **Label the arrows** so the data flow reads left to right:
   - Users → IGW → ALB: `HTTP :80`
   - ALB → EC2: `HTTP :80`
   - EC2 → RDS: `MySQL :3306`
   - EC2 → IAM role: `assumes`
   - IAM role → Secrets Manager: `GetSecretValue`
   - RDS → Secrets Manager: `manages master credentials`
6. **Add the users.** Put a *Users* (or *Internet*) icon **outside** the AWS Cloud box, with an arrow
   into the Internet gateway. This shows the "anonymous web users" requirement.
7. **The standby must match your build.** You drew primary + standby, which means **Multi-AZ** RDS.
   Either deploy Multi-AZ and price it as Multi-AZ, or deploy Single-AZ and delete the standby.
   Label the arrow between them `synchronous replication`.
8. Tidy the text: "Availability Zone 1" (add the space), "Internet gateway", "Application Load Balancer", "Region: us-east-1 (N. Virginia)".

## Extras that earn "detail"

These are optional, but they make your diagram stand out from the minimum:

- **Security group** boxes (dashed red outlines) around the ALB (`ALBSG`), the EC2 instances (`App SG`)
  and the RDS instance (`ExampleDB-SG`). Add a small legend: `80 from 0.0.0.0/0 → 80 from ALBSG → 3306 from App SG`.
- **Systems Manager / Session Manager** icon with an "Administrator" user and an arrow to the EC2
  instances. Label it `admin shell access – no SSH port open`. This covers the "SSH access to administrators" requirement.
- A **Launch template** icon next to the ASG (`Example-LT`) and a **Target group** label on the ALB → EC2 arrow.
- **CloudWatch** icon linked to the ASG, labelled `CPU target tracking 60%`.

## Exporting so it's legible

- Don't screenshot. In draw.io, choose **File → Export as → PNG**:
  - Zoom 200%
  - Border 10
  - **Uncheck** "Grid"
  - Selection only = off
- Insert that PNG into the submission doc at full page width.
- Also choose **File → Save** to keep the `.drawio` file, in case you need to edit it later.
