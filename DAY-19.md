
# **DAY-19: JENKINS INSTALLATION & SETUP**

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 23 December 2026


## 1. Introduction
Jenkins is an open-source automation server used to automate software development tasks such as building, testing, and deploying applications.

Jenkins is widely used in DevOps and DevSecOps to implement Continuous Integration (CI) and Continuous Delivery (CD).
## 2. Objectives
- To understand Jenkins installation and configuration.
- To install Jenkins on an Ubuntu server.
- To access Jenkins through a web browser.
- To complete the initial setup and configuration.
- To understand the Jenkins dashboard and its features.
## 3. Prerequisites
The following requirements are needed before installing Jenkins:
- Ubuntu operating system.
- 50gb+storage.
- 2 CPU  cores
- 4GB RAM
- Java 21 (JDK).
- Internet connection.
- Jenkins package repository.
- Web browser.
- Required server permissions.
## 4. Practical Implementation

## Step-1: click on launch instance
<img width="940" height="396" alt="image" src="https://github.com/user-attachments/assets/a03b00d4-2429-4e3b-9ee9-dac15b2d02a3" />

## Step-2: Name the instance and select ubuntu server
<img width="940" height="410" alt="image" src="https://github.com/user-attachments/assets/bdfa9037-8a19-4de4-9254-d95c53c98c95" />

## Step-3: Select instance type as m7i-flex-large
<img width="940" height="330" alt="image" src="https://github.com/user-attachments/assets/372e5169-cd07-4bc4-b149-752b60923b40" />

## Step-4: Select the key-pair
<img width="940" height="383" alt="image" src="https://github.com/user-attachments/assets/9c2085af-b3d6-490c-8510-124afa4439a0" />

## Step-5: Add security group rule for custom TCP give the port range as 8080
And change the configuration to 80GiB

<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/ce5741c2-5d22-47db-8312-3d3096973532" />

## Step-6: Now , click on launch instance
<img width="940" height="413" alt="image" src="https://github.com/user-attachments/assets/cc483a32-51f8-46c4-8ad9-bb28748f7e4d" />

## Step-7: Instance launched successfully
<img width="940" height="416" alt="image" src="https://github.com/user-attachments/assets/f1fed6ea-47c4-4982-8e7b-fd1dfa5b43d7" />

## Step-8: Connect the instance 
<img width="940" height="381" alt="image" src="https://github.com/user-attachments/assets/1c85ef8a-d22a-4268-90fc-03eb83309b7f" />

<img width="940" height="630" alt="image" src="https://github.com/user-attachments/assets/28c7439a-fe56-4757-9b03-8e9ebbdb7b26" />

## Step-9: See username and hostname
<img width="484" height="60" alt="image" src="https://github.com/user-attachments/assets/31d3a799-8a58-4be2-ae25-4e90f35b3e38" />

## Step-10 : Reconnect again to change the hostname
<img width="940" height="666" alt="image" src="https://github.com/user-attachments/assets/38c1f44f-dce9-4b43-8272-bedc9f642528" />

## Step-11: Sudo apt update
<img width="940" height="723" alt="image" src="https://github.com/user-attachments/assets/e91b5684-c305-471d-8f12-6e4acc75834d" />

## Step-12: Install java jdk-25 version
<img width="940" height="501" alt="image" src="https://github.com/user-attachments/assets/205db33d-473c-492e-b704-67ba708fefc2" />

## Step-13 Adding Jenkins Repository
<img width="940" height="229" alt="image" src="https://github.com/user-attachments/assets/ec7c9b1f-8a72-4410-b857-3ba10b942f0a" />

## Step-14: It will add Jenkins source file
<img width="940" height="30" alt="image" src="https://github.com/user-attachments/assets/0969109e-6719-4c1e-b7c2-67e28d615f4e" />

## Step-15: Once update and run Jenkins installation command
<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/8ee5f6e8-da2c-4702-b135-cea00d9ee7c4" />

## Step-16: Click on Installing Jenkins
<img width="940" height="422" alt="image" src="https://github.com/user-attachments/assets/d22dcc45-4d81-42be-b9d1-41d95ddfafed" />

## Step-17: Check status of Jenkins
<img width="940" height="198" alt="image" src="https://github.com/user-attachments/assets/21f7fd2d-d51d-49c2-8dbf-80afc96d5034" />

## Step-18: Go to secrets
<img width="940" height="584" alt="image" src="https://github.com/user-attachments/assets/03f2d30e-dc10-4b94-89e8-6dda23c0c2e4" />

## Step-19: Copy and paste the password here 
<img width="940" height="621" alt="image" src="https://github.com/user-attachments/assets/8666363a-718b-4c2a-93a0-0499e4ed942a" />

## Step-20: Click on suggested plugins
<img width="940" height="621" alt="image" src="https://github.com/user-attachments/assets/bc47b21e-4591-45f0-89d4-56ed2e5b34b5" />

