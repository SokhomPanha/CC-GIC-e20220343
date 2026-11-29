# Cloud Lab 4 Submission — Amazon VPC


- **Student name:** Sokhom Panha
- **Student ID:** e20220343
- **Learner Lab user name:** voclabs/user5623391=SOKHOM_PANHA
- **Date completed:** 30 November 2026

---

## VPC and internet gateway

![lab4-vpc](images/01-vpc.png)

![Internet gateway attached](images/02-internet-gateway.png)

## Public subnet

![Public subnet](images/03-public-subnet.png)

![Public route table](images/04-public-route-table.png)

![EC2 instance in the public subnet](images/05-ec2-public.png)

![Internet test from the public subnet](images/06-test-public.png)

## Private subnet

![Private subnet](images/07-private-subnet.png)

![NAT gateway](images/08-nat-gateway.png)

![Private route table](images/09-private-route-table.png)

![EC2 instance in the private subnet](images/10-ec2-private.png)

![Internet test from the private subnet](images/11-test-private.png)

---


## Questions

1. **How many IP addresses are in each block, and why do the subnets not overlap?**

   The VPC block `10.0.0.0/24` contains **256 addresses**. Each `/25` subnet contains **128 addresses**, of which **123 are usable** because AWS reserves five per subnet. The public subnet covers `10.0.0.0` through `10.0.0.127`, and the private subnet covers `10.0.0.128` through `10.0.0.255`. The two ranges share no addresses.

2. **What makes one subnet public and the other private?**

   The public subnet has a default route (`0.0.0.0/0`) directly to the internet gateway. The private subnet has a default route to the NAT gateway. An EC2 instance in the public subnet also needs a public IPv4 address to reach the internet directly over IPv4.

3. **Why is the NAT gateway placed in the public subnet?**

   The public subnet has a route to the internet gateway. The NAT gateway uses that route and its Elastic IP to send outbound traffic from the private instance to the internet.

4. **Can someone on the internet connect to `lab4-ec2-02`? Can it download updates?**

   An internet user cannot initiate a connection to `lab4-ec2-02` in this setup. The instance has no public IP, and the NAT gateway allows replies to connections initiated from inside the VPC. The instance can download updates because it starts the outbound connection through the NAT gateway. My Systems Manager update command returned **Success** on the private instance.

5. **Why did the instances need `LabInstanceProfile`?**

   `LabInstanceProfile` gave each instance the permissions of `LabRole`. The Systems Manager Agent used those permissions to register with Systems Manager, receive commands, and report the results. This let me run the update without opening an inbound SSH port.

## Problems and how I solved them

The EC2 launch menu showed Amazon Linux 2023, while the lab instructions specified Amazon Linux 2. I used Amazon Linux 2023 on both instances and ran `sudo dnf upgrade -y --refresh` through Systems Manager. Both commands returned **Success**.

## AI note

An AI tool suggested using `sudo dnf upgrade -y --refresh` for Amazon Linux 2023. I checked the AMI name in the EC2 instance details and verified that Systems Manager showed **Success** for both instances.

## Clean up


- [x] Both EC2 instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] `lab4-vpc` deleted.