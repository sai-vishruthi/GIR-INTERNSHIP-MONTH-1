
# Day 4 – AWS VPC and Networking Essentials

## Student and Internship Details

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 4 December 2026  
**Topic:** AWS VPC and Networking Essentials  
**Topics Covered:**
- VPC and Networking
- Subnets and CIDR
- Routing and Gateways
- Hands-on VPC Setup



## 1. What is a Network?

A network is a group of interconnected devices, such as laptops, mobile phones, and servers, that communicate and share information with one another.

- Devices communicate through network connections.
- Each device is identified using an IP address.
- IPv4 is one of the commonly used IP addressing formats.

## 2. What is Amazon VPC?

**Amazon Virtual Private Cloud (VPC)** is an isolated virtual network within an AWS account. It allows users to create and manage a logically separated network in the AWS Cloud.

### Core Components of VPC

- **Subnets:** Smaller network sections created inside a VPC. They can be public or private.
- **Route Tables:** Contain rules that determine where network traffic should be directed.
- **Internet Gateway (IGW):** Allows communication between a VPC and the internet when properly configured.
- **CIDR Blocks:** Define the range of IP addresses available within a VPC or subnet.

## 3. IPv4 and CIDR

An IPv4 address consists of four octets separated by dots. Each octet contains 8 bits and represents a value between 0 and 255.

Therefore, an IPv4 address contains:

**4 × 8 = 32 bits**

### What is CIDR?

CIDR stands for **Classless Inter-Domain Routing**. It is a method used to define IP address ranges using a prefix notation.

The formula to calculate the total number of IP addresses in a CIDR block is:

**2^(32 - n)**

Where `n` represents the CIDR prefix length.

### CIDR Examples

- **/24:** Contains 2^8 = 256 total IP addresses.
- **/26:** Contains 2^6 = 64 total IP addresses.

In this workshop:
- VPC CIDR block: `192.168.0.0/24`
- Each subnet CIDR block: `/26`
- Each `/26` subnet contains 64 total addresses.
- AWS reserves 5 IP addresses in every subnet, leaving 59 usable IP addresses.

**Important:** IP address counting continues into the next network after `.255`. For example, `192.168.0.255` is followed by `192.168.1.0`.

## 4. Subnet Plan Used in the Workshop

The workshop divides one `/24` VPC CIDR block into four `/26` subnets across two Availability Zones.

| Subnet Name | Type | CIDR Block | IP Address Range | Availability Zone |
|---|---|---|---|---|
| public-subnet-1 | Public | 192.168.0.0/26 | 192.168.0.0 – 192.168.0.63 | us-east-1a |
| public-subnet-2 | Public | 192.168.0.64/26 | 192.168.0.64 – 192.168.0.127 | us-east-1b |
| private-subnet-1 | Private | 192.168.0.128/26 | 192.168.0.128 – 192.168.0.191 | us-east-1a |
| private-subnet-2 | Private | 192.168.0.192/26 | 192.168.0.192 – 192.168.0.255 | us-east-1b |

### Important Points

- VPC CIDR: `192.168.0.0/24`
- Total VPC addresses: 256
- Number of subnets: 4
- CIDR block of each subnet: `/26`
- Total addresses per subnet: 64
- Usable addresses per subnet: 59

## 5. Public and Private Subnets

### Public Subnet

A public subnet is a subnet that has a route to an Internet Gateway through its associated route table.

The following configurations are required:

1. Attach an Internet Gateway to the VPC.
2. Add a default route `0.0.0.0/0` pointing to the Internet Gateway.
3. Associate the route table with the intended public subnets.
4. Ensure instances have the required public IP configuration and security permissions for internet communication.

**Important:** A subnet is not public simply because it is named a public subnet. Its route table configuration determines whether it is public.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

- Instances in private subnets are not directly accessible from the public internet through an Internet Gateway.
- Instances can communicate within the VPC using the local route, subject to security rules.
- A NAT Gateway can be configured when private instances need outbound internet access.

### Route Tables

A route table acts as a direction guide for network traffic.

- It contains routing rules called routes.
- Every VPC route table includes a local route for communication within the VPC.
- The public route table in this workshop contains a default route `0.0.0.0/0` pointing to the Internet Gateway.
- Private subnets should not be associated with this public route table.

## 6. Practical – Build a Custom VPC