## Step-21: Getting Installed
<img width="940" height="623" alt="image" src="https://github.com/user-attachments/assets/8dee654e-dd32-444a-99bd-513e0bd3a51e" />

## Step-22: Create First Admin User
<img width="940" height="617" alt="image" src="https://github.com/user-attachments/assets/3d6de380-f21e-4e87-8b9f-9871a1f93474" />

## Step-23: We will get the Jenkins-URL
<img width="940" height="618" alt="image" src="https://github.com/user-attachments/assets/a40450f8-499b-478b-8f48-a8d7e6bd3a32" />

## Step-24 Jenkins setup is ready
<img width="940" height="618" alt="image" src="https://github.com/user-attachments/assets/5c7c4461-fed9-424f-80cf-c4e2820b4984" />

## Step-25: In Jenkins dashboard click on New item and give a name
<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/108eb981-1d10-40f1-93c4-86ba1e71a3c9" />

## Step-26: Select item type as pipeline and click ok
<img width="940" height="437" alt="image" src="https://github.com/user-attachments/assets/21f8d920-e3e2-452c-9fe4-35da2a40792d" />

## Step-27: write the code here
<img width="940" height="483" alt="image" src="https://github.com/user-attachments/assets/01273e65-504b-4660-bc7d-10a141ede54d" />

## Step-28: Click on build now
<img width="940" height="418" alt="image" src="https://github.com/user-attachments/assets/22e0ee5a-cad0-4d22-b7c8-487df418ce20" />

## Step-29: Click on Console Output

<img width="940" height="383" alt="image" src="https://github.com/user-attachments/assets/e07625b3-1599-4602-b909-e2d79777f409" />

<img width="940" height="364" alt="image" src="https://github.com/user-attachments/assets/108070e7-81fa-4db2-a519-639745cf0245" />

## Step-30: Click on internship-pipeline
<img width="940" height="357" alt="image" src="https://github.com/user-attachments/assets/7e227ba9-c2d7-4d06-85fc-ce996ba2ab93" />

## Step-31: Click on manage-jenkins

<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/c6908f0a-861e-4597-b232-3b8719dc3240" />

## Step-32: Go to plugins
<img width="940" height="427" alt="image" src="https://github.com/user-attachments/assets/f2f520ad-4b0a-4d07-855c-1ae2f548bcd6" />

## Step-33: Click on installed plugins
<img width="940" height="427" alt="image" src="https://github.com/user-attachments/assets/c2405020-54bf-42bd-b7d2-dc0bd953e1d6" />

## Step-34: Go to available plugins and search for stage-view and click on it and install it
<img width="940" height="418" alt="image" src="https://github.com/user-attachments/assets/8a787d39-7ed8-4fde-9da1-fd72b12ca835" />

<img width="940" height="435" alt="image" src="https://github.com/user-attachments/assets/a6de25f2-70ae-4253-b6f2-6ab9fa905fff" />

## Step-35: Go to Jenkins
This is called Jenkins job .Click on internship-pipeline then you will get the pipeline
<img width="940" height="385" alt="image" src="https://github.com/user-attachments/assets/a95e9b01-82a9-4e9e-8aed-f9289c25af9f" />

<img width="940" height="400" alt="image" src="https://github.com/user-attachments/assets/07e414e2-e974-489b-8a7f-b1a0534cbb2b" />

## 7. Features of Jenkins

1. **Open Source:** Jenkins is freely available and can be used for automation.
2. **Continuous Integration:** Automatically integrates code changes from multiple developers.
3. **Continuous Delivery:** Automates the process of preparing applications for deployment.
4. **Plugin Support:** Provides various plugins to integrate with tools like Git, Maven, Docker, and SonarQube.
5. **Automated Testing:** Executes test cases automatically during the build process.
6. **Build Automation:** Automatically builds applications whenever code changes are detected.
7. **Web-Based Interface:** Provides a user-friendly dashboard to manage jobs and pipelines.
8. **Distributed Builds:** Supports running build tasks across multiple machines using agents.

## 6. Advantages of Jenkins

1. **Reduces Manual Work:** Automates repetitive software development tasks.
2. **Saves Time:** Speeds up the software build, testing, and deployment process.
3. **Early Error Detection:** Identifies coding and integration errors quickly.
4. **Easy Integration:** Integrates with different DevOps tools and technologies.
5. **Improves Productivity:** Helps developers focus more on coding rather than repetitive tasks.
6. **Flexible and Extensible:** Supports different programming languages and platforms.
7. **Community Support:** Has a large community that provides documentation, plugins, and support.
8. **Reliable Automation:** Helps maintain a consistent software development workflow.

## 7. Conclusion

In this practical session, Jenkins was successfully installed and configured on the Ubuntu server. The initial administrator password was retrieved, and the Jenkins setup process was completed through the web browser. This session provided practical knowledge of Jenkins installation, configuration, features, and advantages. It also helped in understanding how Jenkins automates software development activities and supports Continuous Integration and Continuous Delivery in DevOps and DevSecOps environments.

