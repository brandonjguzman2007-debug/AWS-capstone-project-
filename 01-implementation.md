# 01 – Implementation (35%)

This part is graded automatically when you choose **Submit** in the AWS Academy lab.
The grader runs 7 checks:

| # | Check | What makes it pass |
|---|---|---|
| 1 | Load Balancer is created | An **Application** Load Balancer in Project VPC, in Public Subnet 1 + Public Subnet 2 |
| 2 | Application is reachable | The ALB DNS name returns the site, with healthy targets behind it |
| 3 | App server in private subnets | The ASG uses **Private Subnet 1 + Private Subnet 2** only |
| 4 | RDS MySQL created | Engine = **MySQL** (not Aurora, not MariaDB) |
| 5 | DB uses Secrets Manager | Credentials = **"Managed in AWS Secrets Manager"** (RDS creates the secret) |
| 6 | DB is not public | Public access = **No** |
| 7 | EC2 launched by an ASG | The instances are created by the Auto Scaling group, not launched by hand |

---

## Read this first: how the provided PHP code finds the database

The provided `get-parameters.php` does **not** read a config file. On every page load it does this:

1. It asks the RDS API for the DB instances in the Region and uses the **first one** (`DBInstances[0]`).
2. It lists Secrets Manager secrets whose name contains **`rds!`** and reads the **first one**.
3. It uses the hard-coded database name **`countries`**.

This leads to four rules. Breaking any one of them makes the Query page fail even when everything else looks right:

- Create **exactly one** RDS DB instance in the account. Delete any failed or extra ones.
- Let RDS manage the password (**Managed in AWS Secrets Manager**). A secret you create by hand
  will not be named `rds!...`, so the app will not find it.
- The initial database name must be exactly **`countries`**.
- The EC2 instances need the lab's **IAM role (instance profile)**, which allows `rds:DescribeDBInstances`,
  `secretsmanager:ListSecrets` and `secretsmanager:GetSecretValue`. They also need outbound internet
  through the **NAT gateway** to reach those APIs.

---

## Step 0 – Look at what the lab already built (5 min)

Open the AWS console from the lab with **Start Lab**, then the **AWS** link. Check these items:

- **VPC → Your VPCs:** `Project VPC`.
- **VPC → Subnets:** Public Subnet 1/2, Private Subnet 1/2, DB Subnet 1/2. Write down their CIDRs.
- **VPC → NAT gateways:** one NAT gateway in Public Subnet 1, status *Available*.
- **VPC → Route tables:** the private route table has `0.0.0.0/0 → nat-...`. The public route table has `0.0.0.0/0 → igw-...`.
- **RDS → Subnet groups:** the DB subnet group the lab created.
- **EC2 → Security Groups:** note what exists. The cheat sheet mentions `ALBSG` and `ExampleDB-SG`.
  There may also be an app or web server SG.
- **EC2 → Launch Templates:** `Example-LT` (the cheat sheet calls it `Project-LT`).
  Open it and check these settings:
  - AMI = Amazon Linux 2023
  - Instance type = **t2.micro** (required by the spec)
  - **IAM instance profile** is set (Advanced details)
  - Security group (Network settings)
  - User data installs the app. **Do not edit the user data.**

## Step 1 – Security groups (least privilege)

Use the SGs the lab created if they exist. Fix their rules so they form this chain:

| SG | Inbound rule | Source |
|---|---|---|
| ALB SG (`ALBSG`) | HTTP 80 | `0.0.0.0/0` (anonymous web users) |
| App SG (the one in the launch template) | HTTP 80 | **ALB SG** (select the SG ID, not a CIDR) |
| DB SG (`ExampleDB-SG`) | MySQL/Aurora 3306 | **App SG** (select the SG ID) |

- Leave outbound as the default *All traffic*.
- Do **not** open SSH 22 to `0.0.0.0/0`. Admin access goes through Session Manager.
- If the launch template has **no** security group, create `AppSG` with the rule above.
  Then create a new launch template version that uses it (Step 3).

## Step 2 – RDS MySQL database (takes 10–15 min to create, so start it first)

**RDS → Databases → Create database:**

