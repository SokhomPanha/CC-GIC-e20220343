# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name:** SOKHOM PANHA
- **Student ID:** e20220343
- **Learner Lab user name:** voclabs/user5623391=SOKHOM_PANHA
- **Bucket name:** `my-bucket-079619430631`
- **Date completed:** December 11, 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **What happens from upload to the CloudWatch log?**  
   I upload a file to Amazon S3. S3 stores the file and sends a PUT event to AWS Lambda. Lambda reads the file extension, copies the file into the matching folder, and deletes the original. It then counts the files in each folder and prints the results to Amazon CloudWatch Logs.

2. **Why did I use PUT events only?**  
   The upload creates a PUT event, and Lambda's copy creates a Copy event. With PUT only, the upload starts the function once and its copy does not start it again. With All object create events, the copy can trigger Lambda again and cause errors or repeated runs.

3. **What permissions does `LabRole` need?**  
   - **Amazon S3 access** to list objects, read the source file, write the copy, and delete the original.
   - **Amazon CloudWatch Logs access** to create log groups and streams and write log messages.

4. **Who runs the code, and what do I pay for?**  
   AWS Lambda runs the code and manages the servers. Lambda charges are based on the number of requests and the time the code runs, with the configured memory affecting the compute cost.

## Problems and how I solved them

My S3 trigger was set to All object create events, and CloudWatch showed `NoSuchKey` errors. I changed the trigger to PUT only and tested again. I also updated the code to use `.get('Contents', [])` so an empty S3 listing would not cause a `KeyError`. After testing, I saw the `png/`, `pdf/`, and `md/` folders in S3 and file-count messages in CloudWatch.

## AI note

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.