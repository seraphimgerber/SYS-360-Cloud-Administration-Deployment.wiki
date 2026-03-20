This is a cooperative partner/team lab!

Together, will do the following:

Using a full AWS account (not AWS Educate/Vocareum) - complete the lab with the account assigned by instructor

## Step 1 - Creating an IAM Role
Before CloudWatch will work with an EC2 instance, it must have an [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html). An IAM role, if properly configured for least privilege, allows CloudWatch to work correctly but without unnecessary permissions.

To create an IAM role that will allow your EC2 Instance to communicate with CloudWatch:

1. Go into you AWS Console
2. Click All services on the upper left-hand corner of your screen.
3. Next, click IAM located under the Security, Identity, & Compliance category. This option will take you to the IAM console.
4.  Now, click Roles from the menu on the screen’s left-hand side located under the Access Management category.
5. From the Roles screen, select Create Role, located at the top of your screen.
6. On the Create Role page, designate the Type of Trusted Entity as AWS Service. AWS Service roles allow AWS services to interact with other resources (e.g. CloudWatch) on your behalf.
7. Select the EC2 option from the list of use cases since the CloudWatch Agent will be installed on an EC2 Instance and will communicate with CloudWatch.
8. From the list of use cases, select the EC2 option and then select Next: Permissions.
9. On the permissions page, enter “CloudWatchAgentServerPolicy” into the search bar and then check the box to the left of the CloudWatchAgentServerPolicy’s Policy Name. After checking the box, select Next: Tags
10. Don't worry about Tags, assign your role a unique name and select Create Role. In the following screenshot, the Role name is EC2CloudWatchAgentRole-2.
11. Now check for the success message at the top of your screen. You should see a message that identifies the IAM role’s name, as shown below.


## Step 2 - Launch a Windows 2k22 Server-Base Instance
1. From EC2 Console - launch a free-tier Windows Server 2022 Base Instance
2. Defaults should be OK - Make sure you have access to your AWS Key as you will need it to decrypt the Administrator password for RDP. In other words, create a new key and keep it!.
3. Launch - and it may take a bit to get full start.
4. Once Running - You can get the Administrator password from Connect to Instance
5. Use that password and the IP of your instance to RDP into it

## Step 3 - Attach the IAM Role your created to Instance
1. Within the Instances window, check the box to the left of the EC2 Instance that you will be installing the CloudWatch Agent on.
2. Select Actions —> Security —> Modify IAM Role. The Modify IAM Role option brings you to a menu that allows you to select and attach the IAM role created earlier in this tutorial.
3. Now, select the role you created earlier in this tutorial (EC2CloudWatchAgentRole) from the drop-down menu and then click Update IAM role.
4. Verify the role is attached to your EC2 Instance by viewing the success message on the top of your screen. The success message contains the IAM role name and the EC2 instance’s Instance ID. In the following screenshot, this tutorial’s IAM Role name EC2CloudWatchAgentRole-2 and Instance ID i-0741ba595594150af are shown

## Step 4 - Download the CloudWatch Agent
To download the agent with PowerShell:
1. Connect to the EC2 Instance using Remote Desktop or [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with.html)
2. Once you can see the Windows desktop, open a Windows PowerShell console session.
3. Next, download the CloudWatch Agent installation package invoking PowerShell’s Invoke-WebRequest cmdlet. This cmdlet will download the amazon-cloudwatch-agent.msi installation package to your desktop.

> #Download the CloudWatch Agent installation package to the user's desktop.
> Invoke-WebRequest -Uri https://s3.amazonaws.com/amazoncloudwatch-agent/windows/amd64/latest/amazon-cloudwatch-agent.msi -OutFile $env:USERPROFILE\Desktop\amazon-cloudwatch-agent.msi

4. Next, run the CloudWatch Agent MSI installer using msiexec. msiexec is a Windows-native executable that installs MSI packages. The command below uses msiexec with the install (/i) switch to install amazon-cloudwatch-agent.msi from your desktop.

> #Install the CloudWatch Agent
> msiexec /i $env:USERPROFILE\Desktop\amazon-cloudwatch-agent.msi
 
5. Once you execute the command, a window will appear that displays a progress bar. The installation process only takes a few seconds. Allow it to complete before moving to the next section.

## Step 5 - Configuring and Activating the CloudWatch Agent
Now that the CloudWatch Agent is installed, you must tell the agent what to collect and where to send the collected data. This configuration is defined within the JSON-based CloudWatch Agent Configuration File. To build the configuration file, the CloudWatch agent comes with a configuration wizard to accomplish this task.

To trigger the wizard and configure the CloudWatch agent:

1. Open a PowerShell console session as an Administrator.
2. Launch amazon-cloudwatch-agent-config-wizard.exe by running the following code snippet. The executable program is menu-driven and will provide configurable options within your PowerShell console session.

> #Launch the amazon-cloudwatch-agent-config-wizard.exe executable
> & $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-config-wizard.exe

3. Next, choose the options that you would like to apply to the configuration file. The chosen options in this tutorial keep the metric collection settings in their default state and customize the Windows event log option to collect send Security events.