The following steps explain how to create a custom VPC and configure its networking components using the AWS Management Console.

### Step 1 – Open the VPC Service

1. Sign in to the AWS Management Console.
2. Search for **VPC** in the search bar.
3. Open the Amazon VPC service.
4. The VPC dashboard provides access to:
   - Your VPCs
   - Subnets
   - Route Tables
   - Internet Gateways

### Step 2 – Create the VPC

1. Select **Create VPC**.
2. Choose **VPC only**.
3. Enter the VPC name as `myproject-VPC`.
4. Select manual IPv4 CIDR input.
5. Enter the CIDR block `192.168.0.0/24`.
6. Keep the remaining settings as instructed by the trainer.
7. Click **Create VPC**.

### Step 3 – Create and Attach an Internet Gateway

1. Open **Internet Gateways**.
2. Click **Create Internet Gateway**.
3. Enter the name `myproject-IGW`.
4. Click **Create Internet Gateway**.
5. Select the newly created gateway.
6. Open **Actions** and select **Attach to VPC**.
7. Choose `myproject-VPC`.
8. Click **Attach Internet Gateway**.

### Step 4 – Create Four Subnets

Create two public subnets and two private subnets using the CIDR plan provided in Section 4.

For each subnet:

1. Open **Subnets**.
2. Click **Create Subnet**.
3. Select `myproject-VPC`.
4. Enter the subnet name.
5. Enter the corresponding CIDR block.
6. Select the required Availability Zone.
7. Click **Create Subnet**.

Repeat the process for all four subnets.

### Step 5 – Create the Public Route Table

1. Open **Route Tables**.
2. Click **Create Route Table**.
3. Enter the name `myproject-public-RT`.
4. Select `myproject-VPC`.
5. Click **Create Route Table**.

### Step 6 – Add the Default Route to the Internet Gateway

1. Select `myproject-public-RT`.
2. Open the **Routes** tab.
3. Click **Edit Routes**.
4. Click **Add Route**.
5. Enter the destination as `0.0.0.0/0`.
6. Select the Internet Gateway `myproject-IGW` as the target.
7. Save the changes.

### Step 7 – Associate the Public Subnets

1. Open the **Subnet Associations** tab of the public route table.
2. Click **Edit Subnet Associations**.
3. Select `public-subnet-1`.
4. Select `public-subnet-2`.
5. Save the associations.

**Note:** The private subnets should not be associated with this public route table.

### Step 8 – Launch an Ubuntu EC2 Instance in a Public Subnet

The workshop uses an Ubuntu EC2 instance in `public-subnet-2`.

1. Open the **EC2** service.
2. Click **Launch Instance**.
3. Enter an instance name.
4. Select an **Ubuntu Server AMI**.
5. Choose an instance type according to the workshop instructions.
6. Select or create a key pair.
7. Under **Network Settings**, select `myproject-VPC`.
8. Select `public-subnet-2`.
9. Enable **Auto-assign Public IP**.
10. Configure the Security Group to allow the required SSH and HTTP traffic according to the trainer's instructions.
11. Review the storage and other settings.
12. Click **Launch Instance**.

### Step 9 – Verify the Instance and Connect

1. Wait until the EC2 instance reaches the **Running** state.
2. Select the instance.
3. Open its connection details.
4. Choose the SSH connection option.
5. Use the SSH command provided by the EC2 console.
6. Connect using the private key associated with the selected key pair.

**Security Reminder:** Never share your private key or upload the `.pem` file to GitHub.

## 7. Security and Verification Reminders

- Keep private subnets separate from the public route table.
- Allow only the inbound traffic required for the application or lab.
- Avoid leaving unnecessary inbound access open.
- Keep the EC2 private key secure.
- Verify that the public route table's default route points to the correct Internet Gateway.
- Verify that only the intended public subnets are associated with the public route table.
- If testing connectivity using ping, ensure that ICMP traffic is allowed in the Security Group.
- Remember that AWS Console layouts and labels may change over time.


  ## **8. Practical Step-by-Step Report**

### **Step 01 – Opening the VPC Service and Dashboard**

Open the AWS Management Console, search for the VPC service, and access the VPC dashboard.

<img width="1367" height="682" alt="image" src="https://github.com/user-attachments/assets/95f0ca21-d6a8-49ab-94f7-7d9d472a94de" />


