# Day 3 – Amazon S3 (Buckets and Objects)

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 3 December 2026  
**Focus:** Introduction to Amazon S3, buckets, objects, storage classes, bucket creation, uploading and managing objects.


### 1. Objective of the Session

To understand Amazon S3, learn about buckets and objects, explore different S3 storage classes, and gain practical experience in creating buckets and uploading files.

### 2. Introduction to Amazon S3

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by AWS that allows users to store, retrieve, and manage data from anywhere over the internet. It offers high scalability, durability, security, and availability.

### 3. What is an S3 Bucket?
An Amazon S3 Bucket is a container used to store objects (files and data) in Amazon S3. Every object must be stored inside a bucket. Buckets help organize and manage data efficiently.
### Uses

- Files and documents
- Logs
- Images and photos
- Videos
- Static websites
- Backups and archives
- Data used for analytics
### 4. What is an S3 Object?
An S3 Object is an individual file or piece of data stored inside an S3 bucket. Each object consists of the data, a unique key (object name), and metadata.

Key Points:

Objects can store images, videos, PDFs, documents and other files.

Each object has a unique key within its bucket.

Objects contain data and metadata.

Objects can be uploaded, downloaded, and deleted.

Objects can be managed using the AWS Management Console, CLI or SDKs.

## 5. S3 Namespace Options

Amazon S3 provides different namespace options for creating buckets. The two options covered in the session are **Global Namespace** and **Account Regional Namespace**.

### 5.1 Account Regional Namespace

- Bucket names are unique within an AWS account and Region.
- Allows different AWS accounts to use the same bucket name in different accounts or Regions.
- Helps organize buckets based on account and Region.
- Select this option while creating a bucket in the AWS Console.

### 5.2 Global Namespace

- Bucket names must be globally unique within the AWS partition.
- No two buckets can have the same name in the global namespace.
- Bucket names are shared across AWS accounts.
- Useful when a globally unique bucket name is required.

## 6. Write Once, Read Many (WORM)

WORM stands for **Write Once, Read Many**. It is a data protection concept that allows data to be written once and read multiple times without being modified or deleted during the protection period.

**Key Points:**
- Protects stored data from unwanted modifications.
- Helps maintain data integrity.
- Supports secure data retention.
- Useful for compliance, backups, and archival storage.

## 7. Access Control Lists (ACLs)

ACL stands for **Access Control List**. It is an access-control mechanism used to manage permissions for Amazon S3 buckets and objects.

**Key Points:**
- Controls access to buckets and objects.
- Defines who can access stored data.
- Supports different permission levels.
- Can be enabled or disabled through Object Ownership settings.

### ACL Configuration Options

| Option | Description |
|---|---|
| ACLs Disabled (Recommended) | Access is managed using IAM policies and bucket policies. |
| ACLs Enabled | Access permissions can also be managed using ACLs. |

**Note:** Bucket owner enforced is the recommended Object Ownership setting for most use cases because it disables ACLs.

## 8. Security and Data Protection in Amazon S3

Amazon S3 provides several security features to protect stored data and control access.

### 8.1 Block Public Access

- Prevents unwanted public access to S3 buckets and objects.
- Enabled by default for new buckets.
- Helps protect confidential and sensitive information.
- Should remain enabled unless public access is specifically required.

### 8.2 Encryption

- Protects data by converting it into an unreadable format.
- New objects are automatically encrypted by default.
- Supports server-side encryption using Amazon S3 managed keys (SSE-S3).
- Also supports AWS Key Management Service (AWS KMS) for key management.

### 8.3 Access Control

Amazon S3 provides different methods to manage access permissions.

- **IAM Policies:** Define permissions for AWS users and roles.
- **Bucket Policies:** Control access to an S3 bucket and its objects.
- **Object ACLs:** Manage permissions at the individual object level when ACLs are enabled.

### 8.4 Versioning

Versioning helps maintain multiple versions of objects within the same S3 bucket.

**Key Points:**
- Stores multiple versions of an object.
- Helps recover accidentally deleted objects.
- Allows recovery of previous versions after overwriting.
- Can be enabled or suspended for a bucket.
- Useful for data protection and recovery.

