# Functional Cloud Deployment Guide
The following are steps to deploy the cloud infrastructure necessary for our PKI solution.

## Task 1: Create a VPC

1. Navigate to your VPC dashboard (You can search for VPC in the search bar)
<img width="614" alt="Screenshot 2024-08-19 at 9 14 24 PM" src="https://github.com/user-attachments/assets/02493c6f-edf1-4ffe-b748-6d6e0c2737ee">

***

2. Click create VPC
<img width="620" alt="Screenshot 2024-08-19 at 9 16 18 PM" src="https://github.com/user-attachments/assets/33ba5574-c585-49d0-ae39-8483a8d22568">
 
***

3. Keeping the ‘VPC and more’ option selected, fill in the name of your cloud environment. 
Choose the ‘1 per AZ’ option in the NAT Gateway field - this will be needed to deploy the PKI solution later.
<img width="493" alt="Screenshot 2024-08-19 at 9 17 03 PM" src="https://github.com/user-attachments/assets/0332cc95-5a7d-41f5-8509-e44bcb60c813">

***

4. Click Create VPC, and wait for workflow to be created. 
<img width="971" alt="Screenshot 2024-08-19 at 9 18 40 PM" src="https://github.com/user-attachments/assets/2f1e3380-f5b2-4269-818f-fb2ce6be04c4">

***

5. Ensure VPC is loaded and you can view this page.
<img width="732" alt="Screenshot 2024-08-19 at 9 19 01 PM" src="https://github.com/user-attachments/assets/36395979-3649-427d-8afb-5258a2f4cb32">


***

## Task 2: Create EC2 Launch Template

1. Go to the EC2 launch template dashboard
<img width="732" alt="Screenshot 2024-08-19 at 9 19 46 PM" src="https://github.com/user-attachments/assets/88b708ef-62b9-4001-b368-7f93ef9fd17c">

***

2. Select a name for your auto scaling group
<img width="493" alt="Screenshot 2024-08-19 at 9 22 12 PM" src="https://github.com/user-attachments/assets/93ea153b-8877-4649-9ae0-46529446846a">


***

3. Select ubuntu for your AMI
<img width="491" alt="Screenshot 2024-08-19 at 9 22 35 PM" src="https://github.com/user-attachments/assets/884ac24a-ecf3-418f-8b5f-98d26b2d4db1">

***

4. Set instance type and key pair (use a pre-existing key if you have one)
<img width="828" alt="Screenshot 2024-08-19 at 9 23 02 PM" src="https://github.com/user-attachments/assets/0b997623-8631-4699-be08-8a5f85d25df5">

***

5. Don’t include a subnet in the launch template.
<img width="765" alt="Screenshot 2024-08-19 at 9 23 32 PM" src="https://github.com/user-attachments/assets/27d2d715-f0c8-45ce-8b9b-7e7d1f0dd6b0">

***

6.  Click on advanced network configuration. Enable auto-assign public IP. Enable delete on termination. Select the default security group.
<img width="593" alt="Screenshot 2024-08-19 at 9 24 03 PM" src="https://github.com/user-attachments/assets/cd4ac074-0e9e-4aae-bc39-1f1ee0df1cc8">

***

## Task 3: Create Auto Scaling Group with EC2 Instances

1. Navigate to the Auto Scaling group dashboard
<img width="599" alt="Screenshot 2024-08-19 at 9 24 19 PM" src="https://github.com/user-attachments/assets/1fb84c70-e3ac-451f-b42d-e79d7cded0a9">

***

2. Press create auto scaling group, fill in a name, and select the template you just created
<img width="800" alt="Screenshot 2024-08-19 at 9 24 41 PM" src="https://github.com/user-attachments/assets/59231a86-2804-4f09-99c9-de4c14a0576d">

***

3. Select Next and, in the network tab, choose your VPC and add both of the two public subnets within your VPC. They will both be in two different availability zones.
<img width="793" alt="Screenshot 2024-08-19 at 9 25 04 PM" src="https://github.com/user-attachments/assets/66b7c9a4-c109-4156-830e-0efc008d2599">

