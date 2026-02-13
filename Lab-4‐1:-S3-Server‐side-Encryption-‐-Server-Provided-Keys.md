## AWS S3 Encryption Lab  - Part 1

**Use AWS Academy Learner Lab for this Assignment

Read this before attempting lab!**

AWS Simple Storage Service (S3) is Amazon's cloud based object storage service.  S3 allows AWS customers to create a storage "bucket" in which they can store objects (typically we think of objects as files).  

In this lab, you will create an S3 bucket - and then explore different options for encrypting data that is stored in that bucket.

There are a few encryption options for storing objects in the cloud:

* **Client-side encryption:**  This is when a user encrypts an object before storing in the cloud. It can be as simple as password protecting a Word doc before uploading - to as advanced as a script that encrypts all files before they are uploaded to the cloud.
  * With client-side encryption, the cloud service provider never has the key and is not able to decrypt the objects.  If client loses the key, it is not possible to decrypt
  * Encryption and decryption happens on the client - before upload and after download

* **Server-side encryption:**  This is when the objects are encrypted by the cloud service when they are placed in the bucket.  The encryption/decryption is performed by the cloud server
  * There are different SSE key management strategies
    * **Cloud Service managed keys:** The storage service (e.g. S3) creates and manages the keys used for encryption. The client has no control over the keys - but they are assured that their data is encrypted at rest. This is now the default for S3
    * **Cloud Key Management Service managed keys:** The client uses a cloud based key-service to assist in key management (e.g. AWS KMS).  This gives the client more control (e.g. revoke keys, setting policies...) but, the service provider still has access to the keys - so could decrypt objects if required by court order.
    * **SSE with Client Provided Keys:** This is an interesting approach.  The client provides a key to use at upload and download of objects - but the encryption process itself is run by the server.  The keys are only stored temporarily on the server to run the encryption process.  Once the data is stored, the cloud service provider is unable to decrypt as they do not have a copy of the key.
    * **Dual-Server-Side Encryption (DSSE)** New as of June 2023 - this uses 2 KMS keys to meet certain compliance requirements.  It has been criticized that using two keys that AWS has access to is not that beneficial.  AWS claims it is beneficial as the 2 keys are in different stores, so both would need to be compromised.

### **Step 1 - Create an S3 Bucket**
An easy way to think of object storage service like S3, is to compare it to Google Drive, Dropbox, OneDrive...
1. Log into your AWS Console through your AWS Classroom
2. Navigate to Services - S3
3. Select - Create  Bucket
4. Enter a bucket name (I called mine ag-s3-encrypt)
  * **Tip: don't make it too long or hard to remember as you will need to use it on the cli later**
5. Use S3 Server Side Encryption as the default encryption method (SSE-S3)
6. You can leave rest of the selection as their defaults
7. Click on your newly created bucket.  You can now use it like other Cloud storage services
  * Upload a small file as a test
  * **Submit screenshot of your S3 bucket with a file stored in it.**

<img width="1199" height="381" alt="{CBA4C5FE-5376-4002-BF06-5E29C37F2CAB}" src="https://github.com/user-attachments/assets/9cccedab-e22b-4a59-b28e-2d3df0f4a3fa" />

### **Step 2 - Create a Customer Managed Key in KMS**
1. Go back to the main AWS Console Screen
2. Select the Key Management Service (You can search at top)
3. Select "Create Key"
4. Select "symmetric key" and all defaults
5. Enter an alias for your key (I used ag-kms-key)
6. On the "Key Administrative" page - you need to add the "vocareum", "voclabs", and "vocareum-eventbridge" roles - which are on the second page of listed roles
7. The next page is "key Usage Permissions" 
  * **Again - select "vocareum", "voclabs", and "vocareum-eventbridge" on page 2**
8. Click finish to create key
9. **Submit screenshot of your KMS key listed in the console**

<img width="937" height="203" alt="{8CCED9B6-C4E8-4BE9-9509-B9B2A3608707}" src="https://github.com/user-attachments/assets/791e3c91-b910-4f81-8397-b87c27ebcfa5" />

### **Step 3 - Use native S3 SSE (S3 Master Key) to protect a file in S3 Bucket**
Click Upload to add a file to your S3 Bucket
* Expand Properties (review the Storage Class if you are interested as they are covered on CCP exam!)
* Select "Specify and encryption key)
  * Override bucket settings
  * Select SSE-S3 (this uses AWS's managed key)

**Submit: Screenshot showing properties of a file in your S3 bucket that is encrypted with S3 Master Key**

<img width="930" height="596" alt="{D2C89526-5EB4-4BEE-8989-51489B067264}" src="https://github.com/user-attachments/assets/09a0df31-2962-4052-a5f8-9c0b5ec37872" />

<img width="899" height="195" alt="{E984D4B1-658C-46F4-B814-E4BE471D0C80}" src="https://github.com/user-attachments/assets/5572d136-7492-4089-9ed5-e63d3304e0c9" />

### **Step 4 - Use native AWS KMS SSE  (KMS Master Key) to protect a file in S3 Bucket**
Using the mostly the same process as above - upload another file to your S3 Bucket, **but this time protect it using the AWS KMS Master Key you created in Step 2**

**Submit: Screenshot showing properties of a file in your S3 bucket that is encrypted with your AWS KMS key**

<img width="934" height="585" alt="{4CC1BEB4-5EB7-4DA8-9D12-D4536E819161}" src="https://github.com/user-attachments/assets/72b43bf7-ac9e-459c-8b85-37c6b0432f3f" />

<img width="922" height="298" alt="{7E293D52-4FC8-46D1-806E-1F9B2735C658}" src="https://github.com/user-attachments/assets/4ad2c90c-7c52-4173-9179-64d8098d530b" />

<img width="142" height="89" alt="{DBD819F2-3380-45E9-B6BD-3C5F28CC1328}" src="https://github.com/user-attachments/assets/b540649a-0401-473b-8817-2082049c96a9" />

**NOTE:  You will continue using the same S3 bucket in the next lab.**