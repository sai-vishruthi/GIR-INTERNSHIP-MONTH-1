# GIR-INTERNSHIP-MONTH-1
# Day 2 – AWS EC2, Spot Instances and Linux Fundamentals
**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 2 December 2026  
**Focus:** EC2 pricing models, Spot Instances, launching an EC2 instance, SSH basics and Linux fundamentals.

### 1.**Objective:**

To understand AWS EC2 (Elastic Compute Cloud), explore different EC2 pricing models, learn how to launch EC2 instances using Spot Instances, and gain practical knowledge of SSH connectivity and basic Linux commands for managing cloud servers.

### 2.Introduction to Amazon EC2

Amazon Elastic Compute Cloud (Amazon EC2) is a cloud computing service provided by AWS that allows users to launch and manage virtual servers called instances. It provides scalable computing capacity, enabling users to run applications without maintaining physical hardware.

### EC2 Pricing Models

Amazon EC2 offers different pricing models to reduce costs based on computing requirements.

| Pricing Model | Definition | Key Points |
|---|---|---|
| **On-Demand Instances** | Pay for compute capacity based on usage without long-term commitments. | - No upfront commitment.<br>- Pay only for what you use.<br>- Suitable for short-term workloads. |
| **Spot Instances** | Use unused EC2 capacity at discounted prices (up to 90%). | - Cost-effective.<br>- Can be interrupted by AWS.<br>- Suitable for flexible workloads. |
| **Reserved Instances** | Get discounted pricing by committing to 1 or 3 years. | - Long-term commitment.<br>- Lower costs than On-Demand.<br>- Suitable for predictable workloads. |
| **Savings Plans** | Get lower prices by committing to a consistent amount of usage ($/hour). | - Flexible pricing.<br>- Lower computing costs.<br>- Suitable for long-term usage. |

## 4. What is an EC2 Spot Instance?

An Amazon EC2 Spot Instance allows users to access unused EC2 computing capacity at significantly discounted prices (up to 90% less than On-Demand prices).

**Key Points:**
- Cost-effective option for running applications.
- Uses unused EC2 capacity available with AWS.
- AWS can interrupt Spot Instances when it needs the capacity back.
- Suitable for flexible and fault-tolerant workloads.
- Helps reduce cloud computing costs.

**Example:** Running background tasks, data processing, and testing applications using low-cost computing resources.

## 5. Practical: Launch an EC2 Spot Instance

### Step 1 – Open EC2 and Start the Launch Workflow

1. Log in to the **AWS Management Console**.
2. Search for **EC2** in the search bar.
3. Select **EC2** from the search results.
4. Navigate to **Instances** from the left-side menu.
5. Click on **Launch instances** to start creating a new EC2 instance.
<img width="1272" height="442" alt="image" src="https://github.com/user-attachments/assets/f8eb25cc-937a-467c-9156-bcfc37685598" />

### Step 2 – Enter an Instance Name and Select Ubuntu

1. Enter a suitable name for your EC2 instance in the **Name** field.
2. Navigate to the **Application and OS Images (Amazon Machine Image)** section.
3. Select **Ubuntu** as the operating system.
4. Choose the required Ubuntu Server version.
5. Verify that the selected AMI is correct.
<img width="1231" height="651" alt="image" src="https://github.com/user-attachments/assets/4d4ba551-c720-40c4-b922-dc91e00ea8b7" />

### Step 3 – Choose an Instance Type

1. Navigate to the **Instance type** section.
2. Select a suitable EC2 instance type from the available options.
3. For example, choose **t3.micro** based on your requirements.
4. Check the vCPUs and memory specifications.
5. Ensure that the selected instance type is eligible for Spot usage.
<img width="1246" height="356" alt="image" src="https://github.com/user-attachments/assets/f2855095-301c-4ef6-a22c-7bab894663e8" />

### Step 4 – Select a Key Pair and Configure Networking

1. Navigate to the **Key pair (login)** section.
2. Select an existing key pair or click **Create new key pair**.
3. Enter a suitable name for the key pair.
4. Select the key pair type and private key file format (.pem).
5. Click **Create key pair** and download the private key file securely.
6. Navigate to the **Network settings** section.
7. Select the required VPC and subnet.
8. Configure the firewall (security group) settings.
9. Allow SSH traffic (port 22) from your IP address for remote access.
10. Review the network configuration.

<img width="1211" height="216" alt="image" src="https://github.com/user-attachments/assets/7da30fbc-023b-40c7-8a3e-35e761f24c14" />

### Step 5 – Review Storage and Open Advanced Details

