**Use AWS Academy Learner Lab for this Assignment

This is Part 2 of the AWS S3 encryption lab**

Continuing where we left off in lab 1 - in this lab you will create a key on your client - and the use the AWS CLI to upload and encrypt a file with that key in your S3 Bucket.

Using this method- **Amazon is unable to decrypt your file** - that is an advantage of using a client provided key.  Just don't lose the key if this was an important file!

Use AWS CLI to use client provided keys for SSE in S3

**Note: Your ~./aws/credentials file will need your current access key id, secret access key, and session token**

 
**Download the OpenSSL For Windows Binaries Zip File:** [openssl-0.9.8h-1-bin.zip](https://champlain.instructure.com/courses/2616694/files/386470125?wrap=1)

* Open and extract the zip file and pay attention to where it is located
* Open a cmd or a powershell window and cd to openssl-0.9.8h-1-bin\bin
* Run .\openssl version - to verify that openssl is working

**Create a key that you can use to encrypt your files**

* .\openssl enc -aes-128-cbc -k secret -P
* Save the "key" output to a file for future reference.  This is your encryption key so you would need to keep it secure!

**Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key**

* General syntax for using aws cli to cp to/from s3 is:
  * "aws s3 cp source destination"
  * Source/destination are similar to scp
    * If file is local, use the relative or absolute path to file
    * If file is remote, use s3://bucket_name/folder(if needed)/filename
    * For example, to copy a file (/opt/docs/lab.txt) from local system to an s3 bucket and folder called ChampSYS360/Lab4-2
      * aws s3 cp /opt/docs/lab.txt s3://ChampSYS360/Lab4-2
    * To do the opposite, download from S3 to the local file system (say the current working directory - aka "."
      * aws s3 cp s3://ChampSYS360/Lab4-2 .
* **But wait** - before you upload a file, you need to provide your client key to encrypt it!
    * To do that, you need to add **2 switches** to your aws s3 cp command "--sse-c"  which says you want to use client key encryption, and "**--sse-c-key key_value_you_created_with_openssl**"  (the "salt" and "iv" are not needed)
    * You can review the aws cli s3 cp documentation here: [https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/cp.html](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/cp.html)
* In the S3 Console, view the properties of the file you uploaded.  You should see an error under encryption settings as AWS does not have the key
* Using S3 cp command, download a file from a prior lab - it should work as you have permission to the file and AWS has the decryption key
* Use the s3 cp command with no switches to try and download the file you just added - and it should fail 
* Use the s3 cp command to download the file you added - but this time use the same set of sse-c switches - and it should work!
**Submit:**
* **Screenshot of terminal output  of successful CLI upload of file using your client key**

<img width="796" height="52" alt="image" src="https://github.com/user-attachments/assets/9d107e9c-419d-418c-97fe-8ca2eb79c5f7" />

<img width="853" height="202" alt="image" src="https://github.com/user-attachments/assets/35910020-e503-43cf-9d17-59febff3adc2" />

* **Screenshot of terminal output  of successful CLI download of file using your client key**

<img width="810" height="58" alt="image" src="https://github.com/user-attachments/assets/c2b89449-3c5c-4781-8c7a-48aa437874d3" />

<img width="224" height="357" alt="image" src="https://github.com/user-attachments/assets/d2731aec-6a12-46b3-bbd6-ee7615639178" />

To repeat you will be creating syntax similar to this:
**For upload:**
aws s3 cp _fileinyourdirectory yourS3name_ --sse-c --sse-c-key **yourkey**

**For download:**
Reverse locations of upload