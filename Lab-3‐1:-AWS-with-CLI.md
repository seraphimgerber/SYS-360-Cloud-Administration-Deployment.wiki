In this lab - you will

* Install and configure the AWS CLI tools
* Launch an AWS EC2 Instance from the CLI
* Connect to instance
* Terminate instance

**We will use the AWS Learner Lab for this assignment**

## Step 1 - Install AWS CLI
For this (and future) labs, you will need to AWS CLI (Command Line Interface) tools installed.

1. Follow the steps to install AWS CLI version 2 for your appropriate OS at: [https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
2. Run "aws --version" to verify installation
3. **Submit screenshot of aws --version output**

<img width="475" height="38" alt="{D2B3CD3A-2EB9-41A3-9B86-6CB246BEC358}" src="https://github.com/user-attachments/assets/98355f90-0590-4c3e-83aa-eb29ef972a70" />

## Step 2 - Configure AWS CLI
AWS CLI uses an API to work with AWS services.  For security, the API requires a valid:

* Access Key
* Secret Key
* Session Token (not always - but is required with AWS Educate accounts)

These are different than the Key pairs we created.  Those are for logging into instances - these keys are to authenticate to the API

* Where are the keys/tokens?

* With AWS Academy they are in the Learner Lab portal under AWS Details

* Then - AWS CLI - Show

* **PLEASE NOTE - These are only valid for 4 hours - so need to update the keys/token regularly**

**Configure AWS CLI to use Keys/Tokens**

1. As noted, copy the info from the gray box in your portal to:
* ~/.aws/credentials file in Linux or Mac OSX
* %USERPROFILE%\.aws\credentials in Windows
* Note - if .aws folder is not present - run the command "aws configure" and enter some values (can be any test as you will be replacing it).  That will create the .aws folder and the config and credentials files.  You can also just create the folder and files manually
* Follow prompts/recommendations for permissions on credentials file.  The Secret Key and Session Token are like passwords - so commands may require restricted permissions on that file (like 400)

2. Also - update the following file with the region info:

* > [default]
 > region = us-east-1
* In:
* ~/.aws/config file in Linux or Mac OSX
* %USERPROFIL%\.aws\config in Windows

You should now be set to use the AWS CLI

## Step 3 - Launch an AWS Instance
**Gather info from the AWS Console**

To use the CLI, you will need some info regarding your AWS configuration.  Notably:

* The name of your Key Pair
* The name of your Security Group
* The identifier of the AMI (image) that you want to launch

1. Retrieve Name of Key Pair and Security Group
* From AWS Console - EC2  - review and make a not of the name of your Key Pair
* For example - mine was called "agoldstein-cc"
* From AWS Console - EC2  - review and make a not of the name of your Security Group
* For example - mine was called "Agoldstein-DefaultCC"
* You will need to include these names from the CLI

2. Find the AMI Identifier for the image you want to launch
* You will need to specify the specific image you want to launch (CentOS, Windows, Ubuntu...) using the AMI ID#
* There are lots of AMI's so there is no single list of all the IDs
* For this lab, you can again use the AWS Console to get an ID
* From the EC2 Console - go to Instances - launch Instance like you did last week. (Do not follow through with launching the Instance.  This is just a shortcut to list some popular AMIs)
* Find one of the Free-tier Eligible Linux Instances and make note of the AMI-ID
* I chose Ubuntu LTS 20.04

3. Put it all together to launch an instance
* From the command line - use syntax like the following (this is my example so you will need to replace with your own values
* aws ec2 run-instances --image-id ami-0dba2cb6798deb6d8 --count 1 --instance-type t2.micro --key-name agoldstein-cc --security-groups Agoldstein-DefaultCC --region us-east-1
* Those parameters should be pretty self-explanatory
* "count" means you will only launch 1 instance
* "instance-type" you t2.micro so it is free

4. If successful - you should get XML-like output showing that the instance was started:

5. **Submit Screenshot showing that the Instance was started (Instance ID and Launch Time included)**

<img width="535" height="488" alt="image" src="https://github.com/user-attachments/assets/23712965-f30c-4273-812d-1a9d0cbec458" />

## Step 4 - Connect to Instance
1. To connect to your instance, you will need to Public IP or Public DNS name
* run command "aws ec2 describe-instances"
* You will see similar output to when the instance was started - but it will include the Public IP and DNS

2. Use SSH to connect to your instance.
* Will need key file and default username (I used Ubuntu - so my default user is "ubuntu"
* E.g. ssh -i agoldstein-cc.pem [ubuntu@ec2-52-23-179-176.compute-1.amazonaws.com](mailto:ubuntu@ec2-52-23-179-176.compute-1.amazonaws.com)

3. **Submit screenshot of running the "date" and "uname -a" commands on your instance**

<img width="642" height="116" alt="image" src="https://github.com/user-attachments/assets/92327b9a-f19c-4697-a428-15f2bd3d7a3c" />


## Step 5 - Terminate Your Instance
1. Before terminating your instance - go back to the AWS Console - EC2 and view "Running Instances" - your instance should be listed - keep the window open
2. Exit SSH on your instance if you are still connected
3. From your CLI - rerun the "aws ec2 describe-instances" command and make note of the "instance-id"
4. To terminate, run the following but use your instance-id
* aws ec2 terminate-instances --instance-ids i-01b44eba572786147
* You will get output saying shutting down
5. **Submit - from the AWS Console - EC2 - Instances - Screenshot showing the terminated instance (you may need to refresh if it still shows running)**

<img width="649" height="104" alt="image" src="https://github.com/user-attachments/assets/82745940-6d85-497d-8001-a68a2a4cedb4" />

<img width="1642" height="194" alt="image" src="https://github.com/user-attachments/assets/b58382ca-aa28-4a4e-9204-ca2388884f20" />