***

4. Press Next and keep all the defaults.
<img width="801" alt="Screenshot 2024-08-19 at 9 25 21 PM" src="https://github.com/user-attachments/assets/96952bed-1e76-4846-a622-ffabc8331d0e">

***

5. For our organization, we will be using two servers. Adjust the desired capacity according to the needs of your organization. Make sure you adjust the max desired capacity to the needs of your organization as well. In our case we will be using two servers maximum. Keep the rest of the defaults on this page. 
<img width="606" alt="Screenshot 2024-08-19 at 9 25 40 PM" src="https://github.com/user-attachments/assets/06f4cf89-34d9-4150-96cb-4a6aed7bbcbc">

***

6. Keep the defaults on the rest of the pages, and scroll down on the last page to create your auto scaling group.

<img width="606" alt="Screenshot 2024-08-19 at 9 26 05 PM" src="https://github.com/user-attachments/assets/aa369d08-09de-497d-9336-43dc7d2b91ba">

***

7. Verify your auto scaling group has been created on the next page. When the instances are created, the instances field in this page will show the number of instances that have been created.
<img width="611" alt="Screenshot 2024-08-19 at 9 26 28 PM" src="https://github.com/user-attachments/assets/233b08f6-51cb-484d-8eff-ccc00610f841">

***

8. Navigate to the ec2 instances dashboard and name the new instances according to your needs. This will help you keep track of them later. If following our two-server model, name them according to the availability zone they are on.
<img width="985" alt="Screenshot 2024-08-19 at 9 27 52 PM" src="https://github.com/user-attachments/assets/c95ae86f-f02f-4de9-999b-a2013ed96849">

## Task 4: Set up Security Groups
1. Navigate to the security group dashboard
<img width="924" alt="Screenshot 2024-08-19 at 9 28 38 PM" src="https://github.com/user-attachments/assets/67f304fe-1191-4204-a2ab-021b7ae88459">

***


2. Click create security group, and configure a security group for your EC2 servers. Configure it according to the following screenshots:
<img width="788" alt="Screenshot 2024-08-19 at 9 28 56 PM" src="https://github.com/user-attachments/assets/4e9a6180-a56f-45cd-bef6-6fa82c9d983f">
<img width="929" alt="Screenshot 2024-08-19 at 9 29 15 PM" src="https://github.com/user-attachments/assets/706666bd-d663-49be-b41c-1b67abe5b478">


***

3. Repeat this process for your NAT gateway
<img width="926" alt="Screenshot 2024-08-19 at 9 29 40 PM" src="https://github.com/user-attachments/assets/610536ca-0910-4697-baa2-ce752a4ffdf2">
<img width="929" alt="Screenshot 2024-08-19 at 9 29 53 PM" src="https://github.com/user-attachments/assets/b1abb4d7-c7ea-4518-b559-e1f2f701c0bb">

***

4. Check to ensure you have two security groups for the NAT and EC2 servers
<img width="590" alt="Screenshot 2024-08-19 at 9 30 33 PM" src="https://github.com/user-attachments/assets/303eac83-eb6e-443a-b64f-2b3ae2d3cf1b">

***

5. Navigate back to your auto scaling group and set it to the security group you made for EC2
<img width="582" alt="Screenshot 2024-08-19 at 9 30 58 PM" src="https://github.com/user-attachments/assets/272890dc-0b77-417d-8bf5-118a5c451005">

***

6. Navigate to the NAT dashboard, and repeat this process for the NAT gateways to attach the security group.
<img width="1179" alt="Screenshot 2024-08-19 at 9 31 25 PM" src="https://github.com/user-attachments/assets/23b6b810-3449-42f0-966f-1180b13bc95d">

***

## Review
At the end of this process, you should be able to open up the resource map within the dashboard for your VPC and see something similar to this:
<img width="1178" alt="Screenshot 2024-08-19 at 9 31 56 PM" src="https://github.com/user-attachments/assets/de13ad84-4e5c-4dcf-8c8a-9ab265745e4d">
