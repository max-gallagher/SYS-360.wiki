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

*
