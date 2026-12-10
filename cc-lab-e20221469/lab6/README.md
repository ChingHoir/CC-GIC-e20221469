# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Lab instructions: [Cloud Lab 6 — Processing Amazon S3 Events Using AWS Lambda](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab6/lab6-instruction.md)

- **Student name:** Huy Chanchhinghoir
- **Student ID:** e20221469
- **Learner Lab user name:** voclabs/user5619305=HUY_CHANCHHINGHOIR
- **Bucket name:** my-bucket-831152729689
- **Date completed:** 2026-12-10

---

## Files sorted by type

The root of the bucket `my-bucket-831152729689`: only the four type folders `jpg/`, `pdf/`, `png/` and `txt/` are left, because every uploaded file was moved out of the root.

![Type folders at the root of the bucket](images/00-s3-type-folders.png)

The same bucket opened on the `png/` folder: the two uploaded `.png` files, `logo.png` and `photo.png`, were moved there by the function.

![Uploaded file moved into its type folder](images/01-s3-organized.png)

**Which files did you upload, and which folders did the function create?**

I uploaded five files, each with a name without spaces, to the root of the bucket. The function created four folders, one per file type:

| File uploaded | Folder created by the function | Final key |
| --- | --- | --- |
| `logo.png` | `png/` | `png/logo.png` |
| `photo.png` | `png/` | `png/photo.png` |
| one `.jpg` file | `jpg/` | `jpg/<file name>.jpg` |
| one `.pdf` file | `pdf/` | `pdf/<file name>.pdf` |
| one `.txt` file | `txt/` | `txt/<file name>.txt` |

After each upload the original object at the root of the bucket was deleted, so only the type folders are left.

## CloudWatch logs

The log events in the log group `/aws/lambda/educative-lambda-function`. The invocation started at `2026-12-10T07:25:26Z` (14:25 local time) printed one line per folder: `We have 1 jpg file(s).`, `We have 1 pdf file(s).`, `We have 2 png file(s).` and `We have 1 txt file(s).`, between the `START` and `END` lines Lambda adds.

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

### 1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

1. **Amazon S3:** the console sends the file to the bucket with a `PutObject` request, and S3 stores it at the root of the bucket, for example `photo.png`.
2. **Amazon S3 event notification:** the object was created by a PUT, so S3 emits an `s3:ObjectCreated:Put` event. The trigger listens for that event type, so S3 sends the event to Lambda. S3 is allowed to do this by the function's resource-based policy, which the console added when I created the trigger.
3. **AWS Lambda:** Lambda invokes `educative-lambda-function` asynchronously. It starts an execution environment (or reuses a warm one) and gives the function temporary credentials for its execution role, **`LabRole`** (**AWS IAM**).
4. **The function code:** `lambda_handler` reads the bucket name and the key from `event['Records'][0]`, takes the extension (`png`), and builds the new key `png/photo.png`.
5. **Amazon S3 again:** the function calls `copy_object` to copy the file to `png/photo.png`, then `delete_object` to remove the original. S3 has no "move", so it is copy then delete. Then it calls `list_objects_v2` to list the bucket and once more for each folder to count its files.
6. **Amazon CloudWatch Logs:** the function prints one line per folder, for example `We have 1 png file(s).` Lambda captures everything the function writes to standard output and sends it to the log group `/aws/lambda/educative-lambda-function`, in a log stream for that execution environment. The lines appear in the console a few seconds later, together with the `START`, `END` and `REPORT` lines (duration, billed duration and memory used).

### 2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

The function writes to the **same bucket** that triggers it. My upload is a **PUT** (`s3:ObjectCreated:Put`), but the function's own `copy_object` creates a new object with a **Copy** event (`s3:ObjectCreated:Copy`). Because the trigger listens only to PUT, the copy does not start the function again, and each upload runs the function exactly once. The `delete_object` call emits an `ObjectRemoved` event, which the trigger does not listen to either.

With **All object create events**, the copy to `png/photo.png` would start a second invocation for the key `png/photo.png`. That run computes the same key `png/photo.png` and tries to copy the object onto itself without changing anything, which S3 rejects with an `InvalidRequest` error. The invocation is asynchronous, so Lambda retries it (by default twice more), and each attempt fails and adds error lines to the logs. With code that writes a new key every time, for example `png/png/photo.png`, every copy would trigger another copy: an endless recursive loop that keeps invoking the function and creating objects, and costs money until it is stopped. That is why the console asks us to acknowledge **Recursive invocation**. A safer design writes the output to a different bucket or limits the trigger with a prefix.

### 3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

1. **Amazon S3 access to the bucket:** read the uploaded object and write the copy (`s3:GetObject`, `s3:PutObject`), delete the original (`s3:DeleteObject`), and list the bucket to count the files (`s3:ListBucket`).
2. **Writing to Amazon CloudWatch Logs:** create the log group and log stream and put the log events (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`). Without it the function still runs but the `print` output is lost.

The role must also trust the Lambda service (`lambda.amazonaws.com`) so that Lambda can assume it. The permission for S3 to **invoke** the function is not part of `LabRole`: it is in the function's resource-based policy, added when the trigger was created.

### 4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

**AWS runs it.** Lambda is serverless: AWS provides and manages the servers, the operating system, the Python runtime, patching and scaling. Lambda starts an execution environment when an event arrives, runs the handler, and may keep the environment warm for later events or remove it. If many files were uploaded at once, Lambda would run several copies in parallel without any work from me.

I pay only for what is used, not for idle servers:

- **Requests:** a small fee per invocation.
- **Duration:** the run time, billed per millisecond, multiplied by the memory configured for the function (GB-seconds).

Nothing is charged while no file is uploaded. The other services are billed separately: S3 for storage and requests (each `copy_object`, `delete_object` and `list_objects_v2` is a request) and CloudWatch Logs for the log data stored. In the Learner Lab these costs come out of the lab credit, and they are very small for a few test uploads.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
