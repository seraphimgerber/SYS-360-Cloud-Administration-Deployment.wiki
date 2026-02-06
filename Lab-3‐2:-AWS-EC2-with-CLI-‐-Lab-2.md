In this lab, you will build upon the activities from Lab 3-1 - by launching 2 instances from the CLI (a Linux instance and a Windows instance) and use commands to pull information about those instances. 

**Use AWS Learner Lab - for this lab**

## Step 1 - Launch Instances from CLI
1. Session Token: Remember, the session token in your ~/.aws/credential file needs to be updated with the current token - so make that update first
2. In the EC2 Web Console - get an AMI-ID for a linux instance and a Windows instance (free-tier eligible)
* Remember: Use the Launch Instances wizard to get the id - but do not launch the instance from there
3. Use the aws cli to launch a Linux instance (type t2-micro)
4. Use the aws cli to launch a Windows instance (type t2-micro)
5. Use the describe-instances command to show info about your running instances

## Step 2 - Query specific information on Instances from CLI
Using the reference at: https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html
1. **Submit Screenshot:** Use the describe-instances command to just output the instance-ids  of running instances  (Hint: "instance-id" (query) and "instance-state-name" (filter)
2. **Submit Screenshot:** Use the describe-instances command to just output the instance-ids and public IP address of running instances (add query for PublicIpAddress - may need to study reference or google for syntax)
3.** Submit Screenshot:** Use the describe-instances command to just output the instance-ids and public IP address of only Windows,  running instances (Hint "platform")

## Step 3 - Use RDP to Connect to your Windows Instance
We will be using Windows Instances in future labs - so this is good practice. **You do not need to use CLI for this - using the AWS Web Console is fine**
1. Research how to connect using RDP to a Windows instance in AWS
2. **Submit Screenshot: Connection to instance via RDP**

## Step 4 - Terminate Instances
1.** Submit Screenshot showing that the Instances are terminated**