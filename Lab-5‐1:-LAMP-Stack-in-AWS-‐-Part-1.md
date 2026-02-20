**In this set of labs, you will set up a tiered application server in AWS.  Specifically a LAMP stack (Linux, Apache, MySQL, PHP**

**Tasks**

_Lab 5-1 (Part 1)_

* Step 1: Prepare the LAMP server
* Step 2: Test your LAMP server

_Lab 5-2 (Part 2)_

* Step 3: Secure the database server
* Step 4: Install phpMyAdmin
 

## Lab 5-1
## Step 1: Prepare the LAMP server
**Prerequisites**

* Access the AWS Console through the AWS Educate Learner Lab
* Launch a new "free-tier" instance using Amazon Linux 2 image
    * This must be a free-tier instance as we will be leaving it running
    * Use your Security Group and Key Pair

**To prepare the LAMP server**

1. Connect to your instance via SSH.

2. To ensure that all of your software packages are up to date, perform a quick software update on your instance. This process may take a few minutes, but it is important to make sure that you have the latest security updates and bug fixes.
The -y option installs the updates without asking for confirmation. If you would like to examine the updates before installing, you can omit this option.

> [ec2-user ~]$ sudo yum update -y

3. Install the lamp-mariadb10.2-php7.2 and php7.2 Amazon Linux Extras repositories to get the latest versions of the LAMP MariaDB and PHP packages for Amazon Linux 2.

> [ec2-user ~]$ sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2

If you receive an error stating sudo: amazon-linux-extras: command not found, then your instance was not launched with an Amazon Linux 2 AMI (perhaps you are using the Amazon Linux AMI instead). You can view your version of Amazon Linux using the following command.

> cat /etc/system-release

4. Now that your instance is current, you can install the Apache web server, MariaDB, and PHP software packages.

Use the **yum install** command to install multiple software packages and all related dependencies at the same time.

> [ec2-user ~]$ sudo yum install -y httpd mariadb-server

You can view the current versions of these packages using the following command:

> yum info package_name

5. Start the Apache web server.

> [ec2-user ~]$ sudo systemctl start httpd

6. Use the **systemctl** command to configure the Apache web server to start at each system boot.

> [ec2-user ~]$ sudo systemctl enable httpd

You can verify that **httpd** is on by running the following command:

> [ec2-user ~]$ sudo systemctl is-enabled httpd

7. Add a security rule to your Security Group to allow inbound HTTP (port 80) connections to your instance if you have not already done so.

8. Test your web server. In a web browser, type the public DNS address (or the public IP address) of your instance. If there is no content in /var/www/html, you should see the Apache test page. You can get the public DNS for your instance using the Amazon EC2 console (check the **Public DNS** column; if this column is hidden, choose **Show/Hide Columns** (the gear-shaped icon) and choose **Public DNS**).

If you are unable to see the Apache test page, check that the security group you are using contains a rule to allow HTTP (port 80) traffic Apache test page.
                    
9. Apache **httpd** serves files that are kept in a directory called the Apache document root. The Amazon Linux Apache document root is /var/www/html, which by default is owned by root.

10. To allow the ec2-user account to manipulate files in this directory, you must modify the ownership and permissions of the directory. There are many ways to accomplish this task. In this lab, you add ec2-user to the apache group, to give the apache group ownership of the /var/www directory and assign write permissions to the group.

11. **To set file permissions**

* Add your user (in this case, ec2-user) to the apache group.

> [ec2-user ~]$ sudo usermod -a -G apache ec2-user

* Log out and then log back in again to pick up the new group, and then verify your membership.

    * Log out (use the exit command or close the terminal window):

    > [ec2-user ~]$ exit

    * To verify your membership in the apache group, reconnect to your instance, and then run the following command:

    > [ec2-user ~]$ groups

    > ec2-user adm wheel apache systemd-journal

* Change the group ownership of /var/www and its contents to the apache group.

> [ec2-user ~]$ sudo chown -R ec2-user:apache /var/www

* To add group write permissions and to set the group ID on future subdirectories, change the directory permissions of /var/www and its subdirectories.

> [ec2-user ~]$ sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;

* To add group write permissions, recursively change the file permissions of /var/www and its subdirectories:

> [ec2-user ~]$ find /var/www -type f -exec sudo chmod 0664 {} \;

Now, ec2-user (and any future members of the apache group) can add, delete, and edit files in the Apache document root, enabling you to add content, such as a static website or a PHP application.

**SUBMIT: Screenshot of Apache Test Page (showing address bar with your EC2 DNS name)**

<img width="566" height="218" alt="{71FB9CEF-783C-4928-B460-4A6F62A45D25}" src="https://github.com/user-attachments/assets/39ce360d-a9be-4e25-8edb-64edefe192f1" />


## Step 2: Test your LAMP server

If your server is installed and running, and your file permissions are set correctly, your ec2-user account should be able to create a PHP file in the /var/www/html directory that is available from the internet.

**To test your LAMP server**

1. Create a PHP file in the Apache document root.

> [ec2-user ~]$ echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php

If you get a "Permission denied" error when trying to run this command, try logging out and logging back in again to pick up the proper group permissions that you configured in Step 1.

2. In a web browser, type the URL of the file that you just created. This URL is the public DNS address of your instance followed by a forward slash and the file name. For example:

> http://my.public.dns.amazonaws.com/phpinfo.php

You should see the PHP information page.

If you do not see this page, verify that the /var/www/html/phpinfo.php file was created properly in the previous step. You can also verify that all of the required packages were installed with the following command.

> [ec2-user ~]$ sudo yum list installed httpd mariadb-server php-mysqlnd

If any of the required packages are not listed in your output, install them with the **sudo yum install package** command. Also verify that the php7.2 and lamp-mariadb10.2-php7.2 extras are enabled in the output of the **amazon-linux-extras** command.

3. **SUBMIT: Screenshot of PHPInfo page (showing EC2 Public DNS name in Browser)**

<img width="1113" height="659" alt="{2E7887D9-FD71-4DC0-B1F8-FCF319DB026A}" src="https://github.com/user-attachments/assets/978adf1a-0e7f-400e-938c-5f4d182062e5" />

4. Delete the phpinfo.php file. Although this can be useful information, it should not be broadcast to the internet for security reasons.

> [ec2-user ~]$ rm /var/www/html/phpinfo.php

You should now have a fully functional LAMP web server. If you add content to the Apache document root at /var/www/html, you should be able to view that content at the public DNS address for your instance.