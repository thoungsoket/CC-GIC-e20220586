# Midterm Practical Exam – Variant 8
## One Load Balancer, Two Services: Path-Based Routing

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** voclabs/user5623376=THOUNG_SOKET
- **Date completed:** December 4, 2026
- **AWS Region:** us-east-1 (N. Virginia)

## 1. Custom VPC & Routing

Created a custom VPC named `route-vpc` with CIDR `10.82.0.0/16`.

Created two public subnets in different Availability Zones:
- `route-pub-a`: `10.82.1.0/24` in `us-east-1a`
- `route-pub-b`: `10.82.2.0/24` in `us-east-1b`

Attached `route-igw` and configured `route-pub-rt` with a default route to the Internet Gateway.

![route-vpc subnets and public route table](images/01-route-vpc-subnets.png)

## 2. Security Group Chaining

Created two Security Groups:
- `edge-sg`: Allows HTTP port 80 from `0.0.0.0/0` for the load balancer.
- `svc-sg`: Allows HTTP port 80 only from `edge-sg`.

This prevents users from accessing the EC2 web servers directly.

![svc-sg allows HTTP from edge-sg only](images/02-svc-sg-inbound.png)

## 3. Target Groups & Health Checks

Launched three EC2 instances using Amazon Linux 2023 and `t3.micro`:
- `site-a` in `us-east-1a`
- `site-b` in `us-east-1b`
- `api-1` in `us-east-1b`

Created two target groups:
- `site-tg`: Contains `site-a` and `site-b`, with health check path `/`.
- `api-tg`: Contains `api-1`, with health check path `/api/health`.

All three instances were verified as Healthy.

![site-tg targets and api-tg health check](images/03-site-api-targets.png)

## 4. Listener Rules

Created an internet-facing Application Load Balancer named `route-alb` with an HTTP listener on port 80.

Configured three routing rules:
- **Priority 10:** `/api/*` forwards to `api-tg`.
- **Priority 20:** `/admin` and `/admin/*` return HTTP `403` with the message `Blocked at the load balancer - e20220586`.
- **Default:** All other requests forward to `site-tg`.

![route-alb listener rules](images/04-listener-rules.png)

## 5. Routing Tests

Tested the website using the ALB DNS name. It displayed my name, student ID, and a site server hostname.

![Site page through the ALB](images/05-browser-site-root.png)

Tested `/api/status.json`. It displayed JSON containing `"service": "api"`, my student ID, and the API server hostname.

![API JSON through the ALB](images/06-browser-api-json.png)

Tested `/admin`. The ALB blocked the request with a fixed HTTP `403` response, verified using Chrome Developer Tools.

![Fixed 403 response for admin](images/07-browser-admin-403.png)

## 6. No Direct Access

Tried to access `site-a` using its public IP address `184.198.217.193`.

The browser returned `ERR_CONNECTION_TIMED_OUT` because the server Security Group accepts HTTP traffic only from the load balancer Security Group.

![Direct public IP times out](images/08-direct-ip-blocked.png)

## 7. README Question

**Why must `api-tg` use the health check path `/api/health` instead of `/`?**

The API server does not have an `index.html` page at `/`, so checking `/` may return a 404 error and make the target Unhealthy. The `/api/health` path returns `OK` with HTTP status 200, so the load balancer can correctly check that the API server is working.

## Clean-Up Confirmation

- [ ] `route-alb`, `site-tg`, `api-tg`, `site-a`, `site-b`, `api-1`, `svc-sg`, `edge-sg`, `route-igw`, and `route-vpc` deleted.
