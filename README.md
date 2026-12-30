# Encrypting data using AWS KMS

## Objective
This project shows how to create a customer managed key in AWS Key Management Service (KMS) and use it to encrypt data at rest in an Amazon S3 bucket. I made a symmetric key, set a bucket to use it for default encryption, uploaded a file, and confirmed from the object's settings that AWS encrypted it with my key. Controlling keys this way lets an organization decide who can manage and use the keys that protect its data.

## Skills Learned
- Creating a symmetric customer managed key in AWS KMS
- Writing and reviewing a KMS key policy that separates key administrators from key users
- Configuring default server-side encryption with SSE-KMS on an S3 bucket
- Verifying that an object is encrypted with a specific KMS key
- Understanding how KMS keys protect data at rest
- Cleaning up cloud resources and scheduling a KMS key for deletion

## Tools Used
- AWS Management Console
- AWS Key Management Service (KMS)
- Amazon Simple Storage Service (S3)
- AWS Identity and Access Management (IAM), used to assign the key administrator and key user

## Steps

### Part 1: Open AWS KMS
I signed in to the AWS Management Console and searched for AWS Key Management Service. I opened KMS in the US East (N. Virginia) us-east-1 Region so I could create and manage the key for this lab.

![Ref 1: AWS KMS home page](images/ref1.png)
*Ref 1: AWS KMS home page in the us-east-1 Region.*

### Part 2: Create a Customer Managed Key
The Customer managed keys list was empty before I started. I created a symmetric key with the Encrypt and decrypt key usage and gave it the alias it481-lab7-kms-key. I set my IAM user, IT481-Sid, as both the key administrator and the key user. The review page showed the settings, and after I finished, AWS created the key with the status Enabled.

![Ref 2: Empty customer managed keys page](images/ref2.png)
*Ref 2: Customer managed keys page with no keys, before I created mine.*

![Ref 3: Key configuration review](images/ref3.png)
*Ref 3: Review of the key configuration, showing a Symmetric key with Encrypt and decrypt usage and the alias it481-lab7-kms-key.*

![Ref 4: Key administrators and key policy review](images/ref4.png)
*Ref 4: Review of the key administrators, key users, and key policy, with IT481-Sid listed as both administrator and user.*

![Ref 5: Key created](images/ref5.png)
*Ref 5: Success message and the new key listed with status Enabled.*

### Part 3: Create an Amazon S3 Bucket
I opened Amazon S3 and created a bucket in the same Region as the KMS key, us-east-1, so the key could be selected in the bucket's encryption settings. I named the bucket it481-lab7-kms-sid and kept the other defaults.

![Ref 6: Amazon S3 home page](images/ref6.png)
*Ref 6: Amazon S3 home page before creating a bucket.*

![Ref 7: Create bucket form](images/ref7.png)
*Ref 7: Create bucket form set to us-east-1, with the bucket name being typed.*

![Ref 8: Bucket created](images/ref8.png)
*Ref 8: Confirmation that the bucket it481-lab7-kms-sid was created and is empty.*

### Part 4: Configure Default Encryption
On the bucket's Properties tab, I edited default encryption. I selected server-side encryption with AWS KMS keys (SSE-KMS) and chose my customer managed key from the list. I left Bucket Key enabled, which reduces the number of calls to KMS and lowers cost. AWS confirmed that the default encryption was updated.

![Ref 9: Edit default encryption](images/ref9.png)
*Ref 9: Edit default encryption page with SSE-KMS selected and my KMS key chosen.*

![Ref 10: Default encryption saved](images/ref10.png)
*Ref 10: Confirmation that default encryption was edited, so new objects use my KMS key.*

### Part 5: Upload a File
I opened the bucket and uploaded one .jpg file of 50.8 KB. I did not change the encryption settings for the upload, so the file used the bucket's default KMS encryption. The upload succeeded and the file appeared in the Objects list.

![Ref 11: Upload succeeded](images/ref11.png)
*Ref 11: Upload status showing 1 file, 50.8 KB, with status Succeeded.*

![Ref 12: Object in the bucket](images/ref12.png)
*Ref 12: Objects list showing the uploaded file in the bucket.*

### Part 6: Verify the Encryption
I opened the uploaded object and checked its properties. The server-side encryption settings show SSE-KMS, the key ARN for my key, and Bucket Key enabled. I then opened the key in KMS and confirmed the alias, the Enabled status, and IT481-Sid as the key administrator. Together, these show that AWS encrypted the file with the key I created.

![Ref 13: Object overview](images/ref13.png)
*Ref 13: Object overview with the file's size, type, and location in the bucket.*

![Ref 14: Server-side encryption settings](images/ref14.png)
*Ref 14: Server-side encryption settings showing SSE-KMS with my key's ARN and Bucket Key enabled.*

![Ref 15: KMS key details](images/ref15.png)
*Ref 15: KMS key details for it481-lab7-kms-key, showing the same key ID, Enabled status, and IT481-Sid as administrator.*

### Part 7: Clean Up
I deleted the uploaded file, then the bucket, so I would not be charged for them. I then scheduled the KMS key for deletion. AWS requires a waiting period of 7 to 30 days before it deletes a key, so the key stays in a pending deletion state until then.
