# Day 10 – Docker Fundamentals & Docker Run

**Name:** Gurram Sai Vishruthi\
**Student ID:** STU-00038\
**Course:** B.Tech – Computer Science and Engineering\
**Internship Domain:** DevSecOps\
**Organization:** GIR Technologies\
**Date:** 12 December 2026\
**Topic:** Docker Fundamentals and Implementation
## By this class, I learnt:

- Understand the concept of Docker and containerization.
- Identify the differences between Docker images and containers.
- Execute Docker commands to create and manage containers.
- Learn about container ports and their lifecycle.
- Understand Docker architecture and its important components.
- Compare Docker containers with virtual machines.

## Focus:

`Docker Engine` · `Images` · `Containers` · `Docker Run` · `Port Mapping` · `Docker Architecture` · `Container Lifecycle`

---

## 1. What is a Container?

A **container** is an isolated environment used to run an application along with the files, libraries, and dependencies required by it. Containers share the host operating system kernel while maintaining separate application environments.

In simple words, containers allow applications to run consistently without installing all their dependencies directly on the host computer.

## 2. What is Docker?

**Docker** is an open-source platform used to develop, package, distribute, and execute applications inside containers. It combines applications with their required dependencies to ensure consistent execution across different environments.

### Why do we use Docker?

- **Consistency:** Maintains a similar environment during development, testing, and deployment.
- **Isolation:** Keeps applications separated from one another.
- **Portability:** Allows applications to run across supported environments.
- **Efficiency:** Uses fewer resources compared to traditional virtual machines in many cases.
- **Repeatability:** Allows multiple containers to be created from the same image.
- **Deployment:** Makes application deployment easier and more reliable.

## 3. Docker Tools

- **Docker CLI:** Allows users to interact with Docker through terminal commands.
- **Docker Engine:** Provides the core functionality for building and running containers.
- **Docker Desktop:** Provides a graphical interface and Docker environment for supported operating systems.
- **Docker Hub:** A registry used to store, download, and share Docker images.
- **Docker Compose:** Helps manage applications that contain multiple services.
- **Dockerfile:** A file containing instructions to build a Docker image.

## 4. What is Docker Engine?

**Docker Engine** is the main technology responsible for building and running Docker containers. It follows a client-server architecture and manages container-related operations.

Its main components are:

1. **Docker Client:** Receives commands from the user through the Docker CLI.
2. **Docker Daemon (`dockerd`):** Runs in the background and manages containers, images, networks, and volumes.
3. **Docker REST API:** Provides communication between the Docker client and daemon.

Docker Engine also works with lower-level components such as `containerd` and `runc` to execute containers.

## 5. Docker Architecture

Docker uses a client-server architecture in which the client communicates with the Docker daemon through an API.

### How it works

1. The user enters a Docker command in the terminal.
2. Docker CLI sends the request to the Docker daemon.
3. The daemon checks whether the required image is available locally.
4. If the image is unavailable, Docker downloads it from a registry.
5. Docker creates a container using the image.
6. The container starts and executes the application.

**Remember:** Docker Hub is used for storing and sharing images, whereas Docker Daemon manages container operations.

## 6. What is a Docker Image?

A **Docker image** is a read-only template that contains the application files, libraries, dependencies, and configuration required to create a container.

Examples:

- `nginx` – Used for web server applications.
- `ubuntu` – Provides an Ubuntu-based Linux environment.
- `redis` – Used as an in-memory data store.
- `mysql` – Provides a MySQL database server.

Docker images can be created using a Dockerfile or downloaded from an image registry.

## 7. What is a Docker Container?

A **Docker container** is an executable instance of a Docker image. It provides an isolated environment in which an application can run.

An image acts as a template, whereas a container is created from that template. Multiple containers can be created using a single image.

### Image vs Container

| Docker Image | Docker Container |
|---|---|
| It is a read-only template. | It is an instance of an image. |
| Used to create containers. | Used to execute applications. |
| Stored locally or in a registry. | Managed by Docker Engine. |
| Multiple containers can use one image. | Each container has its own lifecycle. |

## 8. Docker vs Virtual Machine

Docker containers and virtual machines provide isolation for applications, but their working methods are different.

### Docker Containers vs Virtual Machines

| Docker Containers | Virtual Machines |
|---|---|
| Share the host OS kernel. | Run their own guest OS kernel. |
| Generally lightweight. | Generally require more resources. |
| Start quickly. | Usually take more time to boot. |
| Contain applications and dependencies. | Include a complete guest operating system. |
| Suitable for application deployment. | Suitable when a separate operating system is required. |

