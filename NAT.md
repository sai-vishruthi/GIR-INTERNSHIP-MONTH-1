
# Day 14 – NAT (Network Address Translation)

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 16 December 2026  
**Topic:** NAT (Network Address Translation)

---

## 1. Introduction to NAT

NAT stands for Network Address Translation. It is a networking technique used to translate private IP addresses into public IP addresses and vice versa.

NAT allows devices in a private network to communicate with external networks, such as the internet, without assigning a public IP address to every device.

It is commonly used in cloud environments, routers and firewalls to manage network communication.

## 2. Why NAT is Required

NAT is required for the following reasons:

- **IP Address Conservation:** It reduces the need for multiple public IP addresses.
- **Internet Connectivity:** It allows private resources to access the internet.
- **Network Security:** It prevents direct inbound internet connections to private resources by default.
- **Private Network Communication:** It enables devices using private IP addresses to communicate with external networks.
- **Efficient IP Management:** It helps manage IP addresses within a network.

## 3. Working of NAT

NAT works by translating the source or destination IP address of network packets.

When a device in a private subnet wants to access the internet:

1. The device sends a request using its private IP address.
2. The NAT device receives the request.
3. NAT replaces the private source IP address with its own public IP address.
4. The request is forwarded to the internet.
5. The response returns to the NAT device.
6. NAT translates the destination back to the original private IP address.
7. The response is forwarded to the private device.

This process allows private instances to communicate with the internet.

## 4. Types of NAT

There are different types of Network Address Translation:

### A. Static NAT

Static NAT creates a one-to-one mapping between a private IP address and a public IP address.

Each private IP address is permanently associated with a specific public IP address.

### B. Dynamic NAT

Dynamic NAT maps private IP addresses to available public IP addresses from a predefined pool.

The public IP address is assigned dynamically whenever communication is required.

### C. PAT (Port Address Translation)

PAT is also known as NAT Overload.

It allows multiple devices in a private network to share a single public IP address by using different port numbers.

It is commonly used in home and office networks.

## 5. NAT in AWS

In Amazon Web Services (AWS), NAT allows instances in a private subnet to access the internet without allowing unsolicited inbound connections from the internet.

AWS provides NAT Gateway as a managed service for this purpose.

A NAT Gateway is generally placed in a public subnet and allows resources in private subnets to communicate with external networks.

## 6. NAT Gateway

NAT Gateway is an AWS networking service that enables instances in private subnets to connect to the internet or other external services.

It is managed by AWS and provides scalable network address translation.

### Features of NAT Gateway

- Allows outbound internet connectivity from private subnets.
- Prevents unsolicited inbound connections from the internet.
- Supports automatic scaling based on traffic requirements.
- Provides high availability within its Availability Zone.
- Reduces the need to assign public IP addresses to private instances.
- Supports monitoring through Amazon CloudWatch.

## 7. How NAT Gateway Works in AWS

The NAT Gateway works through route tables and network configuration.

1. A NAT Gateway is created in a public subnet.
2. An Elastic IP address is associated with the NAT Gateway.
3. The public subnet has a route to the Internet Gateway.
4. The private subnet route table is configured to send internet-bound traffic to the NAT Gateway.
5. Private EC2 instances send outbound requests through the NAT Gateway.
6. The NAT Gateway translates the private IP address and forwards the traffic.
7. Response traffic is translated and delivered back to the private instance.

## 8. Difference Between Internet Gateway and NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Connects a VPC to the internet. | Provides outbound internet access to private resources. |
| Supports communication in both directions, subject to security rules and routing. | Does not allow unsolicited inbound connections. |
| Used by resources in public subnets. | Generally placed in a public subnet. |
| Does not perform NAT for private instances. | Performs network address translation. |
| Does not require an Elastic IP for attachment to a VPC. | Requires an Elastic IP for a public NAT Gateway. |

## 9. Advantages of NAT

- Conserves public IP addresses.
- Provides internet access to private network resources.
- Improves network isolation.
- Simplifies network administration.
- Supports secure outbound communication.
- Helps protect private resources from unsolicited inbound connections.

## 10. Applications of NAT

NAT is commonly used in:

- AWS cloud networking.
- Home and office networks.
- Enterprise network infrastructure.
- Private subnet internet connectivity.
- Cloud-based application deployment.
- Network security and IP address management.

## 11. Practical Implementation
<img width="940" height="354" alt="image" src="https://github.com/user-attachments/assets/5ff15d29-b612-4d2d-9ff7-0995f4747a71" />
<img width="940" height="257" alt="image" src="https://github.com/user-attachments/assets/02ab0b1d-9fe2-4d75-a9ac-f3ec7f8c5b46" />
<img width="940" height="373" alt="image" src="https://github.com/user-attachments/assets/1908e3c3-492a-4ca1-8d47-34214d93971b" />
<img width="940" height="333" alt="image" src="https://github.com/user-attachments/assets/a2710de7-0cc7-451c-b1af-6810f7700b38" />
<img width="940" height="381" alt="image" src="https://github.com/user-attachments/assets/135e6a07-60c4-47e5-be9c-b1f295359a5b" />
<img width="940" height="398" alt="image" src="https://github.com/user-attachments/assets/15ca09fc-c5fb-4a0b-8193-e76845c178df" />
<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/1697f112-4896-4d92-870a-fc4289a844fb" />
<img width="940" height="397" alt="image" src="https://github.com/user-attachments/assets/b789a395-8353-462f-8336-9a0a053750c2" />
<img width="940" height="364" alt="image" src="https://github.com/user-attachments/assets/3a41a5de-3890-4d01-9c4b-fb4bc1ce3994" />
<img width="940" height="351" alt="image" src="https://github.com/user-attachments/assets/6f0110c0-5ea3-4d69-b900-07d2fd5effa3" />
<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/f07c9356-dc60-4d2d-9748-19b9396a7b12" />

<img width="940" height="281" alt="image" src="https://github.com/user-attachments/assets/e3b15018-23bf-4d3b-92a8-b3e28d9cd742" />
<img width="940" height="386" alt="image" src="https://github.com/user-attachments/assets/ec31a504-7186-44bf-82b9-1b531ae5d648" />
<img width="940" height="309" alt="image" src="https://github.com/user-attachments/assets/6f898f07-92e7-43da-83f5-eaf41f5d0d77" />
<img width="940" height="422" alt="image" src="https://github.com/user-attachments/assets/db0af8fb-e600-43c4-9c56-95f49514a5ac" />
<img width="940" height="396" alt="image" src="https://github.com/user-attachments/assets/de84cd84-0f85-4819-980a-1c07049cfc48" />
<img width="940" height="303" alt="image" src="https://github.com/user-attachments/assets/2a038a0f-a97c-4259-8b53-fe0ed9b0e038" />
<img width="940" height="374" alt="image" src="https://github.com/user-attachments/assets/6dccd9ae-20c7-4b1e-b769-b2b4d365d45e" />








## 12. Learning Outcomes

By the end of this session, I learned:

- The meaning and purpose of Network Address Translation.
- Why NAT is required in computer networks.
- How NAT translates private and public IP addresses.
- Different types of NAT, including Static NAT, Dynamic NAT and PAT.
- The role of NAT Gateway in AWS.
- How private subnet instances access the internet through NAT Gateway.
- The difference between NAT Gateway and Internet Gateway.
- The importance of NAT in cloud networking and security.

