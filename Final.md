# Final Project

# Part 1

## Configuration Steps

### Configure Networking

**VPC**

* Create a new VPC (for subnet range I did 10.10.0.0/16)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/9954a53b-8ebc-41dc-845e-130d6fe8eaab)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/c13e0372-3274-439c-9847-a97ebfd8a1fc)


**Subnets**

* Public Subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/0b09a2f1-ea60-492a-83cc-e55e30104f47)


* Private Subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/bac37646-3834-454d-8abf-b2325fbedfde)

* Ensure that everything was created properly

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/4c6a4d87-824a-4388-b366-a09829627a81)


## Internet Gateways

* Create Gateway

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5935a06c-6d9c-4d0f-be95-7f6cf04b3f96)

* Attach it to the VPC

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/81473ac5-3fea-44b7-9d71-914731a83f54)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/a7927dcc-5d21-4e35-8fdc-862b04826f92)

## Route Tables

* Create both public and private route tables

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5a213c20-e3cb-4a7f-bc38-636fa0aaf4cf)
![image](https://github.com/max-gallagher/SYS-360/assets/70865313/62907fca-25e1-4204-95fd-386c5d375a0b)


* Associate the subnets with their respective tables

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/f1442e92-c15b-4c7c-8dc9-c090534078d2)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/232cd803-17ff-4005-987c-a5121b4d90a8)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/a2a8e0c8-fdce-4049-a37e-1211f0448e84)

* Config public table to allow for internet traffic (make sure to select the internet gateway we made earlier)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/af80b47a-ea2b-4fb7-a66e-79b430b755bd)

## Elastic IPs
* Create 2 Elastic IPs

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/ee500b63-798d-4d93-9c1f-1adb834a3641)

* Once EC2 instances are made allocate them to the 2 on the public subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/554cae8a-5293-4757-a811-db5b27273f85)


### Create Instances

* Go to EC2 Console

* Go to instances then create instance

## Linux-Apache-PHP (Public Subnet 10.10.10.25)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/14a7a3a8-f9f2-4ec0-98e4-51752c9eb141)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/041be1a1-174e-485e-b838-f45f1e898434)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/75174c3e-f0ef-481d-9195-469bdf3ced1a)

## Jumpbox (Public Subnet 10.10.10.30)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/3d1b32e3-6506-42d8-a32e-d2c5aadf6894)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/b27f7232-2808-4b5a-8a38-8c4c465b285b)

## MySQL (Private 10.10.15.60)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/23d85d31-33f6-41a9-84a0-8fc44627b606)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/2fa7270e-0e09-4faf-a729-9eb0b2eb67c5)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/03f7e2ee-6aa1-4230-b594-be2fd48dc967)

## Results

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/10915061-4271-4587-a218-20c2a7cd0116)

### Configure Security Groups

* Public Security Group

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/30fcb982-9183-4244-aeb7-a9fad843cfbd)

* Private Security Group

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/ca536b07-010b-4d78-b66b-f0e71e6404c4)


### NAT-Gateway

* Go back to VPC

* Go to NAT Gateways and create a new gateway on the Public Subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/cca695b6-62ad-4224-bf45-4302594bd3ac)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/3774cf31-4127-449f-969c-3ca2be51d57e)


### Test Connectivity

* SSH into web

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/7c8f12fd-f349-43cc-9b1c-f3dbd9e91d57)

* SSH into jumpbox

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/b41250e5-734f-47b0-afe6-870fd072d5fa)

* SSH into MySQL from jumpbox

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/18e44429-33b6-4768-a1e2-39f487ff0b64)

### EC2 Web and MySQL as a LAMP Stack

MySQL installation

* On MySQL box run 

```
apt-get update
apt-get install mysql-server
```

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/a19c898d-d68f-45a1-84db-ecde4b4a1d97)

* Ensure it is running

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5bdee759-dd4f-4739-b2b9-32e9ac6be99e)

* Setup MySQL/Wordpress

Source: https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7

* Login to mysql with:

```
mysql -u root -p
```

* Start setting up wordpress by creating the database and a new privileged user for it

```
CREATE DATABASE wordpress;
CREATE USER max@10.10.10.25 IDENTIFIED BY 'insert password here';
GRANT ALL PRIVILEGES ON wordpress.* TO max@10.10.10.25;
FLUSH PRIVILEGES;
```

* Move over to the Web box and install wordpress 

(pre-requisites)
```
sudo apt-get update
sudo apt-get install apache2
sudo apt-get install php
sudo apt-get install php-gd
sudo apt-get install php-mysqlnd
sudo apt-get install mariadb-client
sudo systemctl enable apache2
sudo systemctl start apache2
```
(wordpress install)
```
wget http://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
sudo rsync -avP ~/wordpress/ /var/www/html/
sudo mkdir /var/www/html/wp-content/uploads
sudo chown -R www-data:www-data /var/www/html/*
cd /var/www/html
cp wp-config-sample.php wp-config.php
```

* You now need to edit wp-config.php to contain your MySql/Wordpress credentials

* Once that has been done restart apache and you should be all set

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/203ed3f5-6fe4-4a01-a6ff-232f780d3443)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/3fe1443f-a4ec-4289-89d7-8d97951632b9)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/d9d980a9-fd93-45c9-a332-8e9368a73986)

# Part 2

## Configure CloudWatch for Instance Monitoring

* Turn on detailed monitoring for Web and MySQL instances and basic monitoring for the jump box
  * to turn on detailed monitoring click the check box next to the desired ec2 instance then go to actions -> monitor and troubleshoot -> manage detailed monitoring and then click enable.

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/7753904d-79fb-49f6-969c-81c998b55bc0)


### Configure CloudWatch for Instance Metrics:

* Go to the cloudwatch dashboard and click on the all metrics tab on the left of the screen

* Find 3 metrics you want to set alarms for, I chose EC2 CPU Utilization, NAT Gateway PacketsDropCount, and EC2 StatusCheckFailed

* Once you have found the metrics you want to monitor click on it and you should be brought to a screen like shown below

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5c529f65-2793-404d-ac4e-c83aa8477288)

* Click the bell icon next to the instances you want to set the alarm for in order to create the alarm

  * For cpu utilization i made the threshold 80% usage

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/44076b13-2f0c-4f80-9cb3-3b3fd90d4949)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/93ec7e6f-124b-4d84-a814-844c6275545f)

* Now do this for all 3 metrics

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/8dd2afa3-1e37-4380-be07-c1dd1206b6c8)

## Configure CloudTrail for AWS auditing

* Head over to the cloudtrail dashboard

* Create a new trail (CTFinal)

* Create a new S3 Bucket in this case I just kept the default name

* Disable SSE-KMS encryption

* Add 1 key + value combo in tags, in this case I just made the key Final and the value Cloudtrail

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/56b9a3da-490a-4191-a0e2-7d2b00cdd82f)

* Click next and enable insight events

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/cb2e96ab-f354-4e00-b7d3-d2d2cd543cc7)

* Leave everything else as default and create the trail

* After some time cloudtrail logs should begin to populate in the s3 bucket

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/ebacbbb0-2c94-44fa-810b-6db741b8f279)

* Here is an example of one of the cloudtrail logs, this log entry specifically represent API calls made from my AWS environment, containing details such as the event source, event name, user identity and, request parameters.

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/135317e3-31ae-456b-9644-94b628ed3171)

