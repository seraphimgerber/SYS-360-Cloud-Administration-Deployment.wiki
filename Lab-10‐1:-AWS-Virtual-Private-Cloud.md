## Step 1: Create a New Non-Default VPC
**Use the AWS Learner Lab for this Lab**

In this step, you'll use the Amazon VPC service in the Amazon VPC console to create a VPC. We will set up the following:

* Create a VPC with a /16 IPv4 CIDR block (a network with 65,536 private IP addresses).
* Attach an internet gateway to the VPC.
* Create a size /24 IPv4 subnet (a range of 256 private IP addresses) in the VPC.
* A custom route table, and associates it with your subnet, so that traffic can flow between the subnet and the internet gateway.

**To create a VPC using the Your VPC menu**

1. Open the Amazon VPC console from Services in the AWS Console
1. In the navigation bar, on the top-right, take note of the [AWS Region](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) in which you'll be creating the VPC. Ensure that you continue working in the same Region for the rest of this exercise, as you cannot launch an instance into your VPC from a different Region.
1. In the navigation pane, choose VPC dashboard. From the dashboard, choose Create VPC
1. Choose VPC and More
1. On the configuration page
    1. enter a name tag for your VPC in the Auto-Generate field;
    1. Select 1 Availability Zone
    1. Select 1 Public Subnet
    1. Select 0 Private subnets
    1. Customize the CIDR block to be a /24 (and can change second or third octet if you want
    1. leave defaults for everything else
    1. Click Create VPC
1. A status window shows the work in progress. When the work completes, choose View VPC
1. **Submit Screenshot of your new VPC**

<img width="1031" height="261" alt="{768A33F4-8C52-46A5-B9E3-935D147B5821}" src="https://github.com/user-attachments/assets/1c7e48ca-f96e-4225-961f-ee51abb9ad53" />

## Step 2. View information about your VPC
After you've created the VPC, you can view information about the subnet, the internet gateway, and the route tables. The VPC that you created has two route tables — a main route table that all VPCs have by default, and a custom route table that was created by the wizard. The custom route table is associated with your subnet, which means that the routes in that table determine how the traffic for the subnet flows. If you add a new subnet to your VPC, it uses the main route table by default.

**To view information about your VPC**

1. Open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/)
1. In the navigation pane, choose Your VPCs. Take note of the name and the ID of the VPC that you created (look in the Name and VPC ID columns). You will use this information to identify the components that are associated with your VPC.
1. In the navigation pane, choose Subnets. The console displays the subnet that was created when you created your VPC. You can identify the subnet by its name in Name column, or you can use the VPC information that you obtained in the previous step and look in the VPC column.
    * **Submit Screenshot**

<img width="1253" height="399" alt="{FE60D3BF-3133-429E-8472-E2BDB85117AF}" src="https://github.com/user-attachments/assets/11561f8c-4636-4e5d-9828-24ebd39d2e80" />

1. In the navigation pane, choose Internet Gateways. You can find the internet gateway that's attached to your VPC by looking at the VPC column, which displays the ID and the name (if applicable) of the VPC.
    * **Submit Screenshot**

<img width="1252" height="324" alt="{CEE2DB42-E9B1-4ADF-94DA-ED1B253B03B1}" src="https://github.com/user-attachments/assets/b075e1b3-5691-4dde-84cc-474d8ef5a19e" />

<img width="1031" height="343" alt="{AE0DF038-30CB-4DD7-9AE8-E8A9DB170592}" src="https://github.com/user-attachments/assets/1a057a2a-a66c-442c-bf40-4e300a79d3f0" />

1. In the navigation pane, choose Route Tables. Select the custom route table (the Main column displays No), and then choose the Routes tab to display the route information in the details pane:
    *One of the rows in the table is the local route, which enables instances within the VPC to communicate. This route is present in every route table by default, and you can't remove it.
    * The other row shows the route that the Amazon VPC wizard added to enable traffic destined for the internet (0.0.0.0/0) to flow from the subnet to the internet gateway.
    * **Submit Screenshot**

<img width="1248" height="501" alt="{7CA79AEC-7F91-406A-B68C-6F5F1716C0F6}" src="https://github.com/user-attachments/assets/07054831-a19c-4fdb-9469-8ac1c0643871" />

1. Select the main route table. The main route table has a local route, but no other routes.