When prompted with Do you want to store the config in the SSM parameter store? be sure to deviate from the default configuration and set it to 

2. The value of 2 tells the configuration wizard that you do not want to store the config in Parameter Store. 

* On which OS are you planning to use the agent? (Default: Windows)
* Are you using EC2 or On-Premises hosts? (Default: EC2)
* Do you want to turn on StatsD daemon? (Default: yes)
* Which port do you want StatsD daemon to listen to? (Default: 8125)
* What is the collect interval for StatsD daemon? (Default: 10s)
* What is the aggregation interval for metrics collected by StatsD daemon? (Default: 60s)
* Do you have any existing CloudWatch Log Agent configuration file to import for migration? (Default: no)
* Do you want to monitor any host metrics? e.g. CPU, memory, etc. (Default: yes)
* Do you want to monitor cpu metrics per core? Additional CloudWatch charges may apply. (Default: yes)
* Do you want to add ec2 dimensions (ImageId, InstanceId, InstanceType, AutoScalingGroupName) into all of your metrics if the info is available? (Default: yes)
* Would you want to aggregate ec2 dimensions (InstanceId)? (Default: yes)
* Would you like to collect your metrics at high resolution? This enables sub-minute resolution for all metrics, but you can customize for specific metrics in the output json file. (Default 60s)
* Which default metrics config do you want? (Default: Basic)
* Are you satisfied with the above config? Note: it can be manually customized after the wizard completes to add additional items. (Default: yes)
* Do you want to monitor any customized log files? (Customized: 2 (no))
* Do you want to monitor any Windows event log? (Default: yes)
* Windows event log name: (Customized: Security)
* Do you want to monitor VERBOSE level events for Windows event log Security? (Default: yes)
* Do you want to monitor INFORMATION level events for Windows event log Security? (Default: yes)
* Do you want to monitor WARNING level events for Windows event log Security? (Default: yes)
* Do you want to monitor ERROR level events for Windows event log Security? (Default: yes)
* Do you want to monitor CRITICAL level events for Windows event log Security? (Default: yes)
* Do you want to filter by specific Event IDs?
* (Customized: no)
* Log group name: (Default: Security)
* Log stream name: (Default: [{instance_id}])
* Which log group class would you like to have for this log group? (Default: STANDARD)
* In which format do you want to store windows event to CloudWatch Logs? (Default: XML: XML format in Windows Event Viewer)
* Log Group Retention in days (Customized: 1)
* Do you want to specify any additional Windows event log to monitor? (Customized: 2 (no)
* Do you want the CloudWatch agent to also retrieve X-ray traces? (Customized: no)
* Do you want to store the config in the SSM parameter store? (Customized: 2 (no))

4. Now, apply the CloudWatch agent configuration using the included amazon-cloudwatch-agent-ctl.ps1 PowerShell script. The following code snippet applies the agent configuration by telling the CloudWatch Agent to fetch the config from wherever you ran the agent wizard. It is likely save as config.json in \Users\Administrator so make sure that the file path is correct (in other words, you may need to change $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\config.json to C:\\Users\Administrator\config.json).

> #Apply CloudWatch Agent Configuration
> & $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-ctl.ps1 -a fetch-config -m ec2 -c file:$env:ProgramFiles\Amazon\AmazonCloudWatchAgent\config.json -s

The expected output of the command is shown below. In the following screenshot, you will see that the agent successfully fetched the config and validated the configuration. After the script validates the configuration, the script restarts the agent.

## Step 6 - Viewing Windows Logs and Metrics in Cloudwatch
If all goes well, your Windows Instance should be sending metrics and Security logs to Cloudwatch!

1. To generate some security events - lock the screen on your 2022 Server and then try and login a few times with bad passwords
2. In the AWS Console - go to the Cloudwatch Console
3. Browse to Logs- Log Groups.  You should see "Security"
4. Click on Security Log Group - and under Log Streams - click on your instance #
5. You should see logs!  Try different keywords in the filter to find the failed login entries

**Submit: Screenshot of Failed Login log entries in CloudWatch**

<img width="2297" height="761" alt="{CA064A78-90FA-4BBB-8F8A-45678F9A84B7}" src="https://github.com/user-attachments/assets/b76320e0-6ec1-42a0-a3a3-e5d4e63b4c18" />

6. Go to Metrics-All Metrics - and you should have a CWAgent Namespace - click on that
7. You should see some metrics (likely one for Logical Disk Space and another for Memory %
8. Graph one of them (it may take 15 minutes or so for data to show up)

**Submit screenshot of graphed CWAgent Metric**

<img width="1203" height="770" alt="{347426EF-FC2F-457F-9A79-B152073215AE}" src="https://github.com/user-attachments/assets/95480146-ae55-41c8-95a5-acff81c263e1" />

## Step 7 - Terminate your Windows instance
To avoid charges, once you have your screenshots, please terminate your Windows server

**Submission Summary - 2 Screenshots - 1 of Failed Login and 1 of Graphed CWAgent Metric**