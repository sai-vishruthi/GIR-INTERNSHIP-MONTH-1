
# Day 15 – IAM (Identity and Access Management)

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 17 December 2026  
**Topic:** AWS Identity and Access Management (IAM)

---

## 1. Introduction to IAM

IAM stands for Identity and Access Management. It is an AWS service used to manage users, groups, roles and permissions.

IAM helps control who can access AWS resources and what actions they are allowed to perform.

It provides secure access to AWS services without sharing the root account credentials.

## 2. Why IAM is Required

IAM is important for the following reasons:

- **Access Control:** Controls access to AWS resources.
- **Security:** Protects AWS accounts and resources from unauthorized access.
- **User Management:** Allows administrators to create and manage users.
- **Permission Management:** Defines what actions users can perform.
- **Authentication:** Verifies the identity of users.
- **Authorization:** Determines which resources users can access.

## 3. Main Components of IAM

AWS IAM consists of four important components.

### A. IAM Users

An IAM user represents an individual person or application that requires access to AWS resources.

Each user can have specific permissions based on their requirements.

Example: An employee who needs access to Amazon S3.

### B. IAM Groups

An IAM group is a collection of IAM users.

Permissions can be assigned to a group, and all its users inherit those permissions.

Example: A group named Developers can contain multiple developer users.

### C. IAM Roles

An IAM role is an identity with specific permissions that can be temporarily assumed by trusted users, applications or AWS services.

Roles are commonly used to provide secure access to AWS resources without sharing long-term credentials.

Example: An EC2 instance using an IAM role to access an S3 bucket.

### D. IAM Policies

IAM policies are documents that define permissions.

They specify which actions are allowed or denied on particular AWS resources.

Policies are generally written in JSON format.

## 4. Types of IAM Policies

### A. AWS Managed Policies

These policies are created and maintained by AWS.

They can be attached to IAM users, groups and roles.

Example: `AmazonS3ReadOnlyAccess`.

### B. Customer Managed Policies

These policies are created and managed by the AWS account administrator.

They can be customized according to organizational requirements.

### C. Inline Policies

Inline policies are directly attached to a specific IAM user, group or role.

They maintain a one-to-one relationship with the identity to which they are attached.

## 5. IAM Authentication and Authorization

### Authentication

Authentication is the process of verifying the identity of a user.

Example: Logging into the AWS Management Console using a username and password.

### Authorization

Authorization determines what actions an authenticated user is allowed to perform.

Example: Allowing a user to view S3 buckets but preventing them from deleting buckets.

## 6. IAM Policy Structure

An IAM policy is written in JSON format and contains different elements.

Important elements include:

- **Version:** Specifies the policy language version.
- **Statement:** Contains the permission rules.
- **Effect:** Specifies Allow or Deny.
- **Action:** Defines the AWS operations.
- **Resource:** Specifies the AWS resources.
- **Condition:** Defines optional conditions for applying permissions.

Example of an IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "*"
    }
  ]
}
```

This example allows the specified S3 list operation on buckets.

## 7. Principle of Least Privilege

The Principle of Least Privilege means providing users only the permissions required to perform their assigned tasks.

For example, if an employee only needs to view S3 objects, they should receive read-only permissions instead of full administrative access.

This reduces security risks and prevents unnecessary access.

## 8. Multi-Factor Authentication (MFA)

MFA stands for Multi-Factor Authentication.

It adds an additional layer of security during login by requiring more than one form of verification.

For example:

1. Enter the account password.
2. Verify using an authenticator application or another supported MFA method.

MFA helps protect AWS accounts even if passwords are compromised.

## 9. Root User and IAM User

| Root User | IAM User |
|---|---|
| Created when an AWS account is registered. | Created by an AWS account administrator. |
| Has complete access to the AWS account. | Has permissions assigned through policies. |
| Used for account-level tasks. | Used for regular AWS operations. |
| Should not be used for everyday activities. | Can be used for routine tasks. |

## 10. Advantages of IAM

- Provides centralized access management.
- Improves AWS account security.
- Supports user and group management.
- Allows fine-grained permissions.
- Supports role-based access.
- Helps implement least privilege.
- Integrates with different AWS services.
- Supports MFA for additional security.

## 11. Applications of IAM

IAM is commonly used in:

- Managing employees' AWS access.
- Controlling access to EC2 instances.
- Managing S3 bucket permissions.
- Providing permissions to applications.
- Securing cloud infrastructure.
- Managing access in DevOps environments.
- Controlling access between AWS services.

## 12. Practical Implementation
### Step-1  Search for IAM and click on IAM users

<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/c70be681-4ec4-4143-9a21-a0325afd0f24" />

### Step-2 Click on create user
<img width="940" height="312" alt="image" src="https://github.com/user-attachments/assets/58f63ba4-acb0-4ff7-bddd-bfec7f62410a" />

### Step-3 Give the user-name
<img width="940" height="347" alt="image" src="https://github.com/user-attachments/assets/81d7227b-0e9d-4044-b0a8-b9a591658ddc" />

### Step-4 Click on attach policy and click on create user
<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/c8a8164c-2d40-4414-ad67-990c7073f420" />

### Step-5 Review the user created successfully
<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/70c3b1d8-f995-4486-86e2-29da83fdac1c" />

- Click **Add permissions** and attach the required AWS managed policy.
- Navigate to **User groups** and create a new group.
- Assign the required permissions to the group.
- Add the created IAM user to the group.
- Navigate to **Roles** and click **Create role**.
- Select AWS service and choose EC2 as the use case.
- Attach the required permissions policy and create the role.
- Open the IAM user's **Security credentials** tab.
- Configure Multi-Factor Authentication (MFA).
- Open the IAM user sign-in URL and log in using the IAM user credentials.
- Verify the assigned permissions and access to AWS services.
- Confirm that the IAM user can perform only the permitted actions.

## 13. Learning Outcomes

By the end of this session, I learned:

- The meaning and purpose of AWS IAM.
- The importance of identity and access management.
- The differences between IAM users, groups, roles and policies.
- Different types of IAM policies.
- The difference between authentication and authorization.
- The structure of IAM policies in JSON format.
- The Principle of Least Privilege.
- The importance of Multi-Factor Authentication.
- The difference between the AWS root user and IAM users.

## Conclusion

In this session, I gained knowledge about AWS Identity and Access Management (IAM) and its role in securing cloud resources. I understood how IAM users, groups, roles and policies work together to manage permissions. I also learned about MFA and the Principle of Least Privilege, which help improve security in AWS environments.
