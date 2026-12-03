# 00 – Team Game Plan (about 3 hours, 2 people)

**Rule from the submission doc:** *each* team member must complete the AWS build in **their own** AWS Academy lab.
Each member also uploads their **own** submission doc. So you both build, side by side,
and split the paperwork while RDS and the instances spin up.

- **Partner A** – "Diagram lead"
- **Partner B** – "Cost lead"

## Flowchart

```mermaid
flowchart TD
    S([Start: both open AWS Academy lab, Start Lab]) --> P0

    subgraph BUILD["Phase 1 - BOTH build in your own lab (see 01-implementation.md)"]
        P0["Step 0: inspect VPC, subnets, NAT, SGs, Example-LT"] --> P1["Step 1: fix security groups ALB to App to DB"]
        P1 --> P2["Step 2: create RDS MySQL - countries, Secrets Manager, Public access No"]
        P2 --> P3["Steps 3-4: launch template check, target group, ALB in public subnets"]
        P3 --> P4["Step 5: Auto Scaling group in private subnets, ELB health checks"]
    end

    P4 --> W{"RDS Available and targets healthy?"}
    W -- "not yet, about 10-15 min" --> SPLIT
    SPLIT["Use the wait: A works on diagram, B works on cost estimate"] --> W
    W -- yes --> P6

    subgraph DATA["Phase 2 - BOTH import and test"]
        P6["Step 6: Session Manager, import Countrydatadump.sql, 214 rows"] --> P7["Step 7: open ALB DNS, Query page shows data"]
        P7 --> SUB["Submit in lab, Grades shows 7 of 7"]
    end

    SUB --> OK{"7 of 7?"}
    OK -- no --> FIX["Troubleshooting tables in 01-implementation.md, fix, resubmit"] --> SUB
    OK -- yes --> DOCS["Both partners at 7 of 7"]

    subgraph PAPER["Phase 3 - split, then swap"]
        DOCS --> A1["A: finish and export diagram PNG, see 02-diagram-checklist.md"]
        DOCS --> B1["B: finish calculator.aws, share link and screenshot, see 03-cost-estimate.md"]
        A1 --> X["Swap and review each other's work against the checklists"]
        B1 --> X
    end

    X --> Q["Phase 4: questions - each outlines 5, discuss all 10, each writes own answers"]
    Q --> FIN["Phase 5: paste diagram, link, screenshot, answers into Submission.docx"]
    FIN --> UP([Each uploads own doc to Canvas, then End Lab])
```

## Timeline

| Time | Partner A | Partner B | Done when |
|---|---|---|---|
| **0:00–0:10** | Start Lab, Step 0 inspection | Start Lab, Step 0 inspection | You both know your SG names and the LT name |
| **0:10–0:25** | Steps 1–2: SGs, **start RDS creation** | Steps 1–2: SGs, **start RDS creation** | Both DBs show *Creating* |
| **0:25–0:50** | Steps 3–5: LT, target group, ALB, ASG | Steps 3–5: LT, target group, ALB, ASG | Both ASGs launched 2 instances |
| **0:50–1:05** | While waiting, fix the diagram (punch list in file 02) | While waiting, build the cost estimate (file 03) | RDS *Available*, targets *healthy* |
| **1:05–1:25** | Step 6 import, Step 7 test, **Submit** | Step 6 import, Step 7 test, **Submit** | **Both** have Grades 7/7 |
| **1:25–1:45** | Finish and export the diagram PNG | Finish the estimate, share link, screenshot | Files sent to each other |
| **1:45–1:55** | Review B's estimate vs your build | Review A's diagram vs your build | Diagram, estimate and build all match |
| **1:55–2:40** | Outline **Q1–Q5** from file 04, then talk through all 10 | Outline **Q6–Q10** from file 04, then talk through all 10 | Each person has written all 10 answers in their own words |
| **2:40–3:00** | Assemble own doc, final checklist, upload, End Lab | Assemble own doc, final checklist, upload, End Lab | Both submitted on Canvas |

## Decide these together in the first 5 minutes

Write the answers down so your builds, diagram and estimate all match:

- [ ] **Single-AZ or Multi-AZ RDS?** Multi-AZ matches the diagram you've started (it has a standby). It costs about $0.80 per day more.
- [ ] **ASG sizes:** desired 2 / min 2 / max 4, target tracking at 60% CPU.
- [ ] **Names:** `exampledb`, `ExampleALB`, `ExampleApp` (target group), `Example-ASG`.

## Speed tips

- **Start RDS creation as early as possible.** It's the longest wait, and you can build the ALB and ASG while it creates.
- Build **at the same time, side by side.** If one of you hits an error, the other compares their console screen to find the difference.
- The two most common time-wasters, both covered in file 01:
  - Forgetting the **Initial database name `countries`**.
  - Choosing **self-managed** credentials instead of **Managed in AWS Secrets Manager**.
- Don't stop to perfect the diagram until **both** of you have 7/7. The implementation is worth 35% and is the only part that can block on AWS.
- Hand in what you have before the deadline (Dec 6, 11:59 pm). You have 3 attempts on Canvas, and you can resubmit the lab as many times as you need.

## Final pre-upload checklist (each person)

- [ ] Lab **Grades: 7/7** (screenshot it for your own records)
- [ ] Your name and your partner's name at the top of the submission doc
- [ ] Diagram PNG inserted, legible, every required component labeled
- [ ] Calculator **share link** pasted, and the estimate name includes your CPP username
- [ ] Cost screenshot shows the 12-month total and every service
- [ ] All 10 questions answered, **every sub-part**, in your own words, with details from your build
