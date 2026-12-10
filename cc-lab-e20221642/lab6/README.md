# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** CHORK RATANAKDAVID
- **Student ID:** e20221642
- **Learner Lab user name:** voclabs/user5619240=CHORK_RATANAKDAVID
- **Bucket name:** my-bucket-954818791388
- **Date completed:** December 10, 2026

## Files sorted by type
![Uploaded file moved into its type folder](01-s3-organized.png)

Which files did you upload, and which folders did the function create?
**Answer:** I uploaded a file named `poster.png`, and the function automatically created a folder named `png/` and moved the file into it.

## CloudWatch logs
![CloudWatch log events](02-cloudwatch-logs.png)

## Function code
My function code is in [lambda_function.py](lambda_function.py).


## Questions

**1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**
1. **Amazon S3:** The user uploads a file (a `PUT` event) to the S3 bucket.
2. **AWS Lambda Trigger:** S3 sends an event notification to AWS Lambda, triggering the `educative-lambda-function`.
3. **AWS Lambda:** The function runs the Python code. It reads the file's extension, uses S3 copy and delete operations to move the file into a new folder named after its extension, and then counts the files in each folder.
4. **Amazon CloudWatch:** The `print()` statement in the code sends the output (e.g., `We have 1 png file(s).`) to CloudWatch Logs, which stores it in a Log Stream.

**2. Why was the trigger limited to PUT events? What would happen with All object create events?**
The function writes to the same S3 bucket that triggers it. An upload is a `PUT` event, but the function's `copy_object` is a `Copy` event. By limiting the trigger to only `PUT`, the function's own copy action does not re-trigger the function. If "All object create events" were used, the function's copy would trigger the function again, causing an infinite loop (and eventually failing or costing a lot of money).

**3. The function uses LabRole. Which two permissions does this role need for the function to work?**
`LabRole` needs:
1. **S3 Permissions:** To `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, and `s3:ListBucket` so the function can move and count files.
2. **CloudWatch Logs Permissions:** To `logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents` so the function can write its output to CloudWatch.

**4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**
AWS Lambda is a **serverless** service, meaning AWS fully manages the underlying servers. You only pay for the **compute time** your code consumes (measured in milliseconds) and the number of requests, rather than paying for idle server time.

## Problems and how I solved them (optional)
During the initial setup, I had to ensure the trigger was set to `PUT` only. If left as "All object create events", the Lambda function's own copy action would trigger an infinite loop. I verified the trigger settings before testing.

## AI note (optional)
An AI tool suggested using a `PUT` trigger instead of `All object create events` to prevent the function from triggering itself in an infinite loop. I checked the lab instructions and confirmed this was the correct approach.

## Clean up
- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.