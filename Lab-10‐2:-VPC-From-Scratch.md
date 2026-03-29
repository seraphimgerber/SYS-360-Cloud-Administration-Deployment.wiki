Objective
1. Learn how to build Public and Private subnets from scratch.
1. The VPC wizard will not be used. Every component required to build public and private subnets will be created and configured manually.
1. This will give an in-depth understanding of internal components of VPCs and subnets.
---
Lab Details
**Use the AWS Learner Lab for this lab**
1. This lab walks you through AWS Virtual Private Cloud (VPC) creation from scratch.
1. In this lab, we will create a VPC without using VPC Wizard. We will create our own public and private subnets. Along with that, we will be configuring Route tables.
---
Lab Tasks
1. Log into AWS Management Console.
1. Create a VPC without using the VPC Wizard.
1. Create an Internet Gateway.
1. Create private and public subnets for the VPC.
1. Create and Configure Route tables.
Basic Understanding before we start building VPC from scratch
1. When you create an Amazon AWS VPC, you specify a set of IP addresses in the form of a Classless Inter-Domain Routing (CIDR) block (Ex: 10.0.0.0/16).
1. You can assign a single CIDR block to a VPC. The allowed block size is between a /28 netmask and /16 netmask. In other words, the VPC can contain from 16 to 65,536 IP addresses.
---
VPC Configuration
**Services -> VPC**
---
* Create VPC
* Click on VPC (under Networking & Content Delivery section) or you can also search for VPC.
* Click on Your VPCs from the left menu.
* Here you can see the list of all VPC, No need to do anything with the existing and default VPCs, we will create a new VPC for this lab.
* Click on Create VPC.
    * Name tag: testVPC
    * IPv4 CIDR block: 10.0.0.0/16
    * IPv6 CIDR block: No need to change this, make sure No IPv6 CIDR Block is checked.
    * Tenancy: No need to change this, make sure Default is selected.
* Now click on Create VPC.
* Once VPC is created, click on Your VPCs.
---
Create Subnet
In this lab, we will create one public subnet and a private subnet in us-east-1a and us-east-1b Availability Zones

1. For the Public Subnet, click on Subnets from the left menu and click on Create subnet.
    * VPC: Select testVPC from the list you created earlier.
    * Subnet name: PublicSubnet
    * Availability Zone: Select us-east-1a
    * IPv4 subnet CIDR block: Enter the range 10.0.1.0/24
1. Click on Create subnet.
1. For the Private Subnet, click on Subnets from the left menu and click on Create subnet.
    * VPC: Select testVPC from the list you created earlier.
    * Subnet name: PrivateSubnet
    * Availability Zone: Select us-east-1b
    * IPv4 subnet CIDR block: Enter the range 10.0.2.0/24
1. Click on Create subnet.
1. Create and configure Internet Gateway
1. Click on Internet Gateways from the left menu and click on Create internet gateway.
    * Name Tag : IGW.
1. Click on Create internet gateway.
1. Select the Internet gateway you created from the list
    * Click on Actions.
    * Click on Attach to VPC.
    * Select test which you created from the list and click on Attach internet gateway.
1. Create Route Tables
1. Go to Route Tables from the left menu and click on Create route table.
    * Name Tag: PublicRouteTable.
    * VPC: Select testVPC from the list.
1. Click on Create.

Repeat the same steps to create a route table for the RDS database tier (Private Subnet).
    * Name Tag: PrivateRouteTable.
    * VPC: Select testVPC from the list.

1. Click on Create.

**Associate the public subnet to the public route table.**

Click on PublicRouteTable id and go to the Subnet Associations tab.

Click on Edit subnet associations.

Select PublicSubnet from the list.

Click on Save associations.

**Associate the private subnet to the private route table.**

Click on PrivateRouteTable Id and go to the Subnet Associations tab.
Click on Edit subnet associations.
Select PrivateSubnet from the list.
Click on Save associations

