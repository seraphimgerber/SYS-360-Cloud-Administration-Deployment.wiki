Part 1 Creating NAT Gateways in AWS
You will create a NAT Gateway Instance and allow internet access to an Instance in a private subnet.

You can use the VPC, subnets, and instances from last week's lab.

Architecture:

Screen Shot 2021-11-08 at 11.22.35 AM.png


Setting up NAT Gateway Instance
One option is to set up an AWS NAT Gateway  - which is similar to the Internet Gateway. 
Go to VPC- Create NAT Gateway
Make sure it is on the VPC and Public subnet created in Lab 10
Also tell it to allocate a Public IP

Updating Private Subnet Routing Table to use NAT Gateway:

PrivateRouteTable: Add a route to allow the private subnet to connect to the public subnet, the Internet(if you have public subnet with correct settings), and other private subnets.
Select PrivateRouteTable from the list.
Go to Routes tab, click on Edit routes

Specify the following values:

Destination: 0.0.0.0/0
Target: Select Instance from the dropdown menu to select the NAT Instance id #
Click on Save routes.
Your Private Subnet Route should now look something like:

Now the Instances launched within PrivateSubnet will have access to the Internet through the NAT Instance

Validate NAT Instance

1. SSH into your Public Instance from last week

2. Then, from that Public Instance ssh into your Private Instance

3. Your Private Instance should be able to ping 8.8.8.8. 

4. Your Private Instance should be able to "sudo yum install nc" to install netcat from an Internet repo


Screenshots

Screenshot of your PrivateSubnet RouteTable showing it is using the NAT Instance
Screenshot of a successful ping of 8.8.8.8 from your Private Instance
Screenshot of successful nc install on Private Instance (just running nc and getting the error is fine)
 
