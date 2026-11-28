# Cloud Lab 3 Submission — AWS Storage Options

Copy this template to `cc-lab-YOUR_ID/lab3/README.md` in your own repository. Follow [the instructions](lab3-instruction.md). Put your screenshots in `lab3/images/` with the file names below.

- **Student name:* Sokhom Panha*
- **Student ID:* e20220343*
- **Learner Lab user name:* voclabs/user5623391=SOKHOM_PANHA*
- **Date completed:* Nov 28, 2026*

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. **Why did the S3 website return 403 Forbidden?**

   Enabling static website hosting created the endpoint, but anonymous visitors still needed permission to read the files. The bucket policy granted public `s3:GetObject` access, so the endpoint could serve `index.html` to visitors.

2. **What would happen to a file on `instance-1`’s root volume?**

   The file would be lost when `instance-1` was terminated because the root volume had **Delete on termination** enabled by default. `Backup Volume` was a separate EBS volume, so its data stayed intact when I moved it to `instance-2`.

3. **Why did you run `mkfs` only on `instance-1`?**

   I ran `mkfs` on `instance-1` to create an `ext4` filesystem on the new volume. On `instance-2`, I mounted the existing filesystem so I could read `testfile.txt`. Running `mkfs` again would have erased the file.

4. **Why could both instances use EFS at the same time?**

   EFS is a shared file system that lets multiple instances access the same files at the same time over NFS. The `gp3` EBS volume used in this lab attaches to one instance at a time. We placed each EFS client in an Availability Zone with a mount target so it could connect through that zone’s private NFS endpoint. The instance and mount target can be in different subnets within the same Availability Zone if they have network connectivity.

5. **Which storage service fits each need?**

   | Need | Service | Reason |
   | --- | --- | --- |
   | (a) A website’s images | **S3** | It stores images as objects that a website can serve by URL. |
   | (b) A database server’s disk | **EBS** | It provides persistent block storage that the server can use as a disk. |
   | (c) A folder shared by several web servers | **EFS** | Multiple servers can mount the same file system and access the same folder at the same time. |

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [ ] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [ ] `clab-efs` and **Backup Volume** deleted.
- [ ] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [ ] S3 bucket emptied and deleted.
