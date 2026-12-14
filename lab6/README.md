# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** voclabs/user5623376=THOUNG_SOKET
- **Bucket name:** my-bucket-230410694256
- **Date completed:** December 14, 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded one image named `test.png` to my S3 bucket. After uploading, the Lambda function automatically moved the image into the `png/` folder. I opened the folder and saw my file inside it.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

I checked CloudWatch Logs after uploading the image. The log showed `We have 1 png file(s).` This means the Lambda function worked and counted my uploaded image.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

**1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**

First, I uploaded `test.png` to my Amazon S3 bucket. S3 sent a PUT event to AWS Lambda. Lambda ran my Python code and copied the image into the `png/` folder. After that, it deleted the original file and counted the files in the folder. Finally, Lambda printed the result to Amazon CloudWatch Logs.

**2. Why was the trigger limited to PUT events? What would happen with All object create events?**

I used PUT events because the function also copies files inside the same S3 bucket. If I used All object create events, the copied file could trigger Lambda again. This might cause the function to run many times or create a loop.

**3. The function uses LabRole. Which two permissions does this role need for the function to work?**

The LabRole needs permission to read, copy, list, and delete objects in Amazon S3. It also needs permission to write logs to Amazon CloudWatch Logs.

**4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**

AWS Lambda runs my code automatically. I don't need to manage a server. Normally, I pay based on the number of requests and the computing resources used while the function runs.

## Problems and how I solved them (optional)

I did not have a major problem in this lab. After uploading my test image, I checked the S3 folder and CloudWatch Logs to confirm that the function worked.

## AI note (optional)

An AI tool suggested uploading a PNG image to test the Lambda function. I checked the result in Amazon S3 and CloudWatch Logs. Both showed that my image was processed successfully.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
