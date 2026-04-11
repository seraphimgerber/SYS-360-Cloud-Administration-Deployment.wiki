In this Lab, you will create some custom NACLs for the Private and Public subnets in your VPC

**Goals:**

* **Public Subnet:**
    * **Allow Internet access to port 80 on your Public Instance (web server)**
    * **Allow Private Subnet access to port 8080 on your Public Instance (web server)**
    * **Block Internet access to port 8080 on your Public Instance (web server)**
    * **Allow outbound Internet access from the Public subnet**
* **Private Subnet:**
    * **Allow inbound SSH to your Private Instance from your Jump Box-Bastion Host Only**
    * **Block outbound access to FTP (port 21) from Private subnet**
    * **Allow all other outbound access from the Private subnet**

## Pre-Lab - Setup Apache on your Public Instance

You should set up two instances on your Public subnet - one will be a Jump Box-Bastion Host, the other we will use as a web server

1. SSH into the instance to be web server
2. Install apache (yum install httpd)
3. Create a text file as /var/www/html/index.html and out your name, class name, and other identifying info (this will be the home page)
4. Edit /etc/httpd/conf/httpd.conf - find the "Listen 80" directive add a new line underneath that says "Listen 8080" so that your server will listen on both ports
* Should look like:
* Listen 80
* Listen 8080
5. Start the httpd service

## Jump Box/Bastion SSH

1. SSH into your public instance to be used as a Bastion Host
2. You will use this as the "jump box"
3. Make sure you can ssh into the other Public Instance from the NAT Instance
4. Make sure you can ssh into the Private instance from the NAT Instance
* **NOTE: You may need to scp your private key onto the NAT Instance**

## Security Groups Update
* You will need to check the security groups on your Instances
    * Can update or create SG's as needed
    * Public-Web instance should allow port 80 and 8080 inbound and all outbound
    * PUBLIC-Bastion should allow SSH inbound from All and all outbound
    * Private-Instance should allow SSH Inbound from all and all traffic outbound
* Test access to your web server, should be able to access:
    * Webpage from workstation browser on port 80 and 8080
        * **Take Screenshots (2) showing both ports**

<img width="457" height="331" alt="image" src="https://github.com/user-attachments/assets/3f045825-1b69-4c3c-bc48-24b72a29153c" />

<img width="576" height="280" alt="image" src="https://github.com/user-attachments/assets/80d2a613-5d34-4ed4-b0d1-26b21a1e5a26" />

    * Curl from Private instance on port 80 and 8080
        * **Take screenshot showing successful curls**

<img width="692" height="329" alt="image" src="https://github.com/user-attachments/assets/0c064443-9379-4043-9cbd-a8614d327f97" />

* Test FTP access from Private instance
    * Run "nc cosmosweb.champlain.edu 21" from terminal
    * This opens a direct TCP/21 socket to the FTP server
    * **Take Screenshot of banner**

<img width="421" height="98" alt="image" src="https://github.com/user-attachments/assets/40df0c0d-0d6b-4f3a-ab08-1f63933b0449" />

## NACLs

In VPC console, create 2 Network ACLs (Public and Private)

Create Rules for each that will do the following to match our goals

* **Public Subnet:**
    * Allow Internet access to port 80 on your Public Instance (web server)
    * Allow Private Subnet access to port 8080 on your Public Instance (web server)
    * Block Internet access to port 8080 on your Public Instance (web server)
    * Allow all other inbound access
    * Allow outbound Internet access 
* **Private Subnet:**
    * Allow inbound SSH to your Private Instance from your Bastion-Jump Box Only
    * Block inbound SSH to your Private Instance from all other Public Subnet
    * Block outbound access to FTP (port 21) from Private subnet
    * Allow all other outbound access from the Private subnet
    * Allow all other inbound access from Public subnet
* **Screenshots:**
    * **Blocked port 8080 to Public Instance Web from your workstation**

<img width="1298" height="728" alt="image" src="https://github.com/user-attachments/assets/1dff4e5b-aaa9-4676-917a-cb08f9ed9b84" />

    * **Successful port 8080 curl from Private Instance**

<img width="406" height="142" alt="image" src="https://github.com/user-attachments/assets/885f4ad7-8c39-4bd9-9a45-5a6c0287b3de" />

    * **Blocked/Timed out nc on port 21 from Private Instance to cosmosweb.champlain.edu**

<img width="444" height="58" alt="image" src="https://github.com/user-attachments/assets/105b020c-3f4b-41f7-bd66-8fd922d2bf1f" />

    * **Public NACL rules**

<img width="1640" height="293" alt="image" src="https://github.com/user-attachments/assets/b0e83bd1-b6b4-4dca-b22c-63d51377a978" />

<img width="1629" height="287" alt="image" src="https://github.com/user-attachments/assets/f1e52cd7-1e11-4280-97d2-739bd385ec27" />

    * **Private NACL rules**

<img width="1511" height="291" alt="image" src="https://github.com/user-attachments/assets/c7911ac7-ce37-460a-837e-5cb59f27f106" />

<img width="1512" height="293" alt="image" src="https://github.com/user-attachments/assets/c7f8a29f-f97c-4b49-9b8a-7c788bc82a93" />

**Remember - these are stateless - so outbound and inbound allow rules are important**

**Make sure your rules are numbered correctly so they are applied in the right order**

## Summary of all Screenshots

**Before NACLs:**

* **Take Screenshots (2) showing Public Instance webpage from workstation browser on port 80 and 8080**
* **Curl from Private instance to Public Instance webpage on port 80 and 8080**
* **cosmosweb FTP banner from Private Instance**

After NACLs

* **Blocked port 8080 to Public Instance Web from your workstation**
* **Successful port 8080 curl from Private Instance**
* **Blocked/Timed out nc on port 21 from Private Instance to cosmosweb.champlain.edu**
* **Public NACL rules**
* **Private NACL rules**