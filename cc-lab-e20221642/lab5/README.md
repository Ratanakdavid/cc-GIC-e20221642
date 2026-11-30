# Cloud Lab 5 Submission: AWS Database Lab

- **Student name:** CHORK RATANAKDAVID
- **Student ID:** e20221642
- **Learner Lab user name:** voclabs/user5619240=CHORK_RATANAKDAVID
- **Date completed:** November 30, 2026


## 1. Security Group Rules
![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running
![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket
![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance
![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status
![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table
![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing
![Application started in the terminal](images/07-app-start.png)

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure
![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post
![Signup and sample post](images/10-signup-post.png)


## Errors and troubleshooting (optional)
During the initial setup, the application returned a "500 Internal Server Error" when attempting to sign up. I resolved this by checking the EC2 backend terminal, identifying that special characters in the database password were breaking the Python connection string, and updating the database passwords to alphanumeric-only strings.

## Questions

**1. Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**
Since there is no Aurora Replica, the reader endpoint routes read requests to the primary (writer) instance. The application still works because the primary instance handles both read and write operations. The reader endpoint just acts as a DNS alias that points to the primary instance in this single-instance setup.

**2. A post is split between the user_post table in RDS and the posts table in DynamoDB. What does each one store, and how does /get_posts join them?**
- The **RDS (`user_post`)** table stores the relational data: the `id` (which is the username + timestamp) and the `username`.
- The **DynamoDB (`posts`)** table stores the flexible content: the `post_id`, `title`, `content`, and optional `media` URL.
The `/get_posts` function joins them in the backend code. It first fetches the list of `id` and `username` from the RDS table, then loops through each `id` to fetch the corresponding post details from the DynamoDB table. Finally, it merges the `username` into the DynamoDB response and returns the combined list.

**3. The post ID is the username followed by the time (%H:%M:%S). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**
The `post_id` is the primary key in DynamoDB. If a user posts twice in the exact same second, or on two different days at the exact same time (since the date is not included in the ID), the IDs will collide. DynamoDB will overwrite the first post with the second one, causing data loss.

**4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**
The lab states that post data can vary from post to post (e.g., some posts have media, others don't). DynamoDB is a NoSQL database that uses a flexible schema, allowing items to have different attributes. A SQL table would require a rigid schema with columns for every possible field, which is less efficient for this use case.

**5. The users table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**
- **Plaintext Passwords:** Storing passwords without hashing is a massive security risk. If the database is breached, attackers immediately have all user credentials in plain text.
- **Public S3 Bucket:** Allowing anyone to read the bucket means any uploaded media is publicly accessible. If a user uploads sensitive private information, anyone with the URL can view or download it.

## Clean up
- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.