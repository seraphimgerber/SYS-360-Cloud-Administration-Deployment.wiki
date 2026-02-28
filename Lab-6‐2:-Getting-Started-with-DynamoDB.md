In this lab, you will create a Music Table on DynamoDB with the following details:

* Partition key — Artist
* Sort key — SongTitle

## Step 1 - Create a Table
To create a new Music table using the DynamoDB console:

1. Sign in to the AWS Educate Learner Lab and launch Management Console
2. Open the DynamoDB console (you can type dynamoDB in the search bar at the top of the page)
3. In the navigation pane on the left side of the console, choose Dashboard.
4. On the right side of the console, choose Create Table.
5. Enter the table details as follows:
    1. For the table name, enter Music.

    2. For the partition key, enter Artist.

    3. Enter SongTitle as the sort key.

    4. Leave Default settings selected.

6. Choose Create to create the table.

## Step 2: Write Data to the Table
1. In the navigation pane on the left side of the console, choose Tables.
2. In the table list, choose the Music table.

3. Select Explore Table Items (at the right top).
4. In the Items returned view, choose Create item.

5. Choose Add new attribute, and then choose Number. Name the field Awards.


6. Repeat this process to create an AlbumTitle of type String.

7. Enter the following values for your item:

    1. For Artist, enter No One You Know as the value.

    2. For SongTitle, enter Call Me Today.

    3. For AlbumTitle, enter Somewhat Famous.

    4. For Awards, enter 1.
8. Choose Create item.

9. Create 7 more items and include the AlbumTitle and Awards Attiributes
* Please create some entries by the same artist and from the same album (helpful for queries later)
* NOTE: The values are case-sensitive, so make sure your case for AlbumTitle and Artist is consistent
here is what I have: 
**10. Submit: Screenshot of 8 entries in table**

<img width="1256" height="466" alt="image" src="https://github.com/user-attachments/assets/5331b49c-cc1b-4d16-9a89-9a34dcb67831" />


## Step 3: Query Data
1. Choose Query.
2. For Partition key, enter <an artist in your table>, and then choose Run.

3. Play around with the filters to see how they work!

**4. Submit: Screenshot of a successful query**

<img width="1267" height="284" alt="image" src="https://github.com/user-attachments/assets/b67f68a9-b0f8-4ef8-8d58-55cfa66111d4" />

## Step 4: Create a Global Secondary Index
1. In the navigation pane on the left side of the console, choose Tables.

2. Choose the Music table from the table list.

3. Choose the Indexes tab for the Music table.

4. Choose Create index.

5. For the Partition key, enter AlbumTitle.
6. For Index name, enter AlbumTitle-index.

7. Leave the other settings on their default values and choose Create index.

8. It can take a bit for the Index to be created (check Indexes- Status- and should become "Active"
9. Once Active - you can query using that Index
10. Perform a query using that index (AlbumTitle)
**11. Submit: Screenshot of successful query of AlbumTitle index)**

<img width="1281" height="178" alt="image" src="https://github.com/user-attachments/assets/cde473c7-5029-48d8-8c63-06164af16a0d" />

## Step 5: Importing Logs and other Files into DynamoDB
DynamoDB makes it really easy to import files from AWS S3.

1. Create a new S3 bucket with a name for this lab
2. Upload the .json files in this zip file to your new S3 Bucket: [DynamoDB_S3_Import_SampleData.zip](https://champlain.instructure.com/courses/2616694/files/387853899?wrap=1).
3. From DynamoDB - use the Import from S3 feature
    1. Can browse to the bucket - should be able to select the bucket to import all files
    2. Format is DynamoDB JSON and compression is NONE
4. Name the new table
    * Here is a snippet of a record in the JSON file
```
{“Item”:
{
“PK”:{“S”:”prd1002″},
“SK”:{“S”:”ver1″},

“record_type”:{“S”:”product”},”product_id”:{“N”:”1002″},”version”:{“N”:”1″},”product_name”:{“S”:”car”},”list_price”:{“N”:”36000.00″},”image_bucket”:{“S”:”dynamodb-images”},”image_object”:{“S”:”img/car1.jpg”}}}
```
    * Use PK as the Primary Key and SK as the Sort Key (both strings)
    * Accept defaults
5. It make take a bit to create - and you will get some validation errors
6. Once the table is active, run a query 
**7. Submit: Screenshot of successful query of new table**

<img width="1252" height="650" alt="image" src="https://github.com/user-attachments/assets/3999f6b3-bc34-43a5-8926-faedde98eb27" />

<img width="1252" height="650" alt="image" src="https://github.com/user-attachments/assets/3f090ccb-d93f-42b8-adee-d2834b5548c3" />

## Step 6: Troubleshooting Import
1. Follow the Validation Error in DynamoDB to get to the error logs in CloudWatch

**2. Submit Screenshot: Showing the specifics of why the 2 items failed import**

<img width="1618" height="677" alt="image" src="https://github.com/user-attachments/assets/ea6ca7ba-f831-4850-abef-56993df19362" />

The items failed import due to data2.json missing the PK key. If you remove data2.json, the table will successfully import without errors.

## Step 7: Clean Up
Once you have all your screenshots - delete your 2 Tables from DynamoDB - and your S3 Bucket