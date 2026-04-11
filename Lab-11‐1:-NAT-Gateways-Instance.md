**Part 1 Creating NAT Gateways in AWS**

You will create a NAT Gateway Instance and allow internet access to an Instance in a private subnet.

You can use the VPC, subnets, and instances from last week's lab.

**Architecture:**

<img width="646" height="370" alt="image" src="https://github.com/user-attachments/assets/476adbdd-cfbe-47d8-a053-d396088718cf" />

**Setting up NAT Gateway Instance**
1. One option is to set up an AWS NAT Gateway  - which is similar to the Internet Gateway. 
2. Go to VPC- Create NAT Gateway
    * Make sure it is on the VPC and Public subnet created in Lab 10
    * Also tell it to allocate a Public IP

<img width="724" height="543" alt="image" src="https://github.com/user-attachments/assets/a3efc3cd-60cf-44d2-9024-28c0c43939ed" />

**Updating Private Subnet Routing Table to use NAT Gateway:**

PrivateRouteTable: Add a route to allow the private subnet to connect to the public subnet, the Internet(if you have public subnet with correct settings), and other private subnets.

Select PrivateRouteTable from the list.

Go to Routes tab, click on Edit routes

Specify the following values:

* Destination: 0.0.0.0/0
* Target: Select Instance from the dropdown menu to select the NAT Instance id #

Click on Save routes.

Your Private Subnet Route should now look something like:

<img width="799" height="203" alt="image" src="https://github.com/user-attachments/assets/8eb614ed-3cc6-46e0-8914-4c0812e54a63" />

Now the Instances launched within PrivateSubnet will have access to the Internet through the NAT Instance

**Validate NAT Instance**

1. SSH into your Public Instance from last week

2. Then, from that Public Instance ssh into your Private Instance

3. Your Private Instance should be able to ping 8.8.8.8. 

4. Your Private Instance should be able to "sudo yum install nc" to install netcat from an Internet repo


**Screenshots**

1. Screenshot of your PrivateSubnet RouteTable showing it is using the NAT Instance

<img width="825" height="499" alt="image" src="https://github.com/user-attachments/assets/ee672386-aa6a-45c3-9b8d-62e94a40d91c" />

2. Screenshot of a successful ping of 8.8.8.8 from your Private Instance

<img width="588" height="363" alt="image" src="https://github.com/user-attachments/assets/21a198ec-17df-4e02-9abd-d3a82752d646" />

3. Screenshot of successful nc install on Private Instance (just running nc and getting the error is fine)
 
<img width="865" height="490" alt="image" src="https://github.com/user-attachments/assets/ff46be57-0f70-46d7-a033-ae93f989e805" />

<img width="359" height="66" alt="image" src="https://github.com/user-attachments/assets/5fd144dd-e3a0-4e28-88d0-69f9c319a004" />
