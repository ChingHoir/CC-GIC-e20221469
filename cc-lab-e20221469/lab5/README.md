# Cloud Lab 5 Submission — AWS Database Lab

Lab instructions: [Cloud Lab 5 — AWS Database Lab](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab5/lab5-instruction.md)

- **Student name:** Huy Chanchhinghoir
- **Student ID:** e20221469
- **Learner Lab user name:** TODO
- **Date completed:** TODO

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

The `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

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

The application running in the browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

TODO: add any real error, its screenshot and what fixed it, or delete this section.

---

## Questions

### 1. Which instance answers the reader endpoint, and why does the application still work?

The **writer (primary) instance** answers it. The cluster has only one instance, and when an Aurora cluster has no replicas, its reader endpoint connects to the primary instance. The primary can serve reads as well as writes, so the `SELECT` in `/login` works, and it sees the users that `/signup` inserted.

The separate reader endpoint gives no read scaling or failover benefit yet. If an Aurora Replica were added, new connections to the reader endpoint would go to the replica without any change to the code. Logins could then be affected by a small replication lag.

### 2. What do `user_post` and `posts` each store, and how does `/get_posts` join them?

- **`user_post` (RDS for MySQL)** stores the post `id` and the `username` of its author.
- **`posts` (DynamoDB)** stores `post_id`, `title`, `content` and, only if a file was attached, `media`. `media` is the URL of the file; the file itself is in S3.

The same value is stored as `id` in RDS and `post_id` in DynamoDB. The join happens in the Python code, not in a database. `/get_posts` selects every row from `user_post`, calls `get_item` on DynamoDB with each `id`, adds the `username` to the returned item, and returns the combined list. This makes one DynamoDB request per post, so it gets slower as the number of posts grows.

No transaction covers both databases. If the RDS insert succeeds but the DynamoDB write fails, a `user_post` row is left without a matching item. `/get_posts` then returns an error for the whole list, not only for that post.

### 3. What happens with two posts in the same second, or on two days at the same time?

Both cases produce **the same ID**, because it contains the username and the time but not the date. For example, a post by `dara` at 10:15:30 always gets the ID `dara10:15:30`.

`id` is the primary key of `user_post`, so MySQL rejects the second insert with a duplicate-key error. This insert runs before the S3 upload and the DynamoDB write, so neither of them happens. The API returns status 500 with `Error creating Post`. The first post is unchanged and the second is not saved. Without the RDS primary key check, DynamoDB's `put_item` would replace the first post.

A UUID would be a safer ID. Adding the date and microseconds would also make collisions much less likely.

### 4. Why does the post content go into DynamoDB?

According to the lab's design, the data can vary from post to post, and some fields may be missing. For example, `media` is optional. DynamoDB requires only the key, `post_id`, in every item. The other attributes can differ, so a post without a file simply has no `media` attribute, and new attributes can be added without changing a table schema.

The user data and the link between users and posts always have the same fields, so they fit the fixed columns of SQL tables. A SQL table could also store posts by using nullable columns, but DynamoDB suits this flexible structure and looks posts up directly by `post_id`.

### 5. Name one risk of plain-text passwords and one risk of public S3 objects.

- **Plain-text passwords:** anyone who can read the `users` table gets every password and can try it on other sites where the user reused it. This application makes the risk worse because its `/all` endpoint returns every user row, including passwords, without a login, and port 8000 is open to the internet. Passwords should be stored as salted hashes using an algorithm such as Argon2 or bcrypt, and `/all` should be removed.
- **Public S3 objects:** anyone who has or guesses an object's URL can download the file without logging in, so private media can be exposed. The policy does not allow listing the bucket, but the object keys are partly predictable because they contain the username, time and file name. Keeping the bucket private and using short-lived presigned URLs would be safer.

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.
