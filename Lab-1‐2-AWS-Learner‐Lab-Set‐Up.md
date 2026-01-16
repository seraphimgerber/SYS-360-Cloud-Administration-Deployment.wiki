Follow the instructions from AWS Academy Learner Lab enrollment e-mail to access the AWS Academy Learner Lab Canvas Course.

Once registered:

1. Go to Launch AWS Academy Learner Lab - under Modules
2. Click Start Lab and wait a few minutes as it loads
3. The AWS Console icon above the terminal window will turn from Yellow to Green once the environment is running (a few minutes)
4. Click the AWS icon to launch the AWS Console.

## Step 1: Create a key pair
AWS uses public-key cryptography to secure the login information for your instance. A Linux instance has no password; you use a key pair to log in to your instance securely. You specify the name of the key pair when you launch your instance, then provide the private key when you log in using SSH.

You can create new key pairs using the Amazon EC2 console. Note that if you plan to launch instances in multiple Regions, you'll need to create a key pair in each Region. For more information about Regions, see [Regions and ZonesLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).

 

To create your key pair

Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)

In the navigation pane, choose Key Pairs.

Choose Create key pair.

For Name, enter a descriptive name for the key pair. Amazon EC2 associates the public key with the name that you specify as the key name. A key name can include up to 255 ASCII characters. It can’t include leading or trailing spaces.

For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.

Choose Create key pair.

The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.

Save the private key file in a safe place.

Important: This is the only chance for you to save the private key file.
If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

chmod 400 my-key-pair.pem
If you do not set these permissions, then you cannot connect to your instance using this key pair. For more information, see [Error: Unprotected private key fileLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key).

For more information, see [Amazon EC2 key pairs and Linux instancesLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html).


Deliverable-1: Screenshot of your console showing a key pair was created


Step 2. Create a security group
Security groups act as a firewall for associated instances, controlling both inbound and outbound traffic at the instance level. You must add rules to a security group that enable you to connect to your instance from your IP address using SSH. You can also add rules that allow inbound and outbound HTTP and HTTPS access from anywhere.

Note that if you plan to launch instances in multiple Regions, you'll need to create a security group in each Region. For more information about Regions, see [Regions and ZonesLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).

Prerequisites

You'll need the public IPv4 address of your local computer. The security group editor in the Amazon EC2 console can automatically detect the public IPv4 address for you.

Alternatively, you can use the search phrase "what is my IP address" in an Internet browser, or use the following service: [Check IPLinks to an external site.](http://checkip.amazonaws.com/).

If you are connecting through an Internet service provider (ISP) or from behind a firewall without a static IP address, you need to find out the range of IP addresses used by client computers.

For our labs - you can start with using the /24 for your Public IP
For example, if Google "What is my IP" shows 72.232.18.56 - you can start with 72.232.18.0/24
If your IP is showing up as IPv6 - try some other What is My IP services to get your IPv4 address
It is easy to modify Security Groups later if your IP changes
You can create a custom security group using one of the following methods.


[Links to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#command-line)
To create a security group with least privilege

Continue working in the Amazon EC2 console 

From the upper right navigation bar, make sure that the US-East 1 (N. Virgina) Region is selected. Security groups are specific to a Region, so you should select the same Region in which you created your key pair.

In the navigation pane, choose Security Groups.

Choose Create security group.

In the Basic details section, do the following:

Enter a name for the new security group and a description. Use a name that is easy for you to remember, such as your user name, followed by _SG_, plus the Region name. For example, me_SG_uswest2.

In the VPC list, select your default VPC for the Region.

In the Inbound rules section, create the following rules (choose Add rule for each new rule):

Choose HTTP from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

Choose HTTPS from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

Choose SSH from the Type list. In the Source box, choose My IP to automatically populate the field with the public IPv4 address of your local computer. Alternatively, choose Custom and specify the public IPv4 address of your network in CIDR notation using the IP network you documented above ( Format example: 203.0.113.0/24).

 

Choose Create security group.


Deliverable-2: Screenshot showing security group created