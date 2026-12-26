# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Date completed:** 27 December 2026
- **Public estimate link:** [My AWS Estimate](https://calculator.aws/#/estimate?id=8b0a66874aed912980563cf858353ee83643c753)
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.28 |
| Amazon RDS for MySQL | 244.92 | 2939.04 |
| **Total** | **328.58** | **3942.96** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

### 1. Which service costs the most in your estimate? Give one reason from its configuration.

**Answer:** Amazon RDS for MySQL costs the most at $244.92 per month because it uses Multi-AZ deployment, which requires a primary database and a standby database in another Availability Zone.

### 2. Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

**Answer:** When I changed from Multi-AZ to Single-AZ, the monthly cost decreased from $244.92 to $122.46. This reduces the cost by 50%. However, I lose the standby database in another Availability Zone and Multi-AZ automatic failover. If the database fails, the application may experience longer downtime.

### 3. The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

**Answer:** Because the second instance only runs during peak traffic. During normal traffic, only one instance is needed. This reduces the total running hours and saves money.

### 4. Why is it useful to estimate the cost of an architecture before deploying it?

**Answer:** It helps us plan the budget, compare different services, choose suitable resources, and avoid unexpected AWS bills.

## AI note

I used ChatGPT to help check my service configurations. I verified the settings and estimated costs using AWS Pricing Calculator.