| Setting | Value |
|---|---|
| Creation method | Standard create |
| Engine | **MySQL** |
| Engine version | Latest **8.4.x**. Avoid 9.x, because it requires TLS by default and the PHP code doesn't use TLS. Avoid 8.0, which is now in paid *Extended Support* |
| RDS Extended Support (if shown) | **Unchecked** |
| Template | Dev/Test (or Free tier if you want Single-AZ) |
| Availability | **Single-AZ** (cheapest) or **Multi-AZ DB instance**. Pick one and keep it the same in the diagram and the estimate |
| DB instance identifier | `exampledb` |
| Master username | `admin` |
| Credentials management | **Managed in AWS Secrets Manager – most secure** |
| Encryption key (for the secret) | default `aws/secretsmanager` |
| Instance class | Burstable → **db.t3.micro**. If the lab blocks it, try db.t3.small |
| Storage | General Purpose SSD, 20 GiB. You may uncheck storage autoscaling |
| Compute resource | Don't connect to an EC2 compute resource |
| VPC | **Project VPC** |
| DB subnet group | **the lab's existing DB subnet group** (DB Subnet 1 + 2) |
| Public access | **No** |
| VPC security group | Choose existing → **ExampleDB-SG**. Remove `default` |
| Database authentication | Password authentication |
| Monitoring | Leave Database Insights at Standard (free). Turn **off** Enhanced Monitoring |
| Additional configuration → **Initial database name** | **`countries`** (easy to miss) |
| Deletion protection | Off (it's a lab) |

Choose **Create database**. If a "suggested add-ons" pop-up appears, close it.

Once it's *Available*, check **Configuration → Master credentials ARN**. It should point to a secret
named like `rds!db-xxxxxxxx`.

## Step 3 – Launch template

You need a launch template. The provided **Example-LT** already contains the PHP app and the SQL dump.
Edit it only if Step 0 found a problem:

- **EC2 → Launch Templates → Example-LT → Actions → Modify template (Create new version).**
  - Instance type `t2.micro`.
  - IAM instance profile = the lab's role.
  - Network settings: **don't** set a subnet. Set the App SG. Auto-assign public IP **disabled**.
  - Then go to **Actions → Set default version** and pick the new version.
- If nothing needs changing, use Example-LT as it is.

## Step 4 – Target group and Application Load Balancer

**EC2 → Target groups → Create target group:**

- Target type **Instances**. Name `ExampleApp`. Protocol **HTTP**, port **80**. VPC **Project VPC**.
- Health check: HTTP, path `/` (the default is fine).
- Don't register any targets. The ASG adds them. Choose **Create**.

**EC2 → Load balancers → Create → Application Load Balancer:**

- Name `ExampleALB`. Scheme **Internet-facing**. IP type IPv4.
- VPC **Project VPC**. Select **both** AZs. For each one, choose the **Public** subnet (Public Subnet 1, Public Subnet 2).
- Security group: **ALBSG**. Remove `default`.
- Listener HTTP:80 → forward to **ExampleApp**.
- Choose **Create load balancer**.

## Step 5 – Auto Scaling group

**EC2 → Launch Templates → Example-LT → Actions → Create Auto Scaling group:**

1. Name `Example-ASG`. Launch template version: **Default** (or Latest).
2. Network: VPC **Project VPC**. Subnets: **Private Subnet 1 and Private Subnet 2 only**.
3. Load balancing: **Attach to an existing load balancer** → choose from target groups → **ExampleApp**.
   - Health checks: check **Turn on Elastic Load Balancing health checks**. Grace period 300 s.
4. Group size: **Desired 2, Min 2, Max 4**.
   - Scaling: **Target tracking**, Average CPU utilization, target **60**.
   - Additional settings: check **Enable group metrics collection within CloudWatch**.
5. Tags: `Name = ExampleApp`.
6. Choose **Create Auto Scaling group**.

> Question 2 in the submission says you set desired = min = max. If you use 2/2/4 instead,
> write your answer to match what you actually configured.

Wait about 5 min. Then open **EC2 → Target groups → ExampleApp → Targets**. Both instances should be **healthy**.

## Step 6 – Import the data (Session Manager = admin "SSH" access)

The RDS instance must be *Available* before you do this step.

1. **EC2 → Instances** → select one `ExampleApp` instance → **Connect → Session Manager → Connect**.
2. Run:

```bash
sudo su - ec2-user
```

```bash
ls -l ~ /var/www/html | grep -i sql
```

Example-LT should have placed `Countrydatadump.sql` on the instance. If it isn't in either folder, search for it or download it:

```bash
sudo find / -name 'Countrydatadump.sql' 2>/dev/null
```

```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/22-lab-Capstone-project/s3/Countrydatadump.sql
```

3. Get the endpoint and the password.

   **Option A – console (what the assignment describes):**
   - Endpoint: **RDS → exampledb → Connectivity & security → Endpoint**.
   - Password: **Secrets Manager → `rds!db-...` → Retrieve secret value → password**.

   Run this, then paste the password when asked:

```bash
mysql -h <RDS-ENDPOINT> -u admin -p countries < Countrydatadump.sql
```

   **Option B – let the instance look them up**, the same way the PHP app does. This avoids copy/paste mistakes with long passwords. It also proves the IAM role and NAT path work:

```bash
EP=$(aws rds describe-db-instances --region us-east-1 --query 'DBInstances[0].Endpoint.Address' --output text)
```

```bash
ARN=$(aws rds describe-db-instances --region us-east-1 --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)
```

```bash
export MYSQL_PWD=$(aws secretsmanager get-secret-value --region us-east-1 --secret-id "$ARN" --query SecretString --output text | python3 -c 'import sys,json;print(json.load(sys.stdin)["password"])')
```

```bash
mysql -h "$EP" -u admin countries < Countrydatadump.sql
```

4. Check the import:

```bash
mysql -h "$EP" -u admin -p -e "SELECT COUNT(*) FROM countries.countrydata_final;"
```

   You should see **214** rows. (If you used Option B, the `-p` is not needed because `MYSQL_PWD` is set.)

**Troubleshooting the import**

| Symptom | Fix |
|---|---|
| `mysql: command not found` | `sudo dnf install -y mariadb105` |
| Hangs, then "Can't connect" | DB SG must allow 3306 **from the App SG**. The DB must be *Available* |
| `Unknown database 'countries'` | You skipped Initial database name. Run `mysql -h $EP -u admin -p -e "CREATE DATABASE countries;"` and import again |
| Error about `caching_sha2_password` / secure connection | Add `--ssl` to the mysql command |
| `aws: AccessDenied` in Option B | Instance profile missing from the launch template (Step 3). Use Option A or fix the LT |
| Session Manager "Connect" greyed out | Wait 5 min after launch. Check the instance has the IAM role and the private route table points to the NAT gateway |

## Step 7 – Test

1. **EC2 → Load balancers → ExampleALB** → copy the **DNS name**.
2. Open `http://<dns-name>` (http, **not** https). You should see *Example Social Research Organization*.
3. Choose **Query**, pick each option (Mobile phones, Population, Life expectancy, GDP, Mortality) and choose **Submit**.
   Each one should show a table of countries.

| Symptom | Likely cause |
|---|---|
| 502/503 or a timeout | Targets unhealthy. Check the App SG allows 80 from the ALB SG, and that the ALB is in the **public** subnets |
| Home page works, Query shows `Connection error` | DB SG rule, data not imported, or `countries` name wrong |
| Query shows an empty page or no rows | More than one RDS instance, a non-`rds!` secret, or the IAM role is missing |

## Step 8 – Submit and verify

- [ ] Only **one** RDS instance. Engine MySQL. Public access **No**. Master credentials ARN shows `rds!db-...`
- [ ] DB SG inbound 3306 source = App SG only
- [ ] ALB is internet-facing, in Public Subnet 1 + 2
- [ ] ASG uses Private Subnet 1 + 2 with ELB health checks. Its instances are t2.micro and *InService*
- [ ] Targets are **healthy**. The ALB URL loads, and the Query page returns data
- [ ] Choose **Submit → Yes** in the lab. After 2–3 min, open **Grades** and confirm 7/7

You can submit as often as you like, and only the last submission counts.
**Keep everything running when you choose Submit.** The checks look at live resources.

## Budget

- **End Lab** when you're done for the day. Resources keep running but the session closes.
  Never choose **Reset**, because it deletes everything.
- Your biggest costs are the NAT gateway (always on), the ALB, RDS and the 2 EC2 instances.
  That's roughly $3–4 per day for this design. Don't launch extra instances or databases.
- After your **final** graded submission and Canvas upload, you can delete the ASG, ALB and RDS
  instance to save budget.
