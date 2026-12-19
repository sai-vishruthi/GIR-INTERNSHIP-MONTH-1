
# Day 11 – Dockerfile and Steps to Deploy

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 13 December 2026  
**Topic:** Dockerfile 

---

## By the end of this session, I learnt

- Understand why a Dockerfile is required.
- Understand the Docker image and container lifecycle.
- Learn important Dockerfile instructions.
- Create a custom Docker image for a Java Spring Boot application.
- Build and run an application using Docker.
- Deploy a Java application on an AWS EC2 instance.
- Verify Docker images, containers, application startup and port mapping.

## Topics Covered

**Dockerfile, FROM, LABEL, WORKDIR, COPY, RUN, EXPOSE, ENTRYPOINT, Docker Build, Docker Image, Docker Container, AWS EC2, Spring Boot, Maven and Application Ports.**

---

## 1. Introduction

A Dockerfile is a text file containing a set of instructions used by Docker to build a Docker image.

Instead of manually installing the required runtime and configuring the application every time, we define the environment and application packaging steps in a Dockerfile. Docker uses these instructions to create an image. A container is then started from that image.

### Why do we need a Dockerfile?

Without a Dockerfile, developers may need to repeat application setup steps manually on different machines. This can lead to differences in Java versions, dependencies, configurations and runtime environments.

A Dockerfile helps to:

- Automate application packaging.
- Maintain consistent and repeatable build steps.
- Package applications with the required runtime environment.
- Run the same image in different environments.
- Reduce manual configuration during deployment.

## 2. Docker Image and Container Lifecycle

The Docker image and container lifecycle consists of the following steps:

1. Prepare the Java Spring Boot project.
2. Create a Dockerfile.
3. Build a Docker image using `docker build`.
4. Verify the generated image using `docker images`.
5. Create and start a container using `docker run`.
6. Check running containers using `docker ps`.
7. Access the application through its mapped port.
8. Stop or remove the container when it is no longer required.

### Difference Between Docker Image and Container

| Docker Image | Docker Container |
|---|---|
| It is a packaged template used to create containers. | It is an instance created from a Docker image. |
| It is generally read-only. | It has a writable container layer. |
| Created using `docker build`. | Created and started using `docker run`. |
| Listed using `docker images`. | Running containers are listed using `docker ps`. |

## 3. Tools and Technologies Used

- **AWS EC2:** Cloud virtual machine used for application deployment.
- **Ubuntu:** Operating system running on the EC2 instance.
- **SSH:** Used to connect securely to the EC2 instance.
- **Java:** Programming language and runtime used by the application.
- **Spring Boot:** Java framework used to develop applications.
- **Maven:** Build automation tool used to compile and package Java applications.
- **Docker:** Platform used to build images and run containers.
- **Dockerfile:** Contains instructions for creating a custom Docker image.
- **Terminal / Nano:** Used to execute commands and edit the Dockerfile.

## 4. Practical: Manually Deploy the Java Application on EC2

The practical session covered the application deployment process and Dockerfile-based packaging using a Java Spring Boot project named `workshop_app`.

### Step 1 – Connect to the EC2 Instance

Connect to the Ubuntu EC2 instance from the local terminal using SSH.

<img width="1913" height="807" alt="image" src="https://github.com/user-attachments/assets/8c9a60a0-9b0e-47f0-97a7-4e0f77449ce7" />
<img width="1868" height="823" alt="image" src="https://github.com/user-attachments/assets/2d22f950-95a5-41db-a50b-8fb36cce2d8a" />


