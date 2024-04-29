# Final Project

# Part 1

## Configuration Steps

### Configure Networking

**VPC**

* Create a new VPC (for subnet range I did 10.0.0.0/16)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/deb9d8c5-e83e-4b72-b518-0868b8558f6c)

**Subnets**

* Public Subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/0e6ecf9f-7c74-4693-abb8-3b2021296330)

* Private Subnet

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/356ab8ba-b125-4fa8-b8ae-5de4295f2f66)

## Internet Gateways

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/de0c371a-1047-4ce4-acfa-0201ee243f3a)

* Attach it to the VPC

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/1f1a3c55-e436-428e-b1e2-376ea44f71a3)

## Route Tables

* Create both public and private route tables

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/0bcabaaa-06c4-441e-9791-3cc0c5dd0b72)

* Associate the subnets with their respective tables

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/79f105aa-9f6d-4b6d-bf8a-2b911e57f968)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/97337680-2407-45a8-949a-5d474a5adbf2)


### Create Instances

### Configure Security Groups

### NAT-Gateway

### EC2 Web and MySQL as a LAMP Stack