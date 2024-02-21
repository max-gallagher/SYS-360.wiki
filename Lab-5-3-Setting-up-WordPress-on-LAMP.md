_NOTE: For this Lab - you will use the LAMP server you configured in Lab 5-1 and 5-2_

## Install WordPress

* Download the latest version of Wordpress with the wget command below

```
wget https://wordpress.org/latest.tar.gz
```

* Unzip and unarchive the installation package

```
tar -xzf latest.tar.gz
```

### Create a database user for WordPress installation 

* Ensure the mariadb is running

* Login to your database using the root password we made in 5-2

```
mysql -u root -p
```

* Using the command guidelines below create a new user and password for your MySQL Database (replace wordpress-user and strong_password with username and password of your choice) 

(Name of the user for this lab is max-wp)

```
CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY 'your_strong_password';
```

* Create your database

```
CREATE DATABASE `wordpress-db`;
```

* Give your user that you made access to this new database

```
GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"localhost";
```

* Flush database to update with all of the new changes
```
FLUSH PRIVILEGES;
```

### Create and edit the wp-config.php file

* Copy the wp-config-sample.php file to a file called wp-config.php

```
cp wordpress/wp-config-sample.php wordpress/wp-config.php
```

* Edit the wp-config.php and enter values for your installation

```
nano wordpress/wp-config.php
```

* Find the line that defines DB_NAME and change database_name_here to the database name that you created earlier

* Find the line that defines DB_USER and change username_here to the database user that you created earlier

* Find the line that defines DB_PASSWORD and change password_here to the strong password that you created earlier

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/49ecd2d4-d045-4c3a-8500-31671c38a64e)

* Find Authentication Unique Keys and Salts. "You can create unique values by visiting [https://api.wordpress.org/secret-key/1.1/salt/Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)[ Links to an external site.](https://api.wordpress.org/secret-key/1.1/salt/)to randomly generate a set of key values that you can copy and paste into your wp-config.php file"

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/74ce0e55-b3e1-47c4-8617-4c7019a81dc5)

* Install your WordPress files under the Apache document root

   * WordPress will run at your document root, so copy the contents of the wordpress installation directory

```
cp -r wordpress/* /var/www/html/
```

* Allow WordPress to use permalinks

   * Open the httpd.conf file and find the section that starts with <Directory "/var/www/html"> and change `AllowOverride None` to `AllowOverride All`

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/736db673-be64-445a-aebd-eabc7d736810)

* Install the PHP graphics drawing library on Amazon Linux 2

```
sudo yum install php-gd
```

### Run the WordPress installation script with Amazon Linux 2

* Access your wordpress url by searching your public DNS address for the instance

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/30d92dc5-875c-45f9-8dc4-43fd50a892ac)

* Fill out required info

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/d472c1ff-fc77-405b-adc1-78a872842756)

* Click install wordpress

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/b8c580ad-7a7c-4897-bf2d-1a9063598c71)

## Deliverables 

SUBMIT: Screenshot of Post-Install Wordpress Site.

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/eb5d4f39-944b-4b24-b2a6-cc8d2f5a7e6f)

SUBMIT URL to your Wordpress Site

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/9d8a25f5-95a6-4f79-a410-557ef5feabab)