## Step 3: Launch an instance into your VPC
When you launch an EC2 instance into a VPC, you must specify the subnet in which to launch the instance. In this case, you'll launch an instance into the public subnet of the VPC you created. You'll use the Amazon EC2 launch wizard in the Amazon EC2 console to launch your instance.

**To launch an EC2 instance into a VPC**

1. Open the Amazon EC2 console 
1. In the navigation bar, on the top-right, ensure that you select the same Region in which you created your VPC.
1. From the dashboard, choose Launch Instance.
1. On the Name and Tags section, you can tag your instance with a Name tag; for example Name=MyWebServer. This helps you to identify your instance in the Amazon EC2 console after you've launched it. 
1. Choose a Free-tier Eligible Ubuntu 20.04 AMI. 
1. On the Instance Type choose an instance type that Supports Free-Tier.  
1. On the Network Settings, select the VPC that you created from the Network list, and the subnet from the Subnet list. Leave the rest of the default settings
1. Security Groups are associated with VPCs, so the one you created for other labs is not present
    * Add a rule to allow inbound HTTP
    * Add a rule to allow inbound SSH
1. Choose Launch instance.
1. In the Select an existing key pair or create a new key pair dialog box, you can choose an existing key pair, or create a new one. If you create a new key pair, ensure that you download the file and store it in a secure location. You'll need the contents of the private key to connect to your instance after it's launched.
1. On the confirmation page, choose View Instances to view your instance on the Instances page. Select your instance. The Private IPv4 Addresses field displays the private IP address that's assigned to your instance from the range of IP addresses in your subnet.
1. You will notice that no Public IP is assigned, so you cannot SSH into the system remotely
**Submit Screenshot of your Running Instance using your new VPC**

<img width="1009" height="610" alt="{5907FF34-CB9B-4646-93E3-1A5D0D732E9A}" src="https://github.com/user-attachments/assets/8768a2a5-6ac2-4b86-81dc-54506c85eff2" />

## Step 4: Assign an Elastic IP address to your instance
In the previous step, you launched your instance into a public subnet — a subnet that has a route to an internet gateway. However, the instance in your subnet also needs a public IPv4 address to be able to communicate with the internet. By default, an instance in a non-default VPC is not assigned a public IPv4 address. In this step, you'll allocate an Elastic IP address to your account, and then associate it with your instance.

**To allocate and assign an Elastic IP address**

1. Open the Amazon VPC console
1. In the navigation pane, choose Elastic IPs.
1. Choose Allocate Elastic IP address, and then Allocate.
1. Select the Elastic IP address from the list, choose Actions, and then choose Associate Elastic IP address.
1. For Resource type, ensure that Instance is selected. Choose your instance from the Instance list. Choose Associate when you're done.

Your instance is now accessible from the internet. 

## Step 5: Configure a Web Service and Connect
1. SSH into your instance
    * Use the Elastic IP
    * You should be able to use the same key (pem file) 
    * The user is "ubuntu"
1. Install Apache2  (sudo apt-get ...)
1. Start apache2 with systemctl
1. From a browser, you should be able to browse to your new server!
1. **Submit Screenshot of apache page loaded using Elastic IP**

<img width="895" height="185" alt="{827530BB-7F0A-4250-89A9-F9285125AC41}" src="https://github.com/user-attachments/assets/e8f61cae-cae5-46b8-b5db-d983a4895500" />

<img width="1127" height="493" alt="{E4B7ED4F-0760-4A37-B5BB-10608F551E8C}" src="https://github.com/user-attachments/assets/2832cbd0-1e6e-4322-bf19-e4fee104ecca" />

**DNS**
1. Can add/update your DuckDNS account for your new server (duckdns.org)
1. It can take a bit to propagate across DNS
    * Try: [https://dnschecker.org/](https://dnschecker.org/)
    * You can put in your hostname and run tests - after a while you will see it start to propagate across the world!
1. **Submit Screenshot of your server web page loaded using a dns name**

<img width="1124" height="300" alt="{EEFCE9CC-320A-4AFD-BA5F-DDAC618B5766}" src="https://github.com/user-attachments/assets/c6291e03-dde6-4af1-a3bf-467a4cf3d8aa" />

<img width="987" height="367" alt="{850DFACF-F0C9-425E-A140-5E97C4E6233E}" src="https://github.com/user-attachments/assets/733ee27a-aeb0-4fd5-aeec-392c8bc14e5a" />
