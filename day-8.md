
# Day 8 – Spring Boot Application Deployment on EC2

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 10 December 2026  
**Topic:** Spring Boot Application Deployment on AWS EC2

---

## 1. Overview

This session focused on deploying a Java-based Spring Boot application on an Amazon EC2 instance. It covered the basic deployment process, preparing the server environment, generating an executable JAR file, and running the application on a cloud server.

The practical session explained how to connect to an EC2 instance, configure Java, transfer application files, and access the deployed application through a browser.

## 2. Learning Objectives

- Understand the concept of application deployment.
- Learn the basics of Java, Spring Boot, Maven, JAR files, and EC2.
- Understand the process of building a Spring Boot application.
- Configure an EC2 instance for application deployment.
- Connect to an EC2 instance using SSH.
- Transfer application files using SCP.
- Execute a Spring Boot application on a cloud server.
- Understand application ports and security-group rules.
- Test the deployed application and check application logs.

## 3. Introduction to Application Deployment

Application deployment is the process of making a software application available in an environment where users can access and use it.

During development, applications are usually executed on a local computer. Deployment moves the application to a server or cloud platform so that it can be accessed over a network.

In this practical, Amazon EC2 is used as the hosting environment for a Spring Boot application.

### Important Terminologies

| Term | Description |
|---|---|
| Java | Programming language used to develop applications. |
| Spring Boot | Java framework used to build stand-alone applications. |
| Maven | Tool used for project building and dependency management. |
| JAR | Java Archive file used to package application classes and resources. |
| EC2 | AWS service that provides virtual computing servers. |
| Port | Communication endpoint used by applications and network services. |
| Security Group | Virtual firewall that controls inbound and outbound traffic. |
| SSH | Secure protocol used to access a remote server. |
| SCP | Secure method of transferring files between computers. |

## 4. Spring Boot Application Deployment Workflow

The deployment process involves the following activities:

1. Prepare the Spring Boot project.
2. Check the Java and Maven versions.
3. Build the project using Maven.
4. Generate the executable JAR file.
5. Launch an EC2 instance.
6. Configure the EC2 security group.
7. Connect to the EC2 instance using SSH.
8. Install or verify the required Java runtime.
9. Transfer the JAR file using SCP.
10. Execute the Spring Boot application.
11. Access the application using the EC2 public IP address and application port.
12. Verify the application output and logs.

## 5. Understanding the Spring Boot Project Structure

A typical Spring Boot project created using Maven contains the following structure:

```text
spring-boot-demo/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── Application.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
├── pom.xml
└── mvnw
```

### Important Project Files

- **pom.xml:** Contains project information, dependencies, and Maven build configuration.
- **src/main/java:** Stores the Java source code.
- **src/main/resources:** Contains application configuration files and other resources.
- **application.properties:** Used to configure application settings, such as the server port.
- **mvnw:** Maven Wrapper script used to run Maven without requiring a separate Maven installation.

### Example of a Spring Boot Main Class

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

The `@SpringBootApplication` annotation enables Spring Boot application configuration and component scanning.

### Example of a REST Controller

```java
@RestController
public class HelloController {

    @GetMapping("/")
    public String home() {
        return "Spring Boot application is running!";
    }
}
```

This controller returns a text response when the root URL is accessed.

## 6. Understanding Application Ports

A port is a communication endpoint through which an application receives network requests.

Spring Boot uses port `8080` by default. The port can also be configured manually in the `application.properties` file.

```properties
server.port=8080
```

### Important Points

- Port 8080 is commonly used by Spring Boot applications.
- The application must be running and listening on the configured port.
- The EC2 security group must allow access to the application port.
- The browser URL must contain the correct public IP address and port.

**Note:** Opening a port in the security group alone does not start the application. The Spring Boot application must also be running on that port.

## 7. Building the Spring Boot Application

Before deployment, the Spring Boot project must be compiled and packaged into an executable JAR file.

Open the terminal and navigate to the project directory.

```bash
cd path/to/spring-boot-demo
```

Check the installed Java version:

```bash
java -version
```

Check the Maven version:

```bash
mvn -version
```

### Build Using Maven

If Maven is installed, execute:

```bash
mvn clean package
```

If the project includes Maven Wrapper, use:

```bash
./mvnw clean package
```

For Windows PowerShell, the Maven Wrapper command is:

```powershell
.\mvnw.cmd clean package
```

### Explanation

- **clean:** Removes previously generated build files.
- **package:** Compiles the source code, runs configured tests, and creates the application package.

After a successful build, the JAR file is generally generated inside the `target` directory.

Check the generated JAR file:

```bash
ls -lh target/*.jar
```

The actual JAR filename should be used in the deployment commands.

### Optional – Run the Application Locally

The application can be tested on the local computer before deployment.

```bash
java -jar target/<application-name>.jar
```

Open the following address in a browser:

```text
http://localhost:8080/
```

If the application responds successfully, it is ready for the next deployment steps.

Press `Ctrl + C` in the terminal to stop the application.

## 8. Launching an EC2 Instance

Amazon EC2 provides virtual servers that can be used to host applications.

### Steps to Launch an EC2 Instance

1. Sign in to the AWS Management Console.
2. Open the EC2 service.
3. Navigate to the Instances section.
4. Select **Launch instances**.
5. Enter an instance name, such as `spring-boot-demo`.
6. Select an appropriate operating system image.
7. Choose a suitable instance type.
8. Create or select an existing key pair.
9. Configure the network settings.
10. Create or select a security group.
11. Review the configuration and launch the instance.
12. Wait until the instance reaches the running state and passes its status checks.

### Security Group Inbound Rules

A security group controls the network traffic allowed to reach the EC2 instance.

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | Remote server access |
| Custom TCP | 8080 | Required client IP | Access to the Spring Boot application |

### Security Recommendations

- Allow SSH access only from trusted IP addresses whenever possible.
- Avoid exposing SSH port 22 to everyone.
- Never upload private `.pem` key files to GitHub.
- Do not expose passwords or AWS credentials in source code.
- Allow only the application ports required for the practical.
- Use HTTPS for production applications through an appropriate reverse proxy or load balancer.

## 9. Connecting to EC2 Using SSH

SSH (Secure Shell) is used to establish an encrypted connection between the local computer and a remote EC2 instance.

### Steps

1. Open Git Bash or PowerShell on the local computer.
2. Navigate to the folder containing the downloaded private key.
3. Set the required key-file permissions when using Git Bash.
4. Connect to the EC2 instance using its public IP address.

For Git Bash:

```bash
cd ~/Downloads
chmod 400 <key-file>.pem
```

Connect to an Ubuntu EC2 instance:

```bash
ssh -i <key-file>.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace the placeholders with the actual key filename and public IPv4 address.

**Note:** The default SSH username depends on the selected AMI. For Ubuntu, it is commonly `ubuntu`. Amazon Linux commonly uses `ec2-user`.

## 10. Installing or Verifying Java on EC2

A compatible Java runtime is required to execute the Spring Boot JAR file.

For an Ubuntu EC2 instance, first update the package information:

```bash
sudo apt update
```

Check whether Java is already installed:

```bash
java -version
```

If Java is missing, install the version required by the project.

For example, to install Java 17 runtime:

```bash
sudo apt install -y openjdk-17-jre
```

Verify the installation:

```bash
java -version
```

The Java version installed on EC2 must be compatible with the version used to build the Spring Boot project.

**Note:** The commands above are for Ubuntu. Amazon Linux uses a different package manager and installation commands.

## 11. Transferring the JAR File Using SCP

SCP (Secure Copy Protocol) is used to securely transfer files from the local computer to a remote server.

Open a new local terminal window and navigate to the directory containing the private key.

Use the following command:

```bash
scp -i <key-file>.pem \
target/<application-name>.jar \
ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

This command transfers the generated JAR file to the home directory of the Ubuntu user on EC2.

After transferring the file, connect to the EC2 terminal and verify it:

```bash
ls -lh ~/*.jar
```

The command displays the JAR files available in the EC2 user's home directory.

## 12. Running the Spring Boot Application on EC2

After transferring the JAR file and installing the required Java runtime, the application can be started on the EC2 instance.

Execute:

```bash
java -jar ~/<application-name>.jar
```

Replace the placeholder with the actual JAR filename.

Check the terminal output for successful application startup and confirmation that the embedded web server is listening on the configured port.

Keep the terminal session open while testing the application.

### Running the Application in the Background

For a temporary demonstration, the application can also be started in the background.

```bash
nohup java -jar ~/<application-name>.jar > app.log 2>&1 &
```

The command runs the application in the background and redirects its output to `app.log`.

To view the application logs:

```bash
tail -f app.log
```

To identify the Java process:

```bash
ps -ef | grep '[j]ava'
```

To stop the application, identify its correct process ID (PID) and execute:

```bash
kill <PID>
```

**Note:** Stop only the process belonging to your application. For production deployments, a service manager such as systemd is more suitable than `nohup`.

## 13. Testing the Deployed Application

After starting the application, open a browser on the local computer and enter:

```text
http://<EC2-PUBLIC-IP>:8080/
```

Replace the placeholder with the actual public IP address of the EC2 instance.

The application should return the response or webpage configured in the Spring Boot project.

### Troubleshooting Checklist

If the application is not accessible, verify the following:

- Is the EC2 instance running?
- Is the SSH connection successful?
- Is the correct Java version installed?
- Was the JAR file transferred successfully?
- Did the application start without errors?
- Is the application listening on the expected port?
- Does the security group allow inbound traffic on that port?
- Are the correct public IP address and endpoint being used?
- Is the application listening on an externally reachable network interface?

### Useful Troubleshooting Commands

Check Java:

```bash
java -version
```

Check the Java process:

```bash
ps -ef | grep '[j]ava'
```

Check listening network ports:

```bash
sudo ss -lntp
```

Check application logs:

```bash
tail -n 100 app.log
```

## 14. Important Commands for Revision

### Local Computer Commands

| Command | Purpose |
|---|---|
| `java -version` | Checks the Java version. |
| `mvn -version` | Checks the Maven version. |
| `mvn clean package` | Builds and packages the project. |
| `./mvnw clean package` | Builds using Maven Wrapper in Git Bash. |
| `ls -lh target/*.jar` | Lists generated JAR files. |
| `chmod 400 key.pem` | Restricts access to the private key. |
| `ssh -i key.pem ubuntu@IP` | Connects to an Ubuntu EC2 instance. |
| `scp -i key.pem file.jar ubuntu@IP:/home/ubuntu/` | Transfers a JAR file to EC2. |

### Ubuntu EC2 Commands

| Command | Purpose |
|---|---|
| `sudo apt update` | Updates package information. |
| `java -version` | Checks the installed Java version. |
| `sudo apt install -y openjdk-17-jre` | Installs Java 17 runtime if required. |
| `java -jar application.jar` | Runs the Spring Boot application. |
| `ps -ef \| grep '[j]ava'` | Displays the Java application process. |
| `sudo ss -lntp` | Displays listening network ports. |
| `tail -f app.log` | Displays application logs continuously. |

**Note:** Install Java only if it is missing, and always choose a version compatible with the project. The installation commands depend on the EC2 operating system.

## 15. Short Recap

**1. What is application deployment?**

Application deployment is the process of making an application available in a target environment for users or other systems.

**2. What is Spring Boot?**

Spring Boot is a Java framework that simplifies the development of stand-alone Spring applications.

**3. What is Amazon EC2?**

Amazon EC2 is an AWS service that provides virtual computing servers.

**4. What is a JAR file?**

A JAR file is a Java Archive used to package Java classes and resources. An executable Spring Boot JAR can also include application dependencies.

**5. What is Maven?**

Maven is a build automation and dependency-management tool used in Java projects.

**6. What does `mvn clean package` do?**

It removes previous build output, compiles the project, runs configured tests, and packages the application.

**7. What does `java -jar` do?**

It executes an application packaged in a JAR file using the Java runtime.

**8. What is port 8080?**

Port 8080 is commonly used as the default HTTP application port in Spring Boot.

**9. What is a security group?**

A security group is a virtual firewall that controls network traffic to and from AWS resources.

**10. What is SSH?**

SSH is a secure protocol used to access remote computers through a terminal.

**11. What is SCP?**

SCP is a secure file-transfer method used to copy files between local and remote computers.

**12. Why should the application port be allowed in the security group?**

The inbound rule allows network traffic from the configured source to reach the application.

**13. Why is Java required on EC2?**

Java provides the runtime environment needed to execute the Spring Boot JAR file.

**14. What is the difference between local execution and cloud deployment?**

Local execution runs the application on a developer's computer, whereas cloud deployment runs it on a cloud-hosted server such as EC2.

**15. How can application logs be checked?**

Application logs can be viewed directly in the terminal or by using commands such as `tail -f app.log`.

## 16. Practice Checklist

- [ ] Understand the application deployment process.
- [ ] Identify the files in a Spring Boot project.
- [ ] Check Java and Maven versions.
- [ ] Build the project and generate the executable JAR.
- [ ] Launch an EC2 instance.
- [ ] Configure the EC2 security group.
- [ ] Connect to EC2 using SSH.
- [ ] Install or verify a compatible Java runtime.
- [ ] Transfer the JAR file using SCP.
- [ ] Execute the application using `java -jar`.
- [ ] Test the application using the EC2 public IP and application port.
- [ ] Inspect application logs and troubleshoot errors.
- [ ] Stop the application and remove temporary access rules or resources when the practical is complete.

## 17. Final Learning Summary

On Day 8, I learned the basic procedure for deploying a Java Spring Boot application on an AWS EC2 instance. I understood how to build a project using Maven and generate an executable JAR file. I also learned how to prepare an EC2 instance, configure Java, connect through SSH, and transfer application files using SCP.

Furthermore, I understood the importance of application ports, security-group inbound rules, and checking application logs. This practical provided an understanding of deploying Java applications in a cloud environment.

---

**Day 8 Completed – Spring Boot Application Deployment on AWS EC2**