```bash
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the public IPv4 address of your EC2 instance.

**Explanation:**

- `chmod 400` restricts access to the private key file.
- `ssh` securely connects to the remote Ubuntu machine.
- `ubuntu` is the login username.
- `Aws.pem` is the private key file.

### Step 2 – Navigate to the Application Directory

Execute the following commands:

```bash
cd workshop_app
ls
```

The project directory contains files and folders similar to:

```text
workshop_app/
│
├── Dockerfile
├── Dockerfile-bad
├── Dockerfile-org
├── README.md
├── pom.xml
├── src/
└── target/
```

**Explanation:**

- `cd workshop_app` navigates to the application directory.
- `ls` displays the available files and folders.
- `pom.xml` contains Maven project configuration.
- `src/` contains the Java application source code.
- `target/` contains the Maven build output.

### Step 3 – Rename and Inspect Dockerfile Versions

Rename the existing Dockerfile to preserve the original copy.

```bash
mv Dockerfile Dockerfile-org
ls
```

Create or open a new Dockerfile:

```bash
nano Dockerfile
```

To display its contents:

```bash
cat Dockerfile
```

**Explanation:**

- `mv` is used to rename a file.
- `nano` opens a terminal text editor.
- `cat` displays the contents of a file.

### Step 4 – Select the Maven Base Image

Open Docker Hub and search for the official Maven Docker image.

Select the Maven image and identify the required Java version. The practical uses a Maven image based on Java 25 Alpine.

The selected base image is:

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

The base image provides Maven and the Java runtime required for the build process.

### Step 5 – Write the Dockerfile

Add the following instructions to the Dockerfile:

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Gurram Sai Vishruthi"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

**Note:** The maintainer label has been updated with your information. Keep the Maven image tag and JAR filename consistent with the actual project environment.

### Explanation of Dockerfile Instructions

**1. FROM**

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

- Specifies the base image for the Docker build.
- Provides Maven and Java 25.
- Acts as the starting point for creating the custom image.

**2. LABEL**

```dockerfile
LABEL maintainer="Gurram Sai Vishruthi"
```

- Adds metadata to the Docker image.
- Specifies the image maintainer.
- Helps identify and organize Docker images.

**3. WORKDIR**

```dockerfile
WORKDIR /App
```

- Creates or selects `/App` as the working directory.
- Subsequent commands execute from this directory unless changed.

**4. COPY**

```dockerfile
COPY . .
```

- Copies files from the build context into the image.
- The first dot represents the source directory.
- The second dot represents the destination working directory.

**5. RUN**

```dockerfile
RUN mvn clean package
```

- Executes commands during the image build process.
- `mvn` runs the Maven build tool.
- `clean` removes previous build output.
- `package` compiles, tests and packages the application.

**6. RUN – Copy the JAR File**

```dockerfile
RUN cp target/workshop-app.jar /App
```

- Copies the generated Spring Boot JAR file into `/App`.
- The filename must match the actual JAR generated by Maven.

**7. EXPOSE**

```dockerfile
EXPOSE 8081
```

- Documents the port used by the application inside the container.
- Does not automatically publish the port to the host system.
- Port publishing is performed using the `docker run -p` command.

**8. ENTRYPOINT**

```dockerfile
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

- Defines the main command executed when the container starts.
- `java` launches the Java runtime.
- `-jar` instructs Java to execute an executable JAR file.
- `workshop-app.jar` is the application file.

### Save and Exit Nano

Use the following keyboard shortcuts:

- Press `Ctrl + O` to save the file.
- Press `Enter` to confirm the filename.
- Press `Ctrl + X` to exit the editor.

Verify the Dockerfile:

```bash
cat Dockerfile
```

## 5. Build the Spring Boot Application and Docker Image

### Step 1 – Understand the Maven Build

The Dockerfile contains the following Maven command:

```bash
mvn clean package
```

Maven performs the following operations:

- Cleans previous build output.
- Compiles the Java source code.
- Runs the configured tests.
- Packages the application into a JAR file.

A successful Maven build displays:

```text
BUILD SUCCESS
```

The generated application artifact is:

```text
target/workshop-app.jar
```

### Step 2 – Build the Docker Image

Execute the following command from the directory containing the Dockerfile:

```bash
docker build -t workshop-app:v2 .
```

**Command Explanation:**

| Command | Meaning |
|---|---|
| `docker build` | Builds a Docker image. |
| `-t` | Assigns a name and tag to the image. |
| `workshop-app` | Image name. |
| `v2` | Image version tag. |
| `.` | Specifies the current directory as the build context. |

**Important:** The final dot (`.`) is required because it specifies the build context.

If the build command is entered without the build context, Docker may display:

```text
docker: 'docker build' requires 1 argument
```

Correct command:

```bash
docker build -t workshop-app:v2 .
```

During the build, Docker processes the Dockerfile instructions and downloads the required base image layers.

A successful build displays messages similar to:

```text
Successfully built <image-id>
Successfully tagged workshop-app:v2
```

This indicates that the Docker image was created successfully.

### Step 3 – List Docker Images

Execute:

```bash
docker images
```

This command displays all Docker images available locally.

Some images used during the practical include:

- `eclipse-temurin:21-jre-alpine`
- `hello-world:latest`
- `maven:4.0.0-rc-7-eclipse-temurin-25-alpine`
- `workshop-app:v1`
- `workshop-app:v2`

The important result is:

```text
workshop-app:v2
```

This represents the custom Docker image created during the session.

## 6. Run the Docker Container

### Method 1 – Run in Foreground Mode

Execute:

```bash
docker run workshop-app:v2
```

This starts the container and displays the Spring Boot application logs directly in the terminal.

The successful startup output contains messages similar to:

```text
:: Spring Boot :: (v3.5.16)

Tomcat started on port 8081 (http)

Started WorkshopApplication
```

This confirms that the Spring Boot application has started inside the Docker container.

