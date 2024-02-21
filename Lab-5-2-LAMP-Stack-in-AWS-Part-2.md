_This is a continuation of Lab 5-1 so this will be starting at step 3_

## Step 3 Secure the database server

* Start the mariaDB server this can be done through systemctl

`sudo systemctl start mariadb`

* Run mysql_secure_installation

`sudo mysql_secure_installation`

* Here you need to set a root password **DO NOT FORGET IT**

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/918dac3b-84b6-4d2a-a604-45d082397852)

* Answer yes to all 4 of the next configuration questions 

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/f6afeb65-f5e4-4425-b21a-3196ea9fdc83)

* Ensure the MariaDB starts at every boot

`sudo systemctl enable mariadb`

* Test to make sure that mariadb is properly running

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/8d9d67df-70fa-441c-91d1-eadc697c7b17)

## Step 4: Install phpMyAdmin

* Install dependencies

`sudo yum install php-mbstring -y`

* Restart apache and php

```
sudo systemctl restart httpd
sudo systemctl restart php-fpm
```

* Return to the apache root directory (var/www/html)

* Select a source package for the latest phpMyAdmin release from [https://www.phpmyadmin.net/downloads](https://www.phpmyadmin.net/downloads)

`wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz`

* Create a phpMyAdmin folder and extract the package into it

`mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1`

* Delete the phpMyAdmin-latest-all-languages.tar.gz tarball

`rm phpMyAdmin-latest-all-languages.tar.gz`

* Access webpage for phpMyAdmin file (http://ec2-44-223-24-162.compute-1.amazonaws.com/phpMyAdmin/)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/12c680ab-92e5-45ba-bd95-bf0a67f20159)

* Test to see if you can login with the root account we made earlier

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/8d753feb-9cf1-484e-9442-44f78612e63a)

## Deliverables

Submit: Screenshot showing the mariadb status as active

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/acd266c1-1d54-405e-b4d7-eac17b22676b)

Submit: Screenshot showing successful PHP MyAdmin Login

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/df15ca79-7393-406a-a071-21b714e1a2d1)