### **Step 02 – Opening the VPC Dashboard**

View the VPC dashboard and explore the available networking resources, including VPCs, Subnets, Route Tables, and Internet Gateways.

<img width="1476" height="597" alt="image" src="https://github.com/user-attachments/assets/3ba34817-05a9-40c4-95d5-114a7d57f5f1" />


### **Step 03 – Creating the Custom VPC**

Click **Create VPC**, select **VPC only**, enter the VPC name, and configure the IPv4 CIDR block.
<img width="1231" height="742" alt="image" src="https://github.com/user-attachments/assets/43cd4533-ed9d-4fdd-b307-a89cd61dcf7a" />



### **Step 04 – Configuring VPC Details**

Enter the required VPC name and IPv4 CIDR range according to the workshop instructions.

<img width="1316" height="631" alt="image" src="https://github.com/user-attachments/assets/c380b0b2-5376-47e6-b416-5492d11e3c30" />


### **Step 05 – Reviewing VPC Settings**

Review the selected VPC configuration and verify the entered details before creating the VPC.

<img width="1826" height="512" alt="image" src="https://github.com/user-attachments/assets/5b751445-62d6-4e87-a39b-69fb3e581b20" />


### **Step 06 – Confirming VPC Creation**

Create the VPC and verify the successful creation message in the AWS Console.

<img width="1900" height="675" alt="image" src="https://github.com/user-attachments/assets/d8fef69a-988f-485e-84ea-abbf16ef5b97" />


### **Step 07 – Opening Internet Gateways**

Navigate to the **Internet Gateways** section from the VPC dashboard.

<img width="1892" height="586" alt="image" src="https://github.com/user-attachments/assets/38f90d82-b1b7-4df7-a263-d9c45782baf8" />


### **Step 08 – Viewing Internet Gateways**

Open the Internet Gateways page to view and manage the available gateways.

<img width="1612" height="427" alt="image" src="https://github.com/user-attachments/assets/1128eb47-a35a-4151-8a1c-3767fd3cb00b" />


### **Step 09 – Creating an Internet Gateway**

Click **Create Internet Gateway** and enter the required gateway name.

<img width="1912" height="647" alt="image" src="https://github.com/user-attachments/assets/29e6bcaa-492a-4830-b69f-b3b27ba3b671" />


### **Step 10 – Confirming Internet Gateway Creation**

Create the Internet Gateway and verify that it appears in the gateway list.

<img width="1902" height="515" alt="image" src="https://github.com/user-attachments/assets/51ab5f01-625b-4d49-a0b5-fbfc880f6496" />


### **Step 11 – Attaching the Internet Gateway**

Select the created Internet Gateway, choose **Attach to VPC**, select the custom VPC, and complete the attachment.

<img width="1907" height="441" alt="image" src="https://github.com/user-attachments/assets/bc46bf38-be2b-453b-a440-1c64b21573a0" />


### **Step 12 – Opening the Subnets Section**

Navigate to the **Subnets** section in the VPC dashboard.

<img width="1907" height="487" alt="image" src="https://github.com/user-attachments/assets/6aa26de0-d14a-4126-8fc9-9229031e4e40" />


### **Step 13 – Starting Subnet Creation**

Click **Create Subnet** to begin creating subnets inside the custom VPC.

<img width="1612" height="488" alt="image" src="https://github.com/user-attachments/assets/23d3b279-97aa-4561-86f1-8cfefae19b07" />


### **Step 14 – Configuring Subnet Details**

Select the custom VPC, enter the subnet name, choose the Availability Zone, and specify the IPv4 CIDR block.

<img width="1917" height="626" alt="image" src="https://github.com/user-attachments/assets/74a68ebd-7424-4d0f-bc04-ab981035d73c" />


### **Step 15 – Configuring Additional Subnet Details**

Enter the required configuration for the remaining subnets according to the subnet plan.

<img width="1897" height="582" alt="image" src="https://github.com/user-attachments/assets/dc091e6a-a98f-4d5d-a3f5-baa011332235" />


### **Step 16 – Adding the Remaining Subnets**

Add the additional public and private subnet entries with their respective CIDR blocks and Availability Zones.

<img width="1602" height="422" alt="image" src="https://github.com/user-attachments/assets/1d58369c-317d-4eea-8092-78257fa91751" />