Press `Ctrl + C` to stop a foreground container.

**Note:** This command does not publish port 8081 to the EC2 host. It is useful for checking application startup logs.

### Method 2 – Run in Detached Mode with Port Mapping

For browser access, execute:

```bash
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2
```

**Explanation:**

| Option | Meaning |
|---|---|
| `-d` | Runs the container in the background. |
| `--name workshop-app` | Assigns a readable name to the container. |
| `-p 8081:8081` | Maps EC2 host port 8081 to container port 8081. |
| `workshop-app:v2` | Specifies the Docker image. |

The port mapping format is:

```bash
-p HOST_PORT:CONTAINER_PORT
```

### Step 3 – Verify the Running Container

To list running containers:

```bash
docker ps
```

To list all containers, including stopped containers:

```bash
docker ps -a
```

To view application logs:

```bash
docker logs workshop-app
```

To continuously monitor the logs:

```bash
docker logs -f workshop-app
```

Press `Ctrl + C` to stop following the logs. This does not stop the detached container.

### Step 4 – Access the Application

If the application is running on port 8081 and the port is mapped correctly, open the following URL in a browser:

```text
http://<EC2-PUBLIC-IP>:8081
```

Replace `<EC2-PUBLIC-IP>` with your EC2 instance's public IPv4 address.

For browser access, configure the EC2 security group to allow inbound TCP traffic on port 8081. For safer testing, restrict the source to your own public IP address.

## 7. Inspect a Running Docker Container

Docker provides the `exec` command to access a running container.

First, check the container ID:

```bash
docker ps
```

Enter the running container:

```bash
docker exec -it <CONTAINER_ID> /bin/sh
```

Inside the container, execute:

```bash
ls
ls -a
ls -la
```

These commands display the files and directories inside the container.

Some application files include:

```text
Dockerfile
Dockerfile-bad
Dockerfile-org
README.md
pom.xml
src/
target/
workshop-app.jar
```

To exit the container shell:

```bash
exit
```

**Note:** The practical uses an Alpine-based image, so `/bin/sh` is generally available even when Bash is not installed.

## 8. Stop and Remove the Docker Container

To stop a detached container:

```bash
docker stop workshop-app
```

To remove the stopped container:

```bash
docker rm workshop-app
```

If the container was created without a custom name, find its ID first:

```bash
docker ps -a
```

Then execute:

```bash
docker stop <CONTAINER_ID>
docker rm <CONTAINER_ID>
```

To remove the Docker image after removing its containers:

```bash
docker rmi workshop-app:v2
```

These commands help manage Docker resources and clean up unused containers and images.

## 9. Complete Command Sequence – Quick Revision

The following commands summarize the main steps performed during the practical.

```bash
# Connect to EC2 from the local machine
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>

# Navigate to the application directory
cd workshop_app
ls

# Rename and edit the Dockerfile
mv Dockerfile Dockerfile-org
nano Dockerfile

# View Dockerfile contents
cat Dockerfile

# Build the Docker image
docker build -t workshop-app:v2 .

# List available images
docker images

# Run the application in foreground mode
docker run workshop-app:v2

# Run the application in detached mode with port mapping
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2

# Verify containers
docker ps
docker ps -a

# View application logs
docker logs workshop-app

# Access the running container
docker exec -it workshop-app /bin/sh

# Exit the container
exit

# Stop and remove the container
docker stop workshop-app
docker rm workshop-app
```

**Important:** The foreground and detached `docker run` commands are alternative ways to start the application. Do not run both using the same container name simultaneously. Stop the existing container before starting another one with the same name.

## 10. Key Takeaways

- A Dockerfile defines the instructions required to build a Docker image.
- `FROM` selects the base image.
- `LABEL` adds metadata to the image.
- `WORKDIR` specifies the working directory.
- `COPY` transfers files into the image.
- `RUN` executes commands during image building.
- `EXPOSE` documents the application port.
- `ENTRYPOINT` defines the command that starts the application.
- `docker build` creates a Docker image.
- `docker images` lists available images.
- `docker run` creates and starts a container.
- `docker ps` displays running containers.
- Port mapping makes container applications accessible through the host system.

## 11. Conclusion

In this session, I learned about Dockerfiles and their importance in application deployment. I understood the purpose of different Dockerfile instructions, including FROM, LABEL, WORKDIR, COPY, RUN, EXPOSE and ENTRYPOINT.

I also learned how to prepare a Java Spring Boot application using Maven, create a custom Docker image and run the application inside a Docker container.

Finally, I understood how Docker can be used with AWS EC2 to deploy Java applications and make them accessible through port mapping.

This session helped me gain practical knowledge of Docker, container management and application deployment as part of DevSecOps.
