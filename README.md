## Public Subnet Deployment and Remote Access of a Windows Server on AWS

---

## Objective
To create a custom VPC, configure a public subnet, launch a Windows EC2 instance, and access it using Remote Desktop Protocol (RDP).

---

## Tools Used
- AWS EC2
- AWS VPC
- Remote Desktop (RDP)

---

## Network Configuration
- VPC CIDR: 10.0.0.0/20
- Public Subnet CIDR: 10.0.0.0/21 

---

## Steps to Perform the Task

### Step 1: Login to AWS
Open AWS Management Console and log into your account.

### Step 2: Create VPC
Go to VPC dashboard.  
Click on Create VPC.  
Select VPC only.  
Enter name as vpc-public.  
Enter CIDR block as 10.0.0.0/20.  
Click Create.

### Step 3: Create Public Subnet
Go to Subnets.  
Click Create Subnet.  
Select vpc-subnet.  
Enter subnet name as subnet-3.  
Enter CIDR block as 10.0.0.0/21.  
Click Create.

### Step 4: Enable Public IP
Select the subnet.  
Click Actions and choose Edit subnet settings.  
Enable auto-assign public IPv4 address.  
Save changes.

### Step 5: Create Internet Gateway
Go to Internet Gateways.  
Click Create Internet Gateway.  
Enter name as igw-public1.  
Click Create.

### Step 6: Attach Internet Gateway
Select the Internet Gateway.  
Click Actions and attach it to vpc-public.

### Step 7: Create Route Table
Go to Route Tables.  
Click Create Route Table.  
Enter name as route-01.  
Select vpc-public.  
Click Create.

### Step 8: Add Route
Select the route table.  
Go to Routes and click Edit routes.  
Add destination 0.0.0.0/0.  
Select Internet Gateway as target.  
Save.

### Step 9: Associate Subnet
Go to Subnet Associations.  
Click Edit.  
Select subnet-3.  
Save.

### Step 10: Launch EC2 Instance
Go to EC2 dashboard.  
Click Launch Instance.  
Enter name as web-server-3.

### Step 11: Select OS
Choose Windows Server 2025.

### Step 12: Choose Instance Type
Select t3.micro.

### Step 13: Create Key Pair
Click Create key pair.  
Enter name as key-pair2.  
Download the file.

### Step 14: Configure Network
Select vpc-public.  
Select subnet-3.  
Enable public IP.

### Step 15: Configure Security Group
Allow RDP access on port 3389 from your IP.

### Step 16: Launch Instance
Click Launch Instance.  
Wait until the instance is running.

### Step 17: Get Public IP
Go to Instances.  
Select the instance.  
Copy the public IP address.

### Step 18: Get Password
Click Connect.  
Go to RDP tab.  
Click Get Password.  
Upload key pair file.  
Click Decrypt Password.

### Step 19: Connect using RDP
Open Remote Desktop.  
Enter public IP address.  
Enter username as Administrator.  
Enter password.  
Click Connect.

---

## Video Demonstration
Here is the video demonstration:
[https://youtu.be/cHvSaDsrA6U?si=vEhBgYryvlQU_iKb]

---

## Result
Windows Server is successfully deployed in a public subnet and accessed remotely using RDP.

---

## Key Concepts
- VPC: Private network in AWS  
- Public Subnet: Subnet with internet access  
- Internet Gateway: Provides internet connectivity  
- EC2: Virtual machine  
- RDP: Remote access protocol  

---
