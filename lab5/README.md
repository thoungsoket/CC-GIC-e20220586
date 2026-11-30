# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** voclabs/user5623376=THOUNG_SOKET
- **Date completed:** November 30, 2026

---

## 1. Security Group Rules

I created a security group named `aws-database-options-security-group` for my EC2 instance. I added inbound rules for SSH port 22, frontend port 5173, and backend port 8000. I also kept the outbound rule to allow the instance to connect to other services.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

I launched an EC2 instance named `aws-database-options-lab-instance`. I used Ubuntu Server with the `t2.micro` instance type. The instance was running successfully and passed both status checks. I used this instance to run my application.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

I created an Amazon S3 bucket named `clab-imagestore-e20220586`. This bucket is used to store images uploaded through the application. I configured its public access settings and added a bucket policy to allow reading objects.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

I created an Amazon RDS MySQL database named `aws-dbo-sql`. The database status became **Available**. I connected to it from my EC2 instance and created a table named `user_post` inside the `educative_db` database.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

I created an Amazon Aurora MySQL cluster named `aws-dbo-aurora`. The cluster became **Available** and provided writer and reader endpoints. I connected to Aurora from EC2 and created a `users` table in the `educative_db` database.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

I created a DynamoDB table named `posts`. I used `post_id` as the partition key with the String data type. The table status became **Active**. This table is used to store post information for the application.

![DynamoDB table](images/06-dynamodb-table.jpg)

## 7. Application Configuration and Testing

I configured the application to use Amazon Aurora, RDS MySQL, DynamoDB, and S3. I started the application by running `npm start` on the EC2 instance. The frontend started on port 5173, and the FastAPI backend started on port 8000.

![Application started in the terminal](images/07-app-start.png)

I opened the application in Chrome using the EC2 public IP address and port 5173. The login page displayed successfully.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

The image below shows the main AWS resources I created during this lab. These include the EC2 instance, security group, RDS MySQL database, Aurora MySQL cluster, DynamoDB table, and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

I opened the signup page of the social media application. The page displayed a form with username, email address, and password fields.

![Application signup page](images/10-signup-post.png)

---

## Questions

### 1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

The Aurora primary instance answers both the writer and reader endpoints because there is no reader replica. The application can still work because the primary instance supports both reading and writing data.

### 2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

The `user_post` table in RDS stores the post ID and username. The `posts` table in DynamoDB stores the post content and related information. The `/get_posts` endpoint uses the post ID to connect the information from both databases and return the posts.

### 3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

Both posts can get the same ID. This creates a duplicate ID problem. In DynamoDB, saving the second post with the same key may replace the first post. A better solution is to use a UUID to give every post a unique ID.

### 4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

DynamoDB is a NoSQL database. It is useful for storing post content because it can handle flexible data and many requests. In this lab, RDS stores the relationship between users and posts, while DynamoDB stores the post content.

### 5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

Storing passwords as plain text is dangerous because someone who gets access to the database can read the passwords.

Allowing public access to S3 objects is also risky because anyone with the object URL may be able to view the uploaded files.

A safer solution is to hash passwords and limit S3 access to authorized users.

---

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.

---

## Conclusion

In this lab, I learned how to use different AWS database and storage services. I created an EC2 instance, an RDS MySQL database, an Aurora MySQL cluster, a DynamoDB table, and an S3 bucket.

I also learned how these AWS services can work together in a web application. This lab helped me understand the difference between SQL databases, NoSQL databases, and object storage.