### **Step 17 – Completing Subnet Creation**

Review the subnet configurations and complete the subnet creation process.

<img width="1745" height="592" alt="image" src="https://github.com/user-attachments/assets/99a4beb0-2622-4c57-b440-f201012cedf5" />

### **Step 18 – Checking the Created Subnets**

Open the Subnets page and verify the newly created subnets.
<img width="1640" height="245" alt="image" src="https://github.com/user-attachments/assets/7aa2b542-c6ab-41ae-9a81-09370448a30f" />


### **Step 19 – Verifying Subnet Details**

Check the subnet names, CIDR blocks, and Availability Zones in the subnet list.

<img width="1442" height="492" alt="image" src="https://github.com/user-attachments/assets/7f595814-2937-44db-bd2e-1fc96f3d0720" />



### **Step 20 – Creating the Route Table**

Navigate to **Route Tables** and click **Create Route Table**.

<img width="1547" height="667" alt="image" src="https://github.com/user-attachments/assets/d57345b2-fafd-4111-b09b-ef81b6e8f3c2" />


### **Step 21 – Naming the Route Table**

Enter the route table name and select the custom VPC.


<img width="1671" height="700" alt="image" src="https://github.com/user-attachments/assets/660c2682-ff3b-4f48-8e89-6c7cd946f29e" />


### **Step 22 – Confirming Route Table Configuration**

Review the route table name and selected VPC before creating it.

<img width="1917" height="397" alt="image" src="https://github.com/user-attachments/assets/daf4076f-2d9d-4f2d-9da9-23afc3be6b0e" />


### **Step 23 – Editing Route Table Routes**

Select the created route table and open the **Routes** tab.

<img width="1917" height="400" alt="image" src="https://github.com/user-attachments/assets/ae7cacba-6739-4c92-88ad-d211bf84cc91" />


### **Step 24 – Adding a New Route**

Click **Edit Routes** to configure the required network traffic route.

<img width="1907" height="582" alt="image" src="https://github.com/user-attachments/assets/9904edca-fbcc-4258-87cb-415645ef4977" />


### **Step 25 – Adding the Internet Gateway Route**

Add the destination `0.0.0.0/0` and select the created Internet Gateway as the target.

<img width="1916" height="607" alt="image" src="https://github.com/user-attachments/assets/7e6c34db-1e13-4b60-ad7d-a72d01a8d428" />


### **Step 26 – Saving the Internet Gateway Route**

Save the route configuration to enable internet routing for the associated public subnets.

<img width="1917" height="450" alt="image" src="https://github.com/user-attachments/assets/dcd4318a-c706-4183-988a-1e7cbd464921" />


### **Step 27 – Verifying Route Entries**

Open the Routes tab and verify that the default route points to the Internet Gateway.

<img width="1780" height="602" alt="image" src="https://github.com/user-attachments/assets/789bf38a-49b0-4a91-abb5-93b56e1205a3" />


### **Step 28 – Associating Subnets with the Route Table**

Open the **Subnet Associations** tab and choose **Edit Subnet Associations**.

<img width="1886" height="452" alt="image" src="https://github.com/user-attachments/assets/0b34f1c0-bb76-444d-a48f-146ebba7c417" />


### **Step 29 – Selecting Public Subnets**

Select the intended public subnets to associate them with the public route table.

<img width="940" height="192" alt="image" src="https://github.com/user-attachments/assets/71f4b5c3-a828-4cfd-a37c-188731b41e3f" />


### **Step 30 – Saving Subnet Associations**

Save the subnet associations and verify that the public subnets are successfully associated.
<img width="940" height="322" alt="image" src="https://github.com/user-attachments/assets/5c67d94c-bbbe-4f29-8f53-e38c5135f9cd" />



### **Step 31 – Opening the EC2 Service**

Navigate to the **EC2** service from the AWS Management Console.

<img width="940" height="214" alt="image" src="https://github.com/user-attachments/assets/7435e920-1e8c-40b0-952c-b30dbc015fe5" />


### **Step 32 – Viewing the EC2 Dashboard**

Open the EC2 dashboard to access the instance management options.

<img width="940" height="222" alt="image" src="https://github.com/user-attachments/assets/c44885f7-0463-4bc6-b099-2cff39955079" />


### **Step 33 – Starting the EC2 Launch Wizard**