Final look on Route tables

Make sure not to associate any subnets with the Main Route Table.
---
PublicRouteTable: Add a route to allow Internet traffic to the VPC.

* Select PublicRouteTable from the list.
* Go to Routes tab, click on Edit routes
Specify the following values:

* Destination: 0.0.0.0/0
* Target: Select Internet Gateway from the dropdown menu to select IGW.

Click on Save changes.


EC2 Instances
Now that your VPC and Subnets are created, you can test them with some EC2 instances:

1. Launch 2 Free-Tier EC2 instances
    * One on Public Subnet
        * For this instance - make sure to "enable" auto assign Public IP
    * One on Private Subnet
        * For this instance - leave auto-assign IP as disabled
    * Make sure to assign your new VPC and subnets when configuring
1. SSH into your Public Instance with your private key
    * Then, use scp to copy your aws ssh key to the Public instance
    * You should then be able to SSH from the Public Instance to the Private Instance
1. The Private Instance should be able to ping the Public Instance but not the Internet **(Screenshot)**

<img width="612" height="290" alt="{32AC3D38-B433-4D4E-9669-B500799FC464}" src="https://github.com/user-attachments/assets/d604a74c-ca11-470a-904d-030698be74f4" />

1. The Public Instance should be able to ping Private Instance and the Internet **(Screenshot)**

<img width="742" height="570" alt="{46E44E65-606F-4A82-A7D6-B96883FA40E2}" src="https://github.com/user-attachments/assets/d2a58009-1cc5-4d3d-9b5f-4d54ae99a54a" />


**Submission Screenshots**

**1. New VPC Details**

<img width="1037" height="758" alt="{350D31C2-818E-4A47-9C4D-8CB408A64A57}" src="https://github.com/user-attachments/assets/c585847d-ef38-48d5-b62e-2808b4462a25" />

**2. New Subnet Details**

<img width="1229" height="406" alt="{A0575AFC-6486-4F71-8902-6A798DC49FD4}" src="https://github.com/user-attachments/assets/8b904c30-9caf-44ef-9305-4ca2fa8a658e" />

<img width="1051" height="580" alt="{6C8A5A6A-3D08-43E4-9346-4B402F282459}" src="https://github.com/user-attachments/assets/6313b8f1-6e71-462a-80b0-5e24f5900c5a" />

<img width="1037" height="606" alt="{E9252A94-892F-4A89-91DA-CCE4F3DE13FE}" src="https://github.com/user-attachments/assets/bd84aaf5-1c42-4ee9-bb47-0e61d122a5e3" />

**3. New Routing Table Details**

<img width="1039" height="361" alt="{F0B34770-A30C-4030-B799-B9A0908CCC9E}" src="https://github.com/user-attachments/assets/32949adc-4304-43e2-ad94-ee990079aaa2" />

<img width="1039" height="473" alt="{CBE9740E-5D5B-4770-90E5-C12E9834664B}" src="https://github.com/user-attachments/assets/1ac83810-5cd2-40b1-a133-75a4f2ae2c44" />

<img width="1037" height="500" alt="{F14154B3-C6B0-4A58-B054-DC7C9C5D2BB4}" src="https://github.com/user-attachments/assets/c3b31dfb-6023-4e7f-b3b7-b4a512138495" />

**4. Pings from Private Instance (success to Public, Fail to Internet)**

<img width="612" height="290" alt="{32AC3D38-B433-4D4E-9669-B500799FC464}" src="https://github.com/user-attachments/assets/0934604c-026b-4cc1-9820-aa58fffd2520" />


**5. Pings from Public Instance (success to Private, Success to Internet)**

<img width="742" height="570" alt="{46E44E65-606F-4A82-A7D6-B96883FA40E2}" src="https://github.com/user-attachments/assets/d2a58009-1cc5-4d3d-9b5f-4d54ae99a54a" />