1. Navigate to the **Configure storage** section.
2. Review the default root volume size and storage type.
3. Keep the default storage settings or modify them based on your requirements.
4. Scroll down to the **Advanced details** section.
5. Expand Advanced details to access additional instance configuration options.
6. Locate the **Purchasing option** setting.

<img width="1267" height="722" alt="image" src="https://github.com/user-attachments/assets/a4a9d8e9-3d03-4e55-901e-c3a7d5f0f90e" />

### Step 6 – Select Spot as the Purchasing Option

1. Navigate to the **Advanced details** section.
2. Locate the **Purchasing option** setting.
3. Select the **Spot Instances** option.
4. Review the Spot Instance configuration.
5. Check the Spot pricing and interruption settings.
6. Verify that the Spot purchasing option is enabled.


<img width="1130" height="547" alt="image" src="https://github.com/user-attachments/assets/47f11830-59ab-403a-adb6-5957a362f905" />

### Step 7 – Review and Launch

1. Review all the EC2 instance configurations.
2. Verify the instance name, AMI (Ubuntu), and instance type.
3. Check the key pair and network settings.
4. Confirm the storage configuration.
5. Verify that the purchasing option is set to **Spot**.
6. Click the **Launch Instance** button.
7. Wait for AWS to process the launch request.
8. Check the EC2 Instances dashboard to verify the instance status.

<img width="610" height="667" alt="image" src="https://github.com/user-attachments/assets/14b4384b-ba23-43b6-a3ca-839273b7f9c6" />


## 6. Connecting to an EC2 Linux Instance Using SSH

SSH (Secure Shell) is a network protocol used to establish a secure and encrypted connection between a local computer and a remote Linux server.

To connect to an EC2 Linux instance, the following details are required:

- **Private Key:** The `.pem` file associated with the EC2 key pair.
- **Username:** For an Ubuntu AMI, the default username is `ubuntu`.
- **Public IP Address:** The public IPv4 address assigned to the EC2 instance.
- **Port:** SSH uses TCP port `22` by default. The security group must allow SSH traffic from the connecting IP address.

### Step 1: Navigate to the Key File Location

```bash
cd ~/Downloads
```

### Step 2: Set Private Key Permissions

```bash
chmod 400 aws.pem
```

This command restricts access to the private key.

### Step 3: Connect to the EC2 Instance

```bash
ssh -i aws.pem ubuntu@<public-ip>
```

Replace `aws.pem` with your private key filename and `<public-ip>` with your EC2 instance's public IPv4 address.

After a successful connection, the terminal displays the remote Ubuntu server prompt.

> **Security Note:** Never upload your `.pem` private key to GitHub or share it publicly.

---

## 7. Basic Linux Commands

Linux commands are used to navigate directories, manage files and perform operations through the terminal.

### 7.1 Directory Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -a` | Displays all files, including hidden files. |
| `ls -la` | Displays files with permissions and ownership details. |
| `cd ..` | Moves to the parent directory. |
| `cd .` | Refers to the current directory. |
| `cd` | Navigates to the user's home directory. |
| `cd ~` | Opens the home directory. |
| `man ls` | Displays the manual page for the `ls` command. |

**Note:** Hidden files in Linux usually start with a dot (`.`), such as `.bashrc` and `.ssh`.

### 7.2 Linux File System Directories

The Linux file system follows a hierarchical structure starting from the root directory (`/`).

| Directory | Description |
|---|---|
| `/` | Root directory of the Linux file system. |
| `/bin` | Contains essential command binaries. |
| `/boot` | Stores bootloader and kernel-related files. |
| `/dev` | Contains device files. |
| `/etc` | Stores system configuration files. |
| `/home` | Contains home directories of regular users. |
| `/root` | Home directory of the root user. |
| `/lib` | Contains essential shared libraries. |
| `/media` | Used for mounting removable devices. |
| `/mnt` | Used for temporarily mounting file systems. |
| `/opt` | Stores optional third-party software. |

### 7.3 Creating and Managing Files

| Command | Description |
|---|---|
| `touch file.txt` | Creates an empty file. |
| `mkdir folder` | Creates a new directory. |
| `cat file.txt` | Displays file contents. |
| `cp file1 file2` | Copies a file. |
| `mv file1 file2` | Moves or renames a file. |
| `rm file.txt` | Deletes a file. |
| `rmdir folder` | Removes an empty directory. |

### 7.4 Editing Files Using vi/vim

The `vi` or `vim` editor is used to create and modify files directly from the Linux terminal.

