# DAY-18: JENKINS THEORY
**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 22 December 2026  

## 1. Introduction to Jenkins

Jenkins is an open-source automation server widely used in DevOps and DevSecOps for automating the software development lifecycle. It helps developers automate tasks such as building, testing, and deploying applications.

Jenkins supports Continuous Integration (CI) and Continuous Delivery/Deployment (CD), which help improve software development efficiency, reduce manual work, and deliver applications faster.

## 2. What is Jenkins?

Jenkins is a Java-based automation tool that allows developers to automate repetitive tasks involved in software development.

It automatically builds and tests applications whenever developers make changes to the source code repository.

For example, when a developer pushes code to GitHub, Jenkins can automatically detect the changes, download the source code, build the application, execute tests, and prepare it for deployment.

Jenkins also supports integration with various tools such as Git, GitHub, Maven, Docker, and SonarQube through plugins.

## 3. Uses of Jenkins

Jenkins is used for the following purposes:

1. **Continuous Integration:** Automatically integrates code changes from multiple developers into a shared repository and runs builds and tests.

2. **Continuous Delivery:** Automates the process of building, testing, and preparing applications for release.

3. **Automated Testing:** Executes test cases automatically to identify errors and bugs.

4. **Automated Deployment:** Helps deploy applications to development, testing, and production environments.

5. **Build Automation:** Automatically compiles source code and generates application packages.

6. **Tool Integration:** Integrates with tools such as GitHub, Maven, Docker, and SonarQube.

7. **Security Testing:** Integrates security scanning tools into CI/CD pipelines to identify vulnerabilities during development.

8. **Time Saving:** Reduces repetitive manual tasks and improves software delivery speed.

   <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9944ebef-830c-40c9-8a75-cd71930da63f" />


   **Why Do We Need Automation?**

- Reduces repetitive manual work.
- Saves time and effort.
- Minimizes human errors.
- Improves software quality.
- Speeds up the development process.
- Ensures faster and reliable software delivery.

## 4. Jenkins Architecture

Jenkins follows a Controller-Worker architecture in which the Jenkins Controller manages the build process and Worker Nodes execute the assigned tasks. The controller communicates with worker nodes using SSH or JNLP.

### 1. Jenkins Controller Node
- Acts as the main server of Jenkins.
- Manages jobs and build processes.
- Controls worker nodes.
- Manages plugins, credentials, and configurations.
- Assigns tasks to worker nodes.

### 2. Plugins
- Extend Jenkins functionality.
- Help integrate Jenkins with external tools.

### 3. Jobs
- Define tasks to be performed by Jenkins.
- Include building, testing, and deploying applications.

### 4. Nodes
- Represent the machines connected to Jenkins.
- Execute assigned tasks.

### 5. Credentials
- Store authentication details securely.
- Used to connect with external systems.

### 6. Configurations
- Store Jenkins system settings.
- Manage the environment and build settings.

### 7. Jenkins Worker Nodes
- Execute tasks assigned by the controller.
- Perform build and testing operations.
- Can run on different operating systems such as Linux and Windows.

### 8. Agents
- Run on worker nodes.
- Execute the tasks assigned by the controller.

### 9. Executors
- Execute individual build tasks on agents.
- Multiple executors allow multiple tasks to run simultaneously.

### 10. Communication Protocols

**SSH (Secure Shell)**
- Used by Jenkins to connect to remote worker nodes securely.

**JNLP (Java Network Launch Protocol)**
- Allows worker agents to connect to the Jenkins controller.

### Conclusion
Jenkins architecture distributes work between the controller and worker nodes. The controller manages and schedules jobs, while worker nodes execute the assigned tasks. This improves build efficiency and supports distributed automation.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f70d3de7-5960-4809-b4c2-cad9836c0828" />


## 5. What is Continuous Integration (CI)?
Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever new code is added, automated builds and tests are performed to identify errors.

Example:
- Developer writes code.
- Developer pushes code to GitHub.
- Jenkins detects the changes.
- Jenkins builds the application.
- Jenkins runs automated tests.
## 6. What is Continuous Delivery (CD)?
Continuous Delivery is the process of automatically preparing and validating software so that it can be released whenever required.

The final production release generally requires manual approval.
## 7. What is Continuous Deployment?
Continuous Deployment is the process of automatically deploying every code change that successfully passes the required testing stages into the production environment.

## 8. Advantages of Jenkins
- Free and open-source tool.
- Saves development time.
- Reduces human errors.
- Supports multiple programming languages.
- Provides automated build and deployment.
- Supports integration with DevOps tools.
- Improves software delivery efficiency.
  
## 9. Jenkins Master (Controller)
Jenkins Master, now officially called the Jenkins Controller, is the main component responsible for managing and controlling the Jenkins environment.

Functions:
- Manages Jenkins jobs and pipelines.
- Schedules and assigns tasks to worker nodes.
- Manages plugins and configurations.
- Stores credentials securely.
- Monitors build execution and results.
- Communicates with worker nodes.
  ## 10. **Jenkins Tools**

Jenkins integrates with various DevOps tools to automate software development, testing, security scanning, and deployment.

| Tool          | Purpose                                   |
| ------------- | ----------------------------------------- |
| **Git**       | Version control system                    |
| **GitHub**    | Stores and manages source code            |
| **Maven**     | Builds Java applications                  |
| **Docker**    | Creates and manages containers            |
| **SonarQube** | Checks code quality and security issues   |
| **JDK**       | Provides the Java development environment |
| **JUnit**     | Performs automated unit testing           |
| **Ansible**   | Automates configuration and deployment    |

### **How Jenkins Works with These Tools**

1. GitHub stores the source code.
2. Jenkins fetches the code.
3. Maven builds the application.
4. JUnit runs automated tests.
5. SonarQube checks code quality.
6. Docker creates a container image.
7. Jenkins helps deploy the application.

**Conclusion:** Jenkins integrates with different DevOps tools to automate the complete CI/CD process.

## 11. What I learnt from the session

1. **Introduction to Jenkins**
2. **What is Jenkins?**
3. **Uses of Jenkins**
4. **Importance of Automation**
5. **Jenkins Architecture and Its Components**
6. **Jenkins Controller and Worker Nodes**
7. **Jenkins Agents and Executors**
8. **Continuous Integration (CI)**
9. **Continuous Delivery (CD)**
10. **Continuous Deployment**
11. **Advantages of Jenkins**
12. **Jenkins Tools and Integrations**


