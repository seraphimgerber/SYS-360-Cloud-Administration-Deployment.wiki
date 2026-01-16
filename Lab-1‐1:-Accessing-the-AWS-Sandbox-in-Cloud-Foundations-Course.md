For our class, we will be using the new AWS Academy.  This runs in Amazon's Canvas - so we will link to a separate Canvas Course for some resources and labs.

For this class lab, we will set up your access to the Academy site.  This is new for us - so we will see how it goes!

Goals for this lab:

* Configure your account on the AWS Canvas site
* Use the AWS Academy Terminal
* Use the AWS Academy Console
* Launch an EC2 Instance
* Use SSH to access EC2 Instance
* Start your tech journal with section on how to access Sandbox
* Start a Tech Journal for SYS-360 - and take notes on how to access the Sandbox as you go!

## Lab Steps

* Access the AWS Academy Cloud Foundations – (On LMS Canvas):
* Go to modules and scroll down till you see Sandbox Environment
* Click on the Sandbox Environment
* Start Lab (top menu) and submit screenshots of the following:

**Deliverable-1:** Screenshot of output from " aws sts get-caller-identity" from terminal
<img width="557" height="135" alt="{7E50B753-EAC0-4B87-BA46-C5CD13B6ABF6}" src="https://github.com/user-attachments/assets/efb007b5-3c64-40b8-a62f-d8c62ad25d0b" />

* This is obtained by running the command "aws sts get-caller-identity" in the AWS terminal (command prompt within lab)

**Deliverable-2:** Screenshot of AWS Console Home from Sandbox (it will open after clicking AWS button at right top corner)
<img width="1220" height="862" alt="{7EB2D312-DA7D-499A-9BCA-F662DBE83DD8}" src="https://github.com/user-attachments/assets/6e167cf1-4f97-4b4c-aacf-0a0817e11e38" />

From within the AWS Console Home - Launch an EC2 Instance
* Search EC2 at top
* Go to EC2 Dashboard
* Click on Instances from the side menu
* "Launch instances" button will take you to "Launch an Instance" page
* Use your name for the Name field under Name and tags
* Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)
* Create new Security group that allows Inbound SSH for anywhere
* Launch instance
* It will take a few minutes to initialize

**Deliverable-3:** Screenshot of AWS console showing instance running
<img width="966" height="272" alt="{FCAA43D1-7321-4B81-A388-49AFAC4EB2E6}" src="https://github.com/user-attachments/assets/cb362eaa-660e-4344-9c79-50968643e434" />


SSH to Instance
* Review the Accessing EC2 Instance steps in the Sandbox Environment lab (At the left side of initial terminal secreen)
* Access and download the key file as a .pem (not .ppk as the Windows section instructs- that works with Putty) as instructed on the page
* Start PowerShell on your host computer and navigate to directory where you have downloaded .pem file
* Follow the "Linux - Using SSH Connect" section as a guide (even though you are on Windows).  => You do NOT need to chmod in Windows.
* Submit Screenshot of successful SSH access through PowerShell

**Deliverable-4:** Screenshot of successful SSH access through PowerShell
<img width="764" height="372" alt="{76CFEC7D-51C2-484F-80BE-98808C1C5AD5}" src="https://github.com/user-attachments/assets/e82fb003-d857-4609-8793-37643c9ae14b" />


