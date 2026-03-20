You can monitor your instances using **Amazon CloudWatch**, which collects and processes raw data from Amazon EC2 into readable, near real-time metrics. These statistics are recorded **for a period of 15 months**, so that you can access historical information and gain a better perspective on how your web application or service is performing.

## Task 1: Enable Detailed Monitoring

* By default, Amazon EC2 sends metric data to CloudWatch in 5-minute periods.
* To send metric data for your instance to CloudWatch in 1-minute periods, you can enable detailed monitoring on the instance. 
* To enable detailed monitoring for an existing instance (console)

1. Open the Amazon EC2 console by going through AWS Learner Lab and to your AWS Console
2. In the EC2 Console navigation pane, choose Instances.
3. Select your instance and choose Actions, Monitor and Troubleshoot, Manage detailed monitoring.
(If you do not have any instances, launch one)
4. On the Detailed monitoring detail page, for Detailed monitoring, select the Enable check box.
5. Choose Confirm.

**NOTE: Basic Monitoring (5 minute metrics)  for EC2 in CLoudWatch is free. Detailed Monitoring for EC2 in CloudWatch can cost money if you have multiple instances and operations.**

## Task 2: Use CloudWatch to determine the maximum CPU utilization of a specific EC2 instance.

**To display the CPU utilization for a specific instance (console)**

1. Open the CloudWatch console within AWS by going to All services (Upper Left) and then to CloudWatch under Management and Governance
2. In the navigation pane, choose Metrics and All metrics.
3. Choose the EC2 metric namespace.
4. Choose the Per-Instance Metrics dimension.
5. In the search field, enter CPUUtilization and press Enter. Choose the row for the specific instance, which displays a graph for the CPUUtilization metric for the instance. To name the graph, choose the pencil icon. Change the Time Range to 1h, or 3h
6. To change the statistic or the period for the metric, choose the Graphed metrics tab. Choose the column heading or an individual value, and then choose a different value.
7. **Submit Screenshot of your CloudWatch Graph for CPU Utilization of your Running Instance**

<img width="1204" height="529" alt="{8A504957-E077-491F-B3C5-C8A870153696}" src="https://github.com/user-attachments/assets/8af0ce56-16d1-4f96-a28a-e69aaecb3bd8" />

## Task 3: CloudWatch Graphs in EC2 Console
You can also open the Amazon EC2 console and view the monitoring graphs from Cloudwatch for an instance on the Monitoring tab. Each graph is based on one of the available Amazon EC2 metrics.

1. Return to the EC2 Console
2. Select your Instance
3. Click on the Monitoring Tab
4. The following graphs are available:
* CPU utilization (Percent)
* Network in (bytes)
* Network out (bytes)
* Network packets in (count)
* Network packets out (count)
* Metadata no token (count)
* CPU credit usage (count)
* CPU credit balance (count)

**Submit Screenshot of CPU Utilization Graph taken from EC2 Console**

<img width="940" height="581" alt="{29C4EA08-9AF8-4589-9226-3FB17F346407}" src="https://github.com/user-attachments/assets/8fa25ca7-f8ae-4c38-ae74-cce01eb045b6" />

## Task 4: Generating Alarms in CoudWatch
For this task, we will generate an alarm if a threshold for Network Packets In is exceeded.  

1. In EC2 Console, update the Security Group for your Instance to allow ICMPv4 Inbound from Any
2. Set up a continual ping from your workstation to your EC2 instance
* On Mac/Linux you can just let ping run
* On Windows, use the "-t" switch with ping
* This will generate inbound packets to your Instance
3. Create an alarm using the Amazon EC2 console
    1. Go to your Amazon EC2 console 
    2. In the navigation pane, choose Instances.
    3. Select the instance and choose Actions, Monitor and Troubleshoot, Manage CloudWatch alarms.
    4. On the Manage CloudWatch alarms detail page, under Add or edit alarm, select Create a new alarm.
    5. For Alarm notification,you can toggle off to configure Amazon Simple Notification Service (Amazon SNS) notifications for now.
    6. For Alarm action, Review the options so you can see what actions could be available - but for this lab we will toggle off.
    7. For Alarm thresholds, use the Network packets in metric
        * Group Samples by Average
        * Criteria is greater than or equal 10 packets (for some reason, in testing it was showing "Bytes" above the packet count filed - but when the alarm was created, it was correct.  It was likely a JavaScript issue
        * For Consecutive period, enter 1. For Period, select 5 minutes.
    8. Choose Create.
    9. Let your ping run for a few minutes - then check:
        * Instance's Network packets in metric graph in CloudWatch
        * You should see an Alarm show up in CloudWatch
        * You should also see an Alarm for the instance show up in the EC2 Console 

**Submit Screenshot of Alarm with details (click on the alarm link)**
<img width="1090" height="652" alt="{BEED1F1C-83D6-49F9-BE2D-41662F3E0FDD}" src="https://github.com/user-attachments/assets/b08dbff6-ff38-41f8-afc1-ff23b7cdbc5b" />

## Last Task: Turn off Detailed Monitoring
**Once you have collected all your screenshots - go to EC2 Console - Instances - Select Instance - Actions - Manage and Troubleshoot - Manage Detailed Monitoring - uncheck Enable**

That will prevent any CloudWatch Billing.