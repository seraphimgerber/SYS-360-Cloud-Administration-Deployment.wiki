**NOTE: For this Lab - you will use the LAMP server you configured in Lab 5-1 and 5-2**
 
## Install WordPress

Connect to your instance, and download the WordPress installation package.

**To download and unzip the WordPress installation package**

1. Download the latest WordPress installation package with the wget command. The following command should always download the latest release.

> [ec2-user ~]$ wget https://wordpress.org/latest.tar.gz

2. Unzip and unarchive the installation package. The installation folder is unzipped to a folder called wordpress.

> [ec2-user ~]$ tar -xzf latest.tar.gz

**To create a database user and database for your WordPress installation**

Your WordPress installation needs to store information, such as blog posts and user comments, in a database. This procedure helps you create your blog's database and a user that is authorized to read and save information to it.

1. Start the database server.

    * Amazon Linux 2

    > [ec2-user ~]$ sudo systemctl start mariadb

    * Amazon Linux AMI

    > [ec2-user ~]$ sudo service mysqld start

2. Log in to the database server as the root user. Enter your database root password when prompted; this may be different than your root system password, or it may even be empty if you have not secured your database server.

> [ec2-user ~]$ mysql -u root -p

3. Create a user and password for your MySQL database. Your WordPress installation uses these values to communicate with your MySQL database. Enter the following command, substituting a unique user name and password.

> CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY 'your_strong_password';

Make sure that you create a strong password for your user. Do not use the single quote character ( ' ) in your password, because this will break the preceding command. . Do not reuse an existing password, and make sure to store this password in a safe place.

4. Create your database. Give your database a descriptive, meaningful name, such as wordpress-db.

*  Note: The punctuation marks surrounding the database name in the command below are called backticks. The backtick (`) key is usually located above the Tab key on a standard keyboard. Backticks are not always required, but they allow you to use otherwise illegal characters, such as hyphens, in database names.

> CREATE DATABASE `wordpress-db`;

5. Grant full privileges for your database to the WordPress user that you created earlier.

> GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"localhost";

6. Flush the database privileges to pick up all of your changes.

> FLUSH PRIVILEGES;

7. Exit the mysql client.

> exit

**To create and edit the wp-config.php file**

The WordPress installation folder contains a sample configuration file called wp-config-sample.php. In this procedure, you copy this file and edit it to fit your specific configuration.

1. Copy the wp-config-sample.php file to a file called wp-config.php. This creates a new configuration file and keeps the original sample file intact as a backup.

> [ec2-user ~]$ cp wordpress/wp-config-sample.php wordpress/wp-config.php

2. Edit the wp-config.php file with your favorite text editor (such as nano or vim) and enter values for your installation. If you do not have a favorite text editor, nano is suitable for beginners.

> [ec2-user ~]$ nano wordpress/wp-config.php

    1. Find the line that defines DB_NAME and change database_name_here to the database name that you created in Step 4 of To create a database user and database for your WordPress installation.

    > define('DB_NAME', 'wordpress-db');

    2. Find the line that defines DB_USER and change username_here to the database user that you created in Step 3 of To create a database user and database for your WordPress installation.

    > define('DB_USER', 'wordpress-user');

    4. Find the line that defines DB_PASSWORD and change password_here to the strong password that you created in Step 3 of To create a database user and database for your WordPress installation.

define('DB_PASSWORD', 'your_strong_password');
Find the section called Authentication Unique Keys and Salts. These KEY and SALT values provide a layer of encryption to the browser cookies that WordPress users store on their local machines. Basically, adding long, random values here makes your site more secure. You can create unique values by visiting [https://api.wordpress.org/secret-key/1.1/salt/Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)[ Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)to randomly generate a set of key values that you can copy and paste into your wp-config.php file. To paste text into a PuTTY terminal, place the cursor where you want to paste the text and right-click your mouse inside the PuTTY terminal.

For more information about security keys, go to [https://wordpress.org/support/article/editing-wp-config-php/#security-keys](https://wordpress.org/support/article/editing-wp-config-php/#security-keys).

5. Save the file and exit your text editor.

**To install your WordPress files under the Apache document root**

* Now that you've unzipped the installation folder, created a MySQL database and user, and customized the WordPress configuration file, you are ready to copy your installation files to your web server document root so you can run the installation script that completes your installation. 

    * WordPress will run at your document root, socopy the contents of the wordpress installation directory (but not the directory itself) as follows:

    > [ec2-user ~]$ cp -r wordpress/* /var/www/html/

**To allow WordPress to use permalinks**

WordPress permalinks need to use Apache .htaccess files to work properly, but this is not enabled by default on Amazon Linux. Use this procedure to allow all overrides in the Apache document root.

1. Open the httpd.conf file with your favorite text editor (such as nano or vim). If you do not have a favorite text editor, nano is suitable for beginners.

> [ec2-user ~]$ sudo vim /etc/httpd/conf/httpd.conf

2. Find the section that starts with <Directory "/var/www/html">.
```
<Directory "/var/www/html">
    #
    # Possible values for the Options directive are "None", "All",
    # or any combination of:
    #   Indexes Includes FollowSymLinks SymLinksifOwnerMatch ExecCGI MultiViews
    #
    # Note that "MultiViews" must be named *explicitly* --- "Options All"
    # doesn't give it to you.
    #
    # The Options directive is both complicated and important.  Please see
    # http://httpd.apache.org/docs/2.4/mod/core.html#options
    # for more information.
    #
    Options Indexes FollowSymLinks

    #
    # AllowOverride controls what directives may be placed in .htaccess files.
    # It can be "All", "None", or any combination of the keywords:
    #   Options FileInfo AuthConfig Limit
    #
    AllowOverride None # # Controls who can get stuff from this server. # Require all granted </Directory>
```

3. Change the AllowOverride None line in the above section to read AllowOverride All.

Note
There are multiple AllowOverride lines in this file; be sure you change the line in the <Directory "/var/www/html"> section.

> AllowOverride All

4. Save the file and exit your text editor.

**To install the PHP graphics drawing library on Amazon Linux 2**

The GD library for PHP enables you to modify images. Install this library if you need to crop the header image for your blog. The version of phpMyAdmin that you install might require a specific minimum version of this library (for example, version 7.2).

Use the following command to install the PHP graphics drawing library on Amazon Linux 2. For example, if you installed php7.2 from amazon-linux-extras as part of installing the LAMP stack, this command installs version 7.2 of the PHP graphics drawing library.

> [ec2-user ~]$ sudo yum install php-gd

To verify the installed version, use the following command:

> [ec2-user ~]$ sudo yum list installed | grep php

The following is example output:
```
php-cli.x86_64                    7.2.30-1.amzn2             @amzn2extra-php7.2
php-common.x86_64                 7.2.30-1.amzn2             @amzn2extra-php7.2
php-fpm.x86_64                    7.2.30-1.amzn2             @amzn2extra-php7.2
php-gd.x86_64                     7.2.30-1.amzn2             @amzn2extra-php7.2
php-json.x86_64                   7.2.30-1.amzn2             @amzn2extra-php7.2
php-mysqlnd.x86_64                7.2.30-1.amzn2             @amzn2extra-php7.2
php-pdo.x86_64                    7.2.30-1.amzn2             @amzn2extra-php7.2
```

**To fix file permissions for the Apache web server**

Some of the available features in WordPress require write access to the Apache document root (such as uploading media though the Administration screens). If you have not already done so, apply the following group memberships and permissions (as described in greater detail in the [LAMP web server tutorialLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html)).

1. Grant file ownership of /var/www and its contents to the apache user.

> [ec2-user ~]$ sudo chown -R apache /var/www

2. Grant group ownership of /var/www and its contents to the apache group.

> [ec2-user ~]$ sudo chgrp -R apache /var/www

3. Change the directory permissions of /var/www and its subdirectories to add group write permissions and to set the group ID on future subdirectories.

> [ec2-user ~]$ sudo chmod 2775 /var/www 

> [ec2-user ~]$ find /var/www -type d -exec sudo chmod 2775 {} \;

4. Recursively change the file permissions of /var/www and its subdirectories to add group write permissions.

> [ec2-user ~]$ find /var/www -type f -exec sudo chmod 0664 {} \;

5. Restart the Apache web server to pick up the new group and permissions.

    * Amazon Linux 2

    > [ec2-user ~]$ sudo systemctl restart httpd

    * Amazon Linux AMI

    > [ec2-user ~]$ sudo service httpd restart

**To run the WordPress installation script with Amazon Linux 2**

You are ready to install WordPress. The commands that you use depend on the operating system. The commands in this procedure are for use with Amazon Linux 2. Use the procedure that follows this one with Amazon Linux AMI.

1. Use the **systemctl** command to ensure that the httpd and database services start at every system boot.

> [ec2-user ~]$ sudo systemctl enable httpd && sudo systemctl enable mariadb

2. Verify that the database server is running.

> [ec2-user ~]$ sudo systemctl status mariadb

If the database service is not running, start it.

> [ec2-user ~]$ sudo systemctl start mariadb

3. Verify that your Apache web server (httpd) is running.

> [ec2-user ~]$ sudo systemctl status httpd

If the httpd service is not running, start it.

> [ec2-user ~]$ sudo systemctl start httpd

4. In a web browser, type the URL of your WordPress blog (either the public DNS address for your instance, or that address followed by the blog folder). You should see the WordPress installation script. Provide the information required by the WordPress installation. Choose **Install WordPress** to complete the installation. For more information, see [Step 5: Run the Install Script](https://wordpress.org/support/article/how-to-install-wordpress/#step-5-run-the-install-script)on the WordPress website.

5. Put your Name in the Site Title 

**6. SUBMIT: Screenshot of Post-Install Wordpress Site.**

<img width="1081" height="914" alt="{EED221D3-7925-4943-A68F-908C28523024}" src="https://github.com/user-attachments/assets/20a87787-0398-4f2b-8f5a-c0332b2def9c" />


**7. SUBMIT URL to your Wordpress Site.**

<img width="1207" height="653" alt="{157D991A-935F-4102-BCE1-DDFF98C291BB}" src="https://github.com/user-attachments/assets/fb637277-6daa-4867-b917-a727eddaa0fd" />

<img width="979" height="591" alt="{4AAF20EF-1D72-4554-825B-72D8FCAE1D3D}" src="https://github.com/user-attachments/assets/fa839b05-0588-4a4c-91d3-30c908dd1912" />