| Command / Key | Description |
|---|---|
| `vi file.txt` | Opens a file in the vi editor. |
| `i` | Enters Insert mode. |
| `Esc` | Returns to Command mode. |
| `:w` | Saves the file. |
| `:q` | Exits the editor. |
| `:wq` | Saves and exits. |
| `:q!` | Exits without saving changes. |

---

## 8. Linux File Permissions and chmod

Linux file permissions control who can read, write or execute files and directories.

There are three permission categories:

1. **User (u):** Owner of the file.
2. **Group (g):** Users belonging to the assigned group.
3. **Others (o):** All other users.

### 8.1 Permission Symbols

| Symbol | Meaning | Description |
|---|---|---|
| `r` | Read | Allows reading file contents. |
| `w` | Write | Allows modifying file contents. |
| `x` | Execute | Allows executing a file. |

Example:

```bash
-rwxr-xr-x
```

Explanation:

- `-` indicates a regular file.
- `rwx` represents owner permissions.
- `r-x` represents group permissions.
- `r-x` represents others' permissions.

For directories, the first character is `d`.

### 8.2 Symbolic Permission Method

Symbolic notation is used to add, remove or assign permissions.

| Symbol | Meaning |
|---|---|
| `u` | User / Owner |
| `g` | Group |
| `o` | Others |
| `a` | All users |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set permissions exactly |

**Example:**

```bash
chmod u-x file1
```

This command removes execute permission from the file owner.

### 8.3 Numeric (Octal) Permission Method

Linux also supports numerical values for assigning permissions.

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

**Example:**

```bash
chmod 744 file1
```

Explanation:

- `7 = 4 + 2 + 1` → Owner gets read, write and execute permissions.
- `4` → Group gets read permission.
- `4` → Others get read permission.

Result:

```bash
-rwxr--r--
```

---

## 9. Managing and Cleaning Up EC2 Spot Instances

Amazon EC2 Spot Instances provide access to unused AWS computing capacity at discounted prices. However, AWS can interrupt Spot Instances when it needs the capacity back.

During the practical session, we explored how to monitor and manage Spot Instance requests.

### Steps to Check Spot Requests

1. Log in to the AWS Management Console.
2. Navigate to **EC2 → Spot Requests**.
3. Review the available Spot requests.
4. Check the request type and current status.
5. Identify the associated EC2 instance.

### Common Spot Request States

| State | Description |
|---|---|
| Open | Request is waiting to be fulfilled. |
| Active | Request has been fulfilled. |
| Closed | Request is no longer active. |
| Cancelled | Request has been cancelled. |

### Cleanup Process for Persistent Spot Requests

1. Cancel the persistent Spot request.
2. Locate the associated running EC2 instance.
3. Terminate the instance separately.
4. Verify that the request is cancelled and the instance is terminated.

> **Important:** Cancelling a Spot request does not automatically terminate an already running instance. If a persistent request is not cancelled, it may become active again and launch another instance.

Always verify the request status and instance state before completing the practical session.

---

## 10. Key Learning Outcomes

By completing this training session, I learned to:

- Understand different EC2 pricing models, including On-Demand, Spot Instances, Reserved Instances and Savings Plans.
- Explain the benefits and limitations of Spot Instances.
- Explore the EC2 instance launch process and Spot purchasing options.
- Connect to an Ubuntu EC2 instance using SSH.
- Identify the key pair, public IP address, username and SSH port.
- Execute basic Linux commands for file and directory management.
- Understand the Linux file system structure.
- Edit files using the vi/vim editor.
- Understand Linux file permissions and their categories.
- Change permissions using symbolic and octal notation with `chmod`.
- Monitor, cancel and clean up persistent Spot Instance requests.

---

## 11. Conclusion

The Day 2 training session provided practical knowledge of Amazon EC2, Spot Instances, SSH connectivity and Linux fundamentals.

I gained experience with EC2 instance configuration, Spot request management and connecting to a remote Ubuntu server using SSH. I also learned essential Linux commands, file system navigation, file editing and permission management using `chmod`.

Additionally, I understood the importance of properly managing Spot requests and terminating associated instances to prevent unnecessary resource consumption.

Overall, this session helped strengthen my foundational knowledge of AWS cloud computing and Linux server administration.

---

## 12. Practical Documentation

This section contains the practical work and screenshots related to the Day 2 AWS training session.

**Topics Covered:**

- EC2 Spot Instance creation.
- Spot request configuration and monitoring.
- SSH connection to an Ubuntu instance.
- Linux commands and directory navigation.
- Linux file permissions and `chmod`.
- Spot Instance cleanup process.

**Technologies Covered:** AWS | Amazon EC2 | Linux | Ubuntu | SSH | GitHub





