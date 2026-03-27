Objective
Learn how to build Public and Private subnets from scratch.
The VPC wizard will not be used. Every component required to build public and private subnets will be created and configured manually.
This will give an in-depth understanding of internal components of VPCs and subnets.
Lab Details
Use the AWS Learner Lab for this lab

This lab walks you through AWS Virtual Private Cloud (VPC) creation from scratch.
In this lab, we will create a VPC without using VPC Wizard. We will create our own public and private subnets. Along with that, we will be configuring Route tables.
Lab Tasks
Log into AWS Management Console.
Create a VPC without using the VPC Wizard.
Create an Internet Gateway.
Create private and public subnets for the VPC.
Create and Configure Route tables.
Basic Understanding before we start building VPC from scratch

When you create an Amazon AWS VPC, you specify a set of IP addresses in the form of a Classless Inter-Domain Routing (CIDR) block (Ex: 10.0.0.0/16).
You can assign a single CIDR block to a VPC. The allowed block size is between a /28 netmask and /16 netmask. In other words, the VPC can contain from 16 to 65,536 IP addresses.
Architecture Diagram
Screen Shot 2021-11-04 at 3.24.06 PM.png

VPC Configuration
Services -> VPC

Create VPC
Click on VPC (under Networking & Content Delivery section) or you can also search for VPC.


Click on Your VPCs from the left menu.




Here you can see the list of all VPC, No need to do anything with the existing and default VPCs, we will create a new VPC for this lab.

Click on Create VPC.

Name tag: testVPC
IPv4 CIDR block: 10.0.0.0/16
IPv6 CIDR block: No need to change this, make sure No IPv6 CIDR Block is checked.
Tenancy: No need to change this, make sure Default is selected.
Now click on Create VPC.

Once VPC is created, click on Your VPCs.


Create Subnet
In this lab, we will create one public subnet and a private subnet in us-east-1a and us-east-1b Availability Zones

For the Public Subnet, click on Subnets from the left menu and click on Create subnet.
VPC: Select testVPC from the list you created earlier.
Subnet name: PublicSubnet
Availability Zone: Select us-east-1a
IPv4 subnet CIDR block: Enter the range 10.0.1.0/24
Click on Create subnet.

For the Private Subnet, click on Subnets from the left menu and click on Create subnet.
VPC: Select testVPC from the list you created earlier.
Subnet name: PrivateSubnet
Availability Zone: Select us-east-1b
IPv4 subnet CIDR block: Enter the range 10.0.2.0/24
Click on Create subnet.

[Links to an external site.](https://zacks.one/aws-vpc-lab/#Create-and-configure-Internet-Gateway)
Create and configure Internet Gateway
Click on Internet Gateways from the left menu and click on Create internet gateway.

Name Tag : IGW.
Click on Create internet gateway.

 

Select the Internet gateway you created from the list
Click on Actions.
Click on Attach to VPC.
Select test which you created from the list and click on Attach internet gateway.

 

[Links to an external site.](https://zacks.one/aws-vpc-lab/#Create-Route-Tables)
Create Route Tables
Go to Route Tables from the left menu and click on Create route table.
Name Tag: PublicRouteTable.
VPC: Select testVPC from the list.

Click on Create.

Repeat the same steps to create a route table for the RDS database tier (Private Subnet).

Name Tag: PrivateRouteTable.
VPC: Select testVPC from the list.

Click on Create.


Associate the public subnet to the public route table.

Click on PublicRouteTable id and go to the Subnet Associations tab.

Click on Edit subnet associations.


Select PublicSubnet from the list.


Click on Save associations.


Associate the private subnet to the private route table.

Click on PrivateRouteTable Id and go to the Subnet Associations tab.
Click on Edit subnet associations.
Select PrivateSubnet from the list.
Click on Save associations

Final look on Route tables

Make sure not to associate any subnets with the Main Route Table.


PublicRouteTable: Add a route to allow Internet traffic to the VPC.

Select PublicRouteTable from the list.
Go to Routes tab, click on Edit routes
Specify the following values:

Destination: 0.0.0.0/0
Target: Select Internet Gateway from the dropdown menu to select IGW.

Click on Save changes.





EC2 Instances
Now that your VPC and Subnets are created, you can test them with some EC2 instances:

Launch 2 Free-Tier EC2 instances
One on Public Subnet
For this instance - make sure to "enable" auto assign Public IP
One on Private Subnet
For this instance - leave auto-assign IP as disabled
Make sure to assign your new VPC and subnets when configuring
SSH into your Public Instance with your private key
Then, use scp to copy your aws ssh key to the Public instance
You should then be able to SSH from the Public Instance to the Private Instance
The Private Instance should be able to ping the Public Instance but not the Internet (Screenshot)
The Public Instance should be able to ping Private Instance and the Internet (Screenshot)
Submission Screenshots

New VPC Details
New Subnet Details
New Routing Table Details
Pings from Private Instance (success to Public, Fail to Internet)
Pings from Public Instance (success to Private, Success to Internet)