**Important:** Docker containers share the host operating system kernel, while virtual machines operate with their own guest operating systems.
# 9. Practical steps:

## Step 0 : Launch and Connect EC2 instance

<img width="1917" height="772" alt="image" src="https://github.com/user-attachments/assets/5df2242a-b0eb-47fb-8805-f83fd7274cdd" />


<img width="1917" height="938" alt="image" src="https://github.com/user-attachments/assets/010378d8-7aa8-4331-9064-91e441999c3e" />


<img width="1407" height="900" alt="image" src="https://github.com/user-attachments/assets/5a9e2ac1-d55e-4f4c-9d13-93ab0eacd36b" />

## Step-1 : Check Docker

<img width="1050" height="472" alt="image" src="https://github.com/user-attachments/assets/a0414c0c-14d2-4973-822f-f5a6f4cb2747" />


<img width="777" height="372" alt="image" src="https://github.com/user-attachments/assets/28fd2b90-a1e9-4a05-b415-ee276f350da9" />


<img width="837" height="561" alt="image" src="https://github.com/user-attachments/assets/709606bf-5fba-48be-8f84-c95488e76a7a" />

### Step 2 — Download an Image

```bash
docker pull nginx
```

**Explanation:** Downloads the Nginx image from the default Docker registry.

### Step 3 — Check Available Images

```bash
docker images
```

**Explanation:** Displays the downloaded Docker images available locally.

### Step 4 — Run a Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

**Explanation:**

- `docker run` – Creates and starts a container.
- `-d` – Runs the container in the background.
- `--name my-nginx` – Assigns a name to the container.
- `-p 8080:80` – Maps host port `8080` to container port `80`.
- `nginx` – Specifies the image used.

### Step 5 — Check Running Containers

```bash
docker ps
```

**Explanation:** Displays the currently running containers and their port details.

### Step 6 — Open the Application

Open the following address in a browser:

```text
http://localhost:8080
```

**Explanation:** Displays the Nginx welcome page if the container is running successfully.

### Step 7 — View Container Logs

```bash
docker logs my-nginx
```

**Explanation:** Displays the output and logs generated by the container.

### Step 8 — Enter the Container

```bash
docker exec -it my-nginx sh
```

**Explanation:** Opens an interactive shell inside the running container. Use `exit` to return to the host terminal.

### Step 9 — Stop the Container

```bash
docker stop my-nginx
```

**Explanation:** Stops the running container gracefully.

### Step 10 — Start the Container Again

```bash
docker start my-nginx
```

**Explanation:** Starts the previously stopped container.

### Step 11 — Restart the Container

```bash
docker restart my-nginx
```

**Explanation:** Stops and starts the existing container.

### Step 12 — Remove the Container

```bash
docker stop my-nginx
docker rm my-nginx
```

**Explanation:** Stops the container and removes it from the system.

### Step 13 — Remove the Image (Optional)

```bash
docker rmi nginx
```

**Explanation:** Removes the Nginx image from the local system if it is no longer required.

## 14. Troubleshooting Notes

- **Docker daemon error:** Check whether the Docker service is running.
- **Port allocation error:** Use another available port, such as `8081`.
- **Container stopped unexpectedly:** Check the container using `docker ps -a`.
- **Image not found:** Verify the image name and internet connection.
- **Docker command not found:** Check whether Docker is installed correctly.

## 15. Day 10 Summary

- Learned the basics of Docker and containerization.
- Understood Docker tools and Docker Engine.
- Studied Docker architecture and its components.
- Differentiated Docker images and containers.
- Compared Docker containers with virtual machines.
- Practised downloading images and running containers.
- Learned port mapping and container lifecycle.
- Practised basic Docker commands for container management.

## Commands Practised / Reference

| Command | Description |
|---|---|
| `docker --version` | Check Docker version |
| `docker version` | Display client and server information |
| `docker info` | Display Docker system information |
| `docker pull nginx` | Download Nginx image |
| `docker images` | List available images |
| `docker run hello-world` | Run a test container |
| `docker run -d --name my-nginx -p 8080:80 nginx` | Run Nginx container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs my-nginx` | View container logs |
| `docker exec -it my-nginx sh` | Enter container shell |
| `docker stop my-nginx` | Stop container |
| `docker start my-nginx` | Start container |
| `docker restart my-nginx` | Restart container |
| `docker rm my-nginx` | Remove container |
| `docker rmi nginx` | Remove image |

---

**Day 10 Completed – Docker Fundamentals & Docker Run**









