# Cloud Lab 4 Submission — Amazon VPC

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** voclabs/user5623376=THOUNG_SOKET
- **Date completed:** 29 November 2026

---

## VPC and internet gateway

### 1. Create a VPC

I created a VPC named `lab4-vpc` with the IPv4 CIDR block `10.0.0.0/24`. I used this VPC to create my own network in AWS.

![VPC](images/01-vpc.png)

### 2. Create an internet gateway

I created `lab4-internet-gateway` and attached it to `lab4-vpc`. The internet gateway allows resources in the public subnet to communicate with the internet.

![Internet gateway attached](images/02-internet-gateway.png)

## Public subnet

### 3. Create a public subnet

I created `lab4-public-subnet` in Availability Zone `us-east-1a` with the IPv4 CIDR block `10.0.0.0/25`.

![Public subnet](images/03-public-subnet.png)

### 4. Configure the public route table

I added the route `0.0.0.0/0` pointing to `lab4-internet-gateway`. I also associated the public subnet with this route table.

This allows internet traffic to pass through the internet gateway.

![Public route table](images/04-public-route-table.png)

### 5. Launch an EC2 instance in the public subnet

I launched an EC2 instance named `lab4-ec2-01` using Amazon Linux 2 and instance type `t2.micro`.

I enabled a public IPv4 address and selected `LabInstanceProfile`.

![EC2 instance in the public subnet](images/05-ec2-public.png)

### 6. Test internet access from the public subnet

I used AWS Systems Manager Run Command to test internet access.

I ran this command:

```bash
sudo yum update -y
```

The command showed **Success**. This means the EC2 instance could connect to the internet to download updates.

![Internet test from the public subnet](images/06-test-public.png)

## Private subnet

### 7. Create a private subnet

I created `lab4-private-subnet` with the IPv4 CIDR block `10.0.0.128/25` in Availability Zone `us-east-1a`.

![Private subnet](images/07-private-subnet.png)

### 8. Create a NAT gateway

I created `lab4-nat-gateway` in the public subnet and allocated an Elastic IP address.

The NAT gateway allows the private EC2 instance to access the internet without having a public IP address.

![NAT gateway](images/08-nat-gateway.png)

### 9. Configure the private route table

I created a route table named `lab4-custom-route-table`.

I added the route `0.0.0.0/0` pointing to the NAT gateway and associated this route table with the private subnet.

![Private route table](images/09-private-route-table.png)

### 10. Launch an EC2 instance in the private subnet

I launched another EC2 instance named `lab4-ec2-02` using Amazon Linux 2 and instance type `t2.micro`.

I disabled the public IPv4 address and selected `LabInstanceProfile`.

![EC2 instance in the private subnet](images/10-ec2-private.png)

### 11. Test internet access from the private subnet

I used AWS Systems Manager Run Command again and ran:

```bash
sudo yum update -y
```

The command showed **Success**. This means my private EC2 instance could access the internet through the NAT gateway.

![Internet test from the private subnet](images/11-test-private.png)

---

## Questions

### 1. How many IP addresses does each block contain, and why do the two subnets not overlap?

The VPC `10.0.0.0/24` contains **256 IP addresses**.

Each subnet with `/25` contains **128 IP addresses**.

- Public subnet: `10.0.0.0` to `10.0.0.127`
- Private subnet: `10.0.0.128` to `10.0.0.255`

The two subnets do not overlap because they use different IP address ranges.

### 2. What makes the public subnet public and the private subnet private?

The public subnet has a route to the internet gateway. This allows an EC2 instance with a public IP address to communicate with the internet.

The private subnet uses a NAT gateway for internet access instead of connecting directly to the internet gateway.

### 3. Why is the NAT gateway placed in the public subnet?

The NAT gateway is placed in the public subnet because it needs internet access through the internet gateway.

It helps private instances access the internet without giving them public IP addresses.

### 4. Can someone on the internet connect to the private EC2 instance? Can it download updates?

No, someone on the internet cannot directly connect to `lab4-ec2-02` because it does not have a public IP address.

Yes, the private EC2 instance can download updates because its outgoing traffic passes through the NAT gateway.

I confirmed this by running `sudo yum update -y` successfully.

### 5. Why did the instances need LabInstanceProfile for Systems Manager?

`LabInstanceProfile` gives the EC2 instances the IAM permissions needed to communicate with AWS Systems Manager.

This allows me to run commands remotely without using SSH.

## Problems and how I solved them (optional)

During the lab, I had difficulty finding Amazon Linux 2 in the AWS Quick Start AMI list. I searched the AMI catalog and selected an Amazon Linux 2 image published by AWS.

During cleanup, I also had a problem detaching the internet gateway. AWS still showed a NAT gateway dependency even after I deleted the NAT gateway. I refreshed the AWS console and tried again. After that, I successfully detached and deleted the internet gateway.

## AI note (optional)

ChatGPT suggested checking the NAT gateway status when I could not detach the internet gateway.

I checked the NAT gateway in the AWS console and confirmed that it was deleted. Then I tried detaching the internet gateway again, and it worked.

## Clean up

- [x] Instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] `lab4-vpc` deleted.