### 6. Practical: Create an S3 Bucket

## Step 1 – Opening Amazon S3 from the AWS Management Console
<img width="1561" height="572" alt="image" src="https://github.com/user-attachments/assets/834d99e3-2744-4641-9cbd-e25f58535b93" />


## Step 2 – Selecting the bucket type , namespace option and giving bucket name 

<img width="1852" height="646" alt="image" src="https://github.com/user-attachments/assets/5405f3c2-329b-41f9-a273-042d373b48aa" />

## Step 3 – Reviewing Block Public Access and object ownership

<img width="1809" height="677" alt="image" src="https://github.com/user-attachments/assets/c90b519d-a139-4313-bdcc-6ae648fa7afb" />

## Step 4 – Reviewing bucket permission settings
<img width="1495" height="711" alt="image" src="https://github.com/user-attachments/assets/24bec228-d8c2-4c7a-b4c3-c74cee6f271f" />

## Step 5 – Create Bucket
<img width="1577" height="377" alt="image" src="https://github.com/user-attachments/assets/2232284d-20fe-4b30-b3dd-26f0cd559858" />

## Step 6 – Opening the Upload Workflow
<img width="1902" height="602" alt="image" src="https://github.com/user-attachments/assets/018b455b-4306-474d-9918-39af83e4adbe" />

## Step 7 – Checking the upload status
<img width="1897" height="758" alt="image" src="https://github.com/user-attachments/assets/1e9551b9-da02-42b8-915d-c4f9745e35c1" />

##  Step 8 – Verifying the uploaded object
<img width="1887" height="405" alt="image" src="https://github.com/user-attachments/assets/7301ff65-61a8-41c7-9ac7-9477f2c79efd" />

## Step 9 – Opening bucket permissions
<img width="1867" height="307" alt="image" src="https://github.com/user-attachments/assets/0e9dd8c5-9602-4034-b8d7-61b874281afa" />

## Step 10 – Editing Block Public Access settings
<img width="1892" height="667" alt="image" src="https://github.com/user-attachments/assets/3571b1f8-6bb1-41cc-8dab-df36bf710fe0" />

## Step 11 – Confirming a Block Public Access change
<img width="752" height="310" alt="image" src="https://github.com/user-attachments/assets/106bb6fc-44e5-4d4d-9045-c8218c6e6f6b" />

## Step 12 –  Opening Object Ownership configuration and Reviewing ACL-related options
<img width="1616" height="616" alt="image" src="https://github.com/user-attachments/assets/95d8d76f-5a70-4d14-ab3d-0258cfca3ad7" />

## Step 13 – Saving the ACL-related configuration
<img width="1816" height="766" alt="image" src="https://github.com/user-attachments/assets/5daa6ea8-0682-4121-ac26-a3878cc3c72f" />

## Step 14 – Checking the successful object permission update
<img width="1872" height="662" alt="image" src="https://github.com/user-attachments/assets/23181407-0320-4917-9713-cae3c71650ff" />

## Step 15 – Viewing object properties and Object URL
<img width="1517" height="682" alt="image" src="https://github.com/user-attachments/assets/5c6d06c5-88ab-4dfe-91b2-c953fa9cf436" />
<img width="785" height="337" alt="image" src="https://github.com/user-attachments/assets/bdb39006-bb5b-433f-930b-99c8c4a64ef5" />

## Step 16 – Reviewing the bucket list for cleanup
<img width="1032" height="517" alt="image" src="https://github.com/user-attachments/assets/02c65f5e-d96d-4fc2-8b9b-19228af6dfe9" />

### 9. Key Learnings

- Understood Amazon S3 and its role in cloud storage.
- Learned the differences between S3 buckets and objects.
- Explored various Amazon S3 storage classes.
- Gained knowledge of creating and configuring S3 buckets.
- Practiced uploading and downloading files.
- Learned how to manage and delete objects in S3.
- Understood S3 security features and access permissions.

### 10. Conclusion

The session provided practical knowledge of Amazon S3 and its object storage capabilities. It helped us understand bucket creation, object management, file uploading and downloading, and different storage classes for secure and efficient data storage.
