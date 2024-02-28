In this lab, you will create a Music Table on DynamoDB with the following details:
```
Partition key — Artist
Sort key — SongTitle
```

## Deliverables

Submit: Screenshot of 8 entries in table

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/a5c5453a-0a71-4062-a1ba-d3a0242b3e87)

Submit: Screenshot of successful query

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/debad3a9-9276-417c-bcd9-50b05e865c6b)

Submit: Screenshot of successful query of AlbumTitle index)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/86b87657-73b5-430a-a2e8-5dda06c64f29)

Submit: Screenshot of successful query of new table

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/14a4cd89-aeba-434f-83b5-741c46091257)

Submit Screenshot: Showing the specifics of why the 2 items failed import

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/587ece76-0fd1-404e-8eb6-c65a042e243a)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/ae51f7a6-8834-4021-be1d-3e091d4e241b)

## Step 1 Creating a Table

* Under services go to DynamoDB and then navigate to the dashboard

* Under create resources click create table

  * Use the configs shown below and leave everything else as default
    * Table name: Music
    * Partition Key: Artist
    * Sort key: SongTitle
 
![image](https://github.com/max-gallagher/SYS-360/assets/70865313/2251cd7f-5a41-4a04-a88a-f2347886f7d8)

## Step 2 Write Data to the Table

* Using the navigation pane on the left go to tables and select the "Music" table that you just created

* Select Explore Table Items and create a new item

  * Choose add new attribute then choose number and name it Awards and then create another new attribute that is a string named AlbumTitle

  * Fill in the values of each attribute with the example shown below and then create the item

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/6aac1a8e-a4bc-4aaf-be2a-d52641bf6270)

* Create 7 more items with the same attributes but different values

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/a5c5453a-0a71-4062-a1ba-d3a0242b3e87)

## Step 3 Query Data

* Chose the music table from the table list and choose explore items

* Under scan or query items select Query and for the Partition Key which is artist put in any artist you set for one of your items then run it

* A successful query will look like what is shown below

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/debad3a9-9276-417c-bcd9-50b05e865c6b)

Step 4: Create a Global Secondary Index

* Return to the tables tab

* Select music then go to the indexes tab

* Select Create Index

  * For the Partition key enter AlbumTitle and for the Index Name enter AlbumTitle-Index (It should autofill)

  * Leave everything else as default

* Once complete you should be able to query using the index

* A successful query using the index is shown below

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/86b87657-73b5-430a-a2e8-5dda06c64f29)

## Step 5 Importing Logs and other Files into DynamoDB

* Create a new s3 bucket for this lab and upload the json files linked in the lab to it

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/12f727b2-ac0c-420b-921e-540738ed5fbf)

* From DynamoDB use the Import from S3 feature

* Select the new s3 bucket

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/25114be4-7708-4c88-b0f1-3cab8ecb5881)

* Name the table and use PK and SK for the respective keys

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/3fd9d653-ef63-463f-b154-859d50ea5e23)

* Everything else is default

* Once created it will have some validation errors but still try and run a query, results of a successful query are shown below

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/cb90b1d5-001d-452e-ac8a-331e68e54ca9)

Step 6 Troubleshooting Import

* Follow the Validation Error in DynamoDB to get to the error logs in CloudWatch

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/587ece76-0fd1-404e-8eb6-c65a042e243a)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/ae51f7a6-8834-4021-be1d-3e091d4e241b)

