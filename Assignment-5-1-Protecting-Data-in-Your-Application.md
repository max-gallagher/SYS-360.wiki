## Task 1: Creating an AWS KMS key

* In AWS go to Key Management Service and then to Customer Managed Keys

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/07c9b935-a0b1-430e-a56a-c51cb868a02b)

* Create a new Symmetric key and name it "MYKMSKEY"

* Add voclabs as an administrator

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/3dfdf1cd-30fd-441e-9a88-0c4621062c5c)

* On define key usage permissions once again select voclabs

* select finish on the review tab then the key is made

## Task 2: Storing an encrypted object in an S3 bucket

* Download the clock image from this [website](https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-ACSECF-1-DEV/lab-5.1-kms/s3/clock.png) and name it clock.png 

* Go to amazon s3 and navigate to the bucket titled "imagebucket"

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/b76fe0d4-b2c2-46ca-a248-236a29a5236a)

* Go to properties, then scroll to default encryption and verify that it is enabled. 

* Upload the clock image to the bucket and and under properties go to server-side encryption settings

   * Click specify an encryption key then for encryption key type choose SSE-KMS and choose from your AWS KMS keys and select MyKMSKey 

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/7c9fee5d-d76d-4f61-bb34-fe72b13df2e5)

* Upload the file

## Attempting public access to the encrypted object

* Attempt public access to the encrypted object

* In the Object overview section at the top of the page, copy the Object URL to your clipboard

* Open the URL in browser and it should give you the access denied error

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/6521ef29-aa60-4e80-a658-58a434b96558)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/dbabb2ca-dcb3-4965-817d-0ede3b3a8f1b)

* Modify the public access permissions for the bucket.

* Navigate back to imagebucket and go to the permissions tab

* In the block public access section clear out "Block all public access"

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/2b536766-8a64-4efb-a09a-e9ad9100ee86)

* Modify the access settings for the object

   * While still under the permissions tab edit "Object Ownership" 
   * Choose ACLs enabled

* Navigate back to clock.png in the objects section and choose actions then select "Make public using ACL"

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/33b8d48b-2227-4e54-b791-f37ee1e4dc36)

* Attempt to navigate to the object URL from earlier and you should now be getting the invalid argument error instead of the access denied error

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5d885149-f6ce-4253-98da-88e030104b01)


## Task 4: Attempting signed access to the encrypted object

* Open clock.png from the bucket

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/f50af27b-3b32-4afb-8bb2-5d8b0ac5eeb8)

* Take note of the URL as it has credentials in it following the AMZ characters


## Task 5: Monitoring AWS KMS activity by using CloudTrail

* Access cloud trail by searching it up in the services bar up top

* Navigate to the even history section 

* Filter event history to only show AWS KMS reports by filtering by event source and searching kms.amazonaws.com

* Choose the link for the GenerateDataKey event name

* Look at the event record section and analyze the details found in it

* Now exist the GenerateDataKey event and move to the decrypt event and analyze that as well

## Task 6: Encrypting the root volume of an existing EC2 instance

* Navigate to the EC2 Console and go to the LabInstance Instance

* Go to the storage tab and under the block devices section notice that the volume that is attached is not currently encrypted

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/862e1a68-1640-46d7-89e1-6dcac97d1f11)

* Stop the instance

* Go back to the storage tab and clock on the volume ID of the attached volume

* Click actions and create a snapshot using your name as the Key and "Unencrypted Root Volume" as the value

* Now lets encrypt the volume

* Go to elastic block store on the left drop down and select snapshots

* Choose the snapshot you just took and under actions click create volume of snapshot

* Under encryption set the KMS key we created earlier and then create the volume

* Under elastic block store go to volumes and for the volume that is currently in use edit the name and enter "Old Unencrypted Root Volume"

* Name the new volume "New encrypted root volume"

* Detach the old volume and attach the new volume

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/461470b9-f9e0-4d91-91f8-7f6435f8ee38)

## Task 7: Disabling the encryption key and observing the effects

* Go to the AWS KMS console then to customer managed keys

* Select the key from earlier and the under actions select disable and confirm that you want to disable the key

* Attempt to start the EC2 instance and then refresh, it should immediately stop its self again

* Now try and access clock.png and the image should fail to open with the KMS.DisabledExcepetion error

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/20bbe26a-98f5-4207-af12-0c74ea324384)

* Now go to cloud trail event history and take a look at the DisableKey event and the StartInstances event

* Lastly take a look at the CreateGrant event

* Return to the AWS KMS console, and re-enable the MyKMSKey customer managed AWS KMS key.

* Return to the Amazon EC2 console, and successfully start the LabInstance again.
## Deliverables 

Task 1 Screenshot of the Key you created

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/48d760b4-eefa-4de5-a94e-ecf6e300a218)

Task 2: Screenshot of clock.png properties with SSE settings

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/cb53ac7e-e401-44cd-8c70-b063e63af635)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/89770fc0-07f4-4def-8045-a0329a2d77fd)

Task 3: Screenshot of "Invalid Argument" Error

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/93316bab-7ecf-4bef-bf0f-81bb34f09dcd)

Task 4: Screenshot of URL with creds info when accessing decrypted file

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/e9274ea9-6353-4dbc-9abb-d1897d705d26)

Task 5: Screenshot of Decrypt Event in Cloudtrail

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/74f07db3-5de0-40e5-8ee9-ef10e77a8520)

Task 6: Screenshot of Instance - Storage Tab showing the volume is encrypted with a KMS key

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/1d29c7f8-b42a-4e62-951f-30ff193467c4)

Task 7: Screenshot showing the CreateGrant event with the Decrypt operation and errorCode

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/5e44d5e1-785b-4506-9f55-b3a64466617d)

![image](https://github.com/max-gallagher/SYS-360/assets/70865313/96255407-4c0a-4229-8140-0b2957ccb83e)
