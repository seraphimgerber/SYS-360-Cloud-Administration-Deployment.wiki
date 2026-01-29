## Step 1: Launch an instance
You can launch a Linux instance using the AWS Management Console as described in the following procedure.

This tutorial is intended to help you launch your first instance quickly, and it doesn't cover all possible options. 

For this Lab - Use the AWS Console from AWS Educate Learner Lab

To launch an instance

1. Go to Modules- Learner Lab

Click Start Lab and wait a few minutes as it loads

The AWS Console icon above the terminal window will turn from Yellow to Green once the environment is running (a few minutes)

Click the AWS icon to launch the AWS Console. 

2. Navigate to EC2 console 
3. From the console dashboard, choose Launch Instance.

4. Application and OS Images (Amazon Machine Image) area displays a list of basic configurations, called Amazon Machine Images (AMIs), that serve as templates for your instance. Select an HVM version of Amazon Linux 2. Notice that these AMIs are marked "Free tier eligible."

5. On the Choose an Instance Type page, you can select the hardware configuration of your instance. Select the t2.micro instance type, which is selected by default. The t2.micro instance type is eligible for the free tier. In Regions where t2.micro is unavailable, you can use a t3.micro instance under the free tier. For more information, see [AWS Free Tier](https://aws.amazon.com/free/).

6. You can use the key pair you have previously created (In Lab 1-2)

Warning

Don't select Proceed without a key pair. If you launch your instance without a key pair, then you can't connect to it.

7. You can leave the defaults for the rest of the settings
8. Click on Launch instance
9. A confirmation page lets you know that your instance is launching. Choose View Instances to close the confirmation page and return to the console.

10. Click on the Instance Id of your new instance to view Instance summary
11. In the Security details, you can see that wizard created and selected a security group for you. You can use this security group, or alternatively you can select the security group that you created when getting set up using the following steps:

a. Under the Actions, Security, click on Change security groups
b. Choose and add your security group (from Lab 1-2)
c. Remove the default security group
d. Save

12. Go back to the list of Instances

13. On the Instances screen, you can view the status of the launch. It takes a short time for an instance to launch. When you launch an instance, its initial state is pending. After the instance starts, its state changes to running and it receives a public DNS name. (If the Public DNS (IPv4) column is hidden, choose Show/Hide Columns (the gear-shaped icon) in the top right corner of the page and then select Public DNS (IPv4).)

14. It can take a few minutes for the instance to be ready so that you can connect to it. Check that your instance has passed its status checks; you can view this information in the Status Checks column.

**Deliverable-1: Submit Screenshot that shows your instance running in EC2 Console**
<img width="555" height="161" alt="image" src="https://github.com/user-attachments/assets/29e7a3e5-5706-45e5-8279-93ad55f9350e" />

## Step 2: Connect to your instance
There are several ways to connect to your Linux instance. For more information, see [Connect to your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html).

**Important**

You can't connect to your instance unless you launched it with a key pair for which you have the .pem file (or .ppk for Putty) and you launched it with a security group that allows SSH access from your computer. If you can't connect to your instance, see [Troubleshooting connecting to your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) for assistance.

Note:

* if using PUTTY, you may need to convert your .pem file to a .ppk file - you can do this with puttygen.exe
* Also, OpenSSH can (and may already) be installed in Windows 10 - so you can try the ssh command with the .pem file from a powershell terminal

**Deliverable-2: Submit Screenshot showing successful connection**
<img width="553" height="194" alt="image" src="https://github.com/user-attachments/assets/66a8be04-7deb-446c-8ab5-82bf5659c345" />

## Step 3: Clean up your instance
After you've finished with the instance that you created for this tutorial, you should clean up by terminating the instance. 

**Important**
Terminating an instance effectively deletes it; you can't reconnect to an instance after you've terminated it.

If you launched an instance that is not within the [AWS Free Tier](https://aws.amazon.com/free/), you'll stop incurring charges for that instance as soon as the instance status changes to shutting down or terminated. If you'd like to keep your instance for later, but not incur charges, you can stop the instance now and then start it again later. For more information, see [Stopping Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html).

To terminate your instance

1. In the navigation pane, choose Instances. In the list of instances, select the instance.
2. Choose Actions, Manage Instance State, Terminate.
3. Choose Yes, Terminate when prompted for confirmation.

Amazon EC2 shuts down and terminates your instance. After your instance is terminated, it remains visible on the console for a short while, and then the entry is deleted.

**Deliverable-3: Submit Screenshot showing instance terminated in EC2 console**
<img width="702" height="73" alt="image" src="https://github.com/user-attachments/assets/fcd33909-f3ef-414a-8e2b-235e3545fea4" />
