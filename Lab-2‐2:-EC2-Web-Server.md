In this lab, you will launch an instance in AWS, set it up as a web server, configure an additional SSH user, and allow connections to the web page.

Requirements:
* User a free-tier instance
* OS is your choice - but select an AMI and instance type that is free-tier (a Linux system is probably easiest)
* Install a web service on the instance - again, you can select the platform but a common one for whichever OS you select is probably best
* Create a custom web homepage with your name, date, etc.
## Step 1: Launch a Free-Tier EC2 AWS instance
* Log into your AWS Educate Learner Lab Console at https://awsacademy.instructure.com//courses/107324 
* OS is your choice - but select an AMI and instance type that is free-tier (a Linux system is probably easiest)
* Check your launch settings to make sure you will be able to access it!
## Step 2: Install a web service
* Install/configure/start a web service on your instance (e.g. Apache)
* Prof. Google is OK!
* **Deliverable-1: Submit screenshot of successful connection to web service from your workstation browser**
I used [this source](https://httpd.apache.org/docs/2.4/install.html) to set up Apache. Also added a rule in the security group to allow inbound HTTP.
<img width="715" height="292" alt="image" src="https://github.com/user-attachments/assets/5b7d0224-d129-4a24-a8f7-f925eece8340" />

Access using the public DNS name.

## Step 3: Create a custom homepage for your web server
* Create a custom home page for your webserver with your name and date. 
* Make sure your file is in the correct path and is named properly
* **Deliverable-2: Submit screenshot of successful connection to your custom web page from lab computer browser**
<img width="601" height="262" alt="image" src="https://github.com/user-attachments/assets/e822b29a-ab6c-4578-8ff5-4ed4fda46a6d" />

## Step 4: Create a new user on your instance and allow password SSH for that user
* By default, most EC2 instances only allow key authentication.
* Add a new user and update the SSH configuration to allow for password authentication for non-root users
* **Deliverable-3: Submit screenshot of successful ssh auth to server from your new user**

In /etc/ssh/sshd_config, change PasswordAuthentication to say yes

<img width="601" height="111" alt="image" src="https://github.com/user-attachments/assets/09ac84fd-e28c-4576-8159-c26dc1665bca" />

Hit a quick "sudo systemctl restart sshd". Then try to SSH in with the new username.

<img width="574" height="231" alt="image" src="https://github.com/user-attachments/assets/2ecba6a1-bd17-41e3-bb4f-9447751d6f50" />

## Step 5: Terminate Instance
* Once you are done - terminate the instance so there are no charges
* **Deliverable-4: Submit screenshot showing terminated instance**
<img width="629" height="107" alt="image" src="https://github.com/user-attachments/assets/53072497-45c9-4455-af28-d7c93cc48e5d" />

Goodbye, webserver.