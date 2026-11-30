# Cloud Lab 5 Submission — AWS Database Lab


- **Student name:** Sokhom Panha
- **Student ID:** e20220343
- **Learner Lab user name:** voclabs/user5623391=SOKHOM_PANHA
- **Date completed:** Dec 1, 2026

Make sure resource names, statuses and endpoints are readable in every screenshot. Never show your database passwords or the AWS access key, secret key or session token.

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

Screenshots of any error messages you met, and what you did about them.

---

## Questions

1. **Which instance answers the Aurora reader endpoint?**

   My Aurora cluster has no Aurora Replica, so the reader endpoint connects to the primary writer instance. Signup writes the user record to that instance, and login can read the same record after signup completes. [AWS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html)

2. **What does each table store, and how does `/get_posts` join them?**

   The RDS `user_post` table stores the post ID (`id`) and author (`username`). The DynamoDB `posts` table stores the matching `post_id`, title, content, and optional S3 media URL. `/get_posts` reads the rows from RDS, looks up each matching DynamoDB item by `post_id`, and adds the username to the result.

3. **What happens if the same user publishes two posts at the same time?**

   In the original exercise, the post ID combines the username and time (`%H:%M:%S`). Two posts by the same user in one second get the same ID. This can also happen on different days at the same time because the ID contains no date. RDS rejects the second insert because `id` is the primary key. The modified backend adds a random suffix to reduce collisions.

4. **Why does the lab store post content in DynamoDB?**

   DynamoDB lets posts have different attributes. A text-only post can store its title and content, while a post with an attachment can also store a `media` URL. RDS stores the relationship between the post and its author.

5. **What are the risks of plaintext passwords and public S3 objects?**

   - **Plaintext passwords** — Anyone who gains access to the `users` table can read the passwords and try them on other services where users reused them.
   - **Public S3 objects** — Anyone with an object URL can download the file without signing in, including private files uploaded by mistake.

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.