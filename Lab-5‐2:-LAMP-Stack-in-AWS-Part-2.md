**In this set of labs, you will set up a tiered application server in AWS.  Specifically a LAMP stack (Linux, Apache, MySQL, PHP)
**

**Tasks**

_Prior Lab 5-1 (Part 1)_

* Step 1: Prepare the LAMP server
* Step 2: Test your LAMP server

_**This lab - Lab 5-2 (Part 2)**_

**Step 3: Secure the database server**
**Step 4: Install phpMyAdmin**

After Lab 5-1, you should now have a fully functional LAMP web server. If you add content to the Apache document root at /var/www/html, you should be able to view that content at the public DNS address for your instance.

## Step 3: Secure the database server

The default installation of the MariaDB server has several features that are great for testing and development, but they should be disabled or removed for production servers. The **mysql_secure_installation** command walks you through the process of setting a root password and removing the insecure features from your installation. Even if you are not planning on using the MariaDB server, we recommend performing this procedure.

**To secure the MariaDB server**

1. Start the MariaDB server.

> [ec2-user ~]$ sudo systemctl start mariadb

2. Run **mysql_secure_installation.**

> [ec2-user ~]$ sudo mysql_secure_installation

    1. When prompted, type a password for the root account.

    * Type the current root password. By default, the root account does not have a password set. Press Enter.
    * Type Y to set a password, and type a secure password twice. . Make sure to store this password in a safe place.

    2. Type Y to remove the anonymous user accounts.

    3. Type Y to disable the remote root login.

    4. Type Y to remove the test database.

    5. Type Y to reload the privilege tables and save your changes.

3. Set the MariaDB server to start at every boot, type the following command.

> [ec2-user ~]$ sudo systemctl enable mariadb

**Submit: Screenshot showing the mariadb status as active**

<img width="1091" height="475" alt="{ECDA6F58-561E-473C-A1A9-8A3287AC60E2}" src="https://github.com/user-attachments/assets/c6e37898-9343-4140-881f-0e358f2ed3e9" />

## Step 4:  Install phpMyAdmin

[phpMyAdmin](https://www.phpmyadmin.net/) is a web-based database management tool that you can use to view and edit the MySQL databases on your EC2 instance. Follow the steps below to install and configure phpMyAdmin on your Amazon Linux instance.

**To install phpMyAdmin**

1. Install the required dependencies.

> [ec2-user ~]$ sudo yum install php-mbstring -y

2. Restart Apache.

> [ec2-user ~]$ sudo systemctl restart httpd

3. Restart php-fpm.

> [ec2-user ~]$ sudo systemctl restart php-fpm

4. Navigate to the Apache document root at /var/www/html.

> [ec2-user ~]$ cd /var/www/html

5. Select a source package for the latest phpMyAdmin release from [https://www.phpmyadmin.net/downloads](https://www.phpmyadmin.net/downloads). To download the file directly to your instance, copy the link and paste it into a **wget** command, as in this example:

> [ec2-user html]$ wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz

6. Create a phpMyAdmin folder and extract the package into it with the following command.

> [ec2-user html]$ mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1

7. Delete the phpMyAdmin-latest-all-languages.tar.gz tarball.

> [ec2-user html]$ rm phpMyAdmin-latest-all-languages.tar.gz

8. (Optional) If the MySQL server is not running, start it now.

> [ec2-user ~]$ sudo systemctl start mariadb

9. In a web browser, type the URL of your phpMyAdmin installation. This URL is the public DNS address (or the public IP address) of your instance followed by a forward slash and the name of your installation directory. For example:

> http://my.public.dns.amazonaws.com/phpMyAdmin

You should see the phpMyAdmin login page.

10. Log in to your phpMyAdmin installation with the root user name and the MySQL root password you created earlier.

11. **SUBMIT: Screenshot showing successful PHP MyAdmin Login**

<img width="882" height="617" alt="{3589C0B3-3858-4FB7-91DF-43B29D424601}" src="https://github.com/user-attachments/assets/f5f6bcb1-d46c-4902-a3d4-f88e47b51019" />

**Do NOT terminate Instance - as you will be using it for a future lab.**