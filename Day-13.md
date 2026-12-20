
# Day 13 – SonarQube: Code Quality Analysis

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 15 December 2026  
**Topic:** SonarQube – Code Quality Analysis  
**Tool:** SonarQube Community

## Overview

This session focused on understanding SonarQube and its role in improving software quality. We learned how SonarQube performs static code analysis to identify bugs, vulnerabilities, and code smells. The practical session involved using Docker, AWS EC2, SonarQube Community, and Maven to analyze a Java project.

## Learning Outcomes

- Understand the purpose of SonarQube.
- Learn how static code analysis works.
- Identify bugs, vulnerabilities, and code smells.
- Understand Quality Profiles and Quality Gates.
- Perform code analysis using Maven.

## 1. What is SonarQube?

SonarQube is a code quality and security analysis tool. It examines source code and identifies issues that may affect the quality, performance, security, and maintainability of an application.

## 2. Static Code Analysis

Static code analysis is the process of checking source code without executing the application. It helps developers identify coding mistakes and possible security problems.

**Benefits:**

- Detects coding issues early.
- Improves code quality.
- Helps maintain coding standards.
- Reduces technical debt.
- Supports secure software development.

## 3. Types of Issues in SonarQube

- **Bugs:** Coding errors that may cause incorrect application behaviour.
- **Vulnerabilities:** Security weaknesses that may put application data at risk.
- **Code Smells:** Coding practices that make the program difficult to maintain.
- **Security Hotspots:** Code sections that require manual security review.

## 4. Quality Profiles

A Quality Profile is a collection of rules used by SonarQube to analyze source code. It determines which rules are applied during code analysis.

## 5. Quality Gates

A Quality Gate is a set of conditions used to check whether a project meets the required quality standards. It checks factors such as bugs, vulnerabilities, code coverage, and code duplication.

## 6. Practical Implementation

### Step 1 – Start the AWS EC2 Instance

- Open the AWS Management Console.
- Navigate to the EC2 service.
- Select the created EC2 instance.
- Start the instance and connect to it using SSH.

<img width="1907" height="840" alt="image" src="https://github.com/user-attachments/assets/84d7f10f-23cb-41cb-8a73-0daa4a12ea79" />
<img width="1916" height="873" alt="image" src="https://github.com/user-attachments/assets/7969bc3a-70bf-433b-90a9-16c60b816310" />


### Step 2 – Configure the Security Group

- Open the security group associated with the EC2 instance.
- Navigate to the Inbound Rules section.
- Add a custom TCP rule.
- Enter port number `9000`.
- Allow access only from the required trusted IP address.
- Save the inbound rule.

<img width="1917" height="732" alt="image" src="https://github.com/user-attachments/assets/888219d2-607c-42c0-b741-a6a5bce35fa8" />

<img width="1917" height="710" alt="image" src="https://github.com/user-attachments/assets/e4b0c8c9-27c6-4c3f-ad08-14d691b4b497" />

### Step 3 – Download the SonarQube Docker Image

- Open the Docker Hub website.
- Search for the SonarQube Community image.
- Open the official SonarQube repository.
- Review the available Docker instructions.

### Step 4 – Start the SonarQube Container

Execute the following command in the terminal:

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

This command downloads the image if necessary and starts the SonarQube container in detached mode.

### Step 5 – Verify the Container

Execute:

```bash
docker ps
```

Check whether the SonarQube container is running.

### Step 6 – Access the SonarQube Dashboard

- Open a web browser.
- Enter the following URL:

```text
http://YOUR_EC2_PUBLIC_IP:9000
```

- Wait for the SonarQube login page to appear.

### Step 7 – Log in to SonarQube

- Open the SonarQube login page.
- Enter the initial administrator credentials.
- Log in to the dashboard.
- Change the default password when prompted.

### Step 8 – Create a Project

- Open the SonarQube dashboard.
- Select the option to create a new project.
- Enter the project name.
- Provide a unique project key.
- Complete the project creation process.

### Step 9 – Generate an Analysis Token

- Open the user account settings.
- Navigate to the Security section.
- Generate a new project analysis token.
- Copy and securely store the token.

### Step 10 – Configure the Project

- Open the Java project directory.
- Make sure the project contains the required Maven configuration file (`pom.xml`).
- Configure the SonarQube project key and server URL.
- Set the generated token securely as an environment variable.

### Step 11 – Run Maven Analysis

Execute the following command from the Java project directory:

```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=YOUR_PROJECT_KEY \
  -Dsonar.projectName="YOUR_PROJECT_NAME" \
  -Dsonar.host.url=http://YOUR_EC2_PUBLIC_IP:9000 \
  -Dsonar.token="$SONAR_TOKEN"
```

This command builds the project and sends the source code analysis results to SonarQube.

### Step 12 – Check the Analysis Results

- Open the SonarQube dashboard.
- Select the created project.
- Navigate to the project overview.
- Check the analysis results.
- Review the bugs, vulnerabilities, and code smells reported by SonarQube.

### Step 13 – Identify and Fix Code Issues

- Open the Issues section.
- Select an issue to view its description.
- Identify the affected source code.
- Open the corresponding file in the editor.
- Correct the coding issue.
- Save the updated source code.

### Step 14 – Run the Analysis Again

- Return to the project directory in the terminal.
- Execute the Maven analysis command again.
- Wait for the analysis to complete.
- Refresh the SonarQube dashboard.
- Check whether the identified issues have been resolved.

### Step 15 – Review the Quality Gate

- Open the project dashboard.
- Check the Quality Gate status.
- Review the conditions that passed or failed.
- Verify the final code quality analysis results.

## 7. Reading Analysis Results

After completing the analysis, review the following sections:

- **Issues:** Displays the problems detected in the source code.
- **Bugs:** Shows potential coding errors.
- **Vulnerabilities:** Identifies security weaknesses.
- **Code Smells:** Displays maintainability-related issues.
- **Security Hotspots:** Shows code that requires security review.
- **Quality Gate:** Displays whether the project meets the configured quality conditions.

## 8. Good Practices

- Keep SonarQube tokens and passwords confidential.
- Avoid storing credentials in GitHub repositories.
- Fix identified bugs and security vulnerabilities.
- Follow coding standards.
- Review Quality Gate results regularly.
- Run code analysis after making changes.

## 9. What I Learned

I learned how SonarQube helps improve software quality through static code analysis. I understood different types of code issues, Quality Profiles, and Quality Gates. I also learned how to run SonarQube using Docker, access its dashboard, configure a Java project, perform Maven analysis, and review the reported issues.