Click **Launch Instance** to begin creating a new EC2 instance.

<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/7a8dbc2f-fc5d-4a67-b95b-6b449beda609" />


### **Step 34 – Entering the Instance Name**

Enter the required name for the EC2 instance.

<img width="940" height="288" alt="image" src="https://github.com/user-attachments/assets/2548f06b-fec6-46f9-9b20-7edfd96d645a" />


### **Step 35 – Choosing the Ubuntu AMI**

Select the Ubuntu Server Amazon Machine Image (AMI) from the available machine images.

<img width="940" height="257" alt="image" src="https://github.com/user-attachments/assets/ff9519d2-9890-4ac5-b2b7-247e96b34854" />


### **Step 36 – Confirming the Ubuntu AMI**

Verify that the required Ubuntu AMI is selected.
<img width="940" height="308" alt="image" src="https://github.com/user-attachments/assets/0c687bac-80f6-4746-98ab-830ed7f393af" />


### **Step 37 – Selecting the Instance Type and Key Pair**

Choose the required EC2 instance type and select or create a key pair.

<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/6ba28ef5-6ae3-4a1c-86d9-ff386dbc0dfd" />


### **Step 38 – Confirming Instance and Key Pair Details**

Review the selected instance type and key pair configuration.

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/1e624425-e967-4928-86b6-b649f5d2a79b" />


### **Step 39 – Configuring EC2 Network Settings**

Open the Network Settings section and select the custom VPC.

<img width="940" height="128" alt="image" src="https://github.com/user-attachments/assets/15c2edab-f7ee-4713-b022-53d58bcce8d3" />


### **Step 40 – Selecting the Public Subnet**

Choose the required public subnet for launching the EC2 instance.

<img width="940" height="360" alt="image" src="https://github.com/user-attachments/assets/28337bfd-55f5-4c7d-a84f-47c8ff745419" />


### **Step 41 – Confirming the Public Subnet**

Verify that the correct public subnet is selected under Network Settings.
<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/72afe06c-24c7-476a-995b-9d16a124380f" />

<img width="940" height="242" alt="image" src="https://github.com/user-attachments/assets/f818dd9b-909e-4bb1-b898-7e531a646df7" />


### **Step 42 – Enabling a Public IP Address**

Enable the **Auto-assign Public IP** option to assign a public IP address to the EC2 instance.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/1515683c-4fa3-4ecb-b803-773374f55b32" />


### **Step 43 – Reviewing Public IP Configuration**

Verify that the public IP assignment option is enabled.

<img width="940" height="482" alt="image" src="https://github.com/user-attachments/assets/2b4e8920-2555-4e0b-b900-88567c5eee96" />


### **Step 44 – Reviewing Storage and Launch Settings**

Review the storage configuration and other instance settings before launching.

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/5cfbfa4c-9adb-4ba4-b49d-842177d90428" />


### **Step 45 – Launching the EC2 Instance**

Click **Launch Instance** to start creating the virtual machine.

<img width="940" height="296" alt="image" src="https://github.com/user-attachments/assets/d8207243-eb1c-47fb-a8df-10168159fad6" />


### **Step 46 – Confirming Instance Launch**

Verify the successful instance launch notification in the AWS Console.

<img width="940" height="138" alt="image" src="https://github.com/user-attachments/assets/85520168-0f6c-4109-8f79-1c717d06a2b5" />


### **Step 47 – Checking the EC2 Instance**

Open the EC2 instance list and verify that the newly launched instance is available.

<img width="940" height="234" alt="image" src="https://github.com/user-attachments/assets/7cbd20f8-f6d0-441a-9bcb-851e32c6f901" />


### **Step 48 – Opening EC2 Connection Details**

Select the running instance and open the **Connect** page to view the available connection methods and SSH instructions.

<img width="940" height="307" alt="image" src="https://github.com/user-attachments/assets/2614d4d5-3a72-48e4-959f-a6e8ef75d44b" />


### **Step 49 – Stopping the EC2 Instance**

Navigate to the EC2 Instances page, select the instance, choose **Instance State**, and click **Stop Instance**. Verify that the instance enters the stopped state.
<img width="1600" height="377" alt="image" src="https://github.com/user-attachments/assets/9ba21ee9-023e-4761-87f3-fa3de214cef4" />


