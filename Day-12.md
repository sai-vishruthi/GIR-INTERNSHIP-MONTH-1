# Day 12 – Docker Image Management & Push

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 14 December 2026  
**Topic:** Docker Image Management and Push to Docker Hub

---

## Topics Covered

- Docker Images and Image Tags
- Docker Hub
- Docker Login
- Docker Tag
- Docker Push
- Docker Pull
- Listing Docker Images
- Removing Docker Images and Containers

---

## 1. Connect to the Linux EC2 Instance

First, launch an Ubuntu EC2 instance from the AWS Management Console.

Connect to the instance using SSH and your downloaded private key.

```bash
cd ~/Downloads
chmod 400 "Aws.pem"
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```

<img width="940" height="382" alt="image" src="https://github.com/user-attachments/assets/b4efcc54-05a1-45a3-a002-731acbe720eb" />
<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/e79b2dee-180c-437e-9602-15b8c1a1f64a" />
<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/d5894332-34be-4b2c-88c1-348591277c6d" />



Replace the public DNS and key filename with your own details.

**Screenshot:** Add your EC2 instance and SSH connection screenshots here.

## 2. Check the Available Docker Images

After connecting to the EC2 instance, execute the following command to view the Docker images available locally.

```bash
docker images
```

This command displays the repository name, tag, image ID, creation time and image size.

Another command used for the same purpose is:

```bash
docker image ls
```

**Screenshot:** Add your Docker images output screenshot here.

## 3. Understand Docker Image Names and Tags

A Docker image reference generally follows this format:

```bash
USERNAME/REPOSITORY_NAME:TAG
```

Example:

```bash
YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

- **Username:** Docker Hub account username.
- **Repository name:** Name of the image repository.
- **Tag:** Identifies a particular version of the image.

Tags help us maintain and identify different versions of Docker images, such as `v1`, `v2` and `latest`.

## 4. Create a Repository in Docker Hub

Docker Hub is a cloud-based platform used to store, share and distribute Docker images.

Steps:

1. Open https://hub.docker.com/
2. Sign in to your Docker Hub account.
3. Navigate to My Hub → Repositories.
4. Click on Create Repository.
5. Enter the repository name as `workshop-app`.
6. Select Public or Private visibility.
7. Create the repository.

A public repository allows other users to access the image, whereas a private repository restricts access.

**Screenshot:** Add your Docker Hub account and repository screenshots here.

## 5. Login to Docker Hub

To connect the EC2 terminal with Docker Hub, execute:

```bash
docker login -u YOUR_DOCKERHUB_USERNAME
```

Enter your Docker Hub Personal Access Token (PAT) when prompted for the password.

After successful authentication, the terminal displays:

```bash
Login Succeeded
```

A Personal Access Token provides secure authentication for Docker Hub.

**Screenshot:** Add your Docker login screenshot here.

## 6. Tag the Docker Image

Tagging is the process of assigning a repository name and version label to an existing Docker image.

Execute:

```bash
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

To verify the newly created tag, execute:

```bash
docker images
```

The image will now have a Docker Hub-compatible name.

**Note:** Tagging does not upload the image. It only creates another reference to the existing local image.

**Screenshot:** Add your Docker image tagging screenshot here.

## 7. Push the Docker Image to Docker Hub

The `docker push` command uploads a local Docker image to a Docker Hub repository.

Execute:

```bash
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

Docker uploads the image layers to the specified repository.

After successful completion, the terminal displays the uploaded layers and image digest.

**Screenshot:** Add your successful Docker push output screenshot here.

## 8. Verify the Image in Docker Hub

To confirm that the image was uploaded successfully:

1. Open Docker Hub.
2. Navigate to My Hub → Repositories.
3. Select the `workshop-app` repository.
4. Open the Tags section.
5. Verify that the `v2` tag is available.

This confirms that the Docker image has been successfully pushed to Docker Hub.

**Screenshot:** Add your Docker Hub repository verification screenshot here.

## 9. Pull the Docker Image

The `docker pull` command downloads a Docker image from Docker Hub to the local system.

Execute:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

After downloading, verify the image using:

```bash
docker images
```

The downloaded image will be displayed in the local image list.

**Note:** Pulling an image only downloads it. It does not automatically create or start a container.

**Screenshot:** Add your Docker pull command output screenshot here.

## 10. Removing Docker Containers and Images

Docker provides commands to stop and remove containers and delete images that are no longer required.

### A. List all containers

```bash
docker ps -a
```

This command displays both running and stopped containers.

### B. Stop a running container

```bash
docker stop CONTAINER_NAME_OR_ID
```

This stops the selected running container.

### C. Remove a container

```bash
docker rm CONTAINER_NAME_OR_ID
```

This removes the specified stopped container.

### D. Remove a Docker image

```bash
docker image rm IMAGE_NAME
```

Example:

```bash
docker image rm YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

This removes the selected image reference from the local system.

**Note:** Removing a local image does not delete the image stored in Docker Hub.

**Screenshot:** Add your Docker container and image removal screenshots here.

## 11. Important Docker Commands

| Purpose | Command |
|---|---|
| List images | `docker images` |
| Login to Docker Hub | `docker login` |
| Tag an image | `docker tag` |
| Push an image | `docker push` |
| Pull an image | `docker pull` |
| List containers | `docker ps -a` |
| Stop a container | `docker stop` |
| Remove a container | `docker rm` |
| Remove an image | `docker image rm` |

## 12. Practical Workflow Summary

The following commands represent the overall Docker image management workflow:

```bash
# 1. View local Docker images
docker images

# 2. Login to Docker Hub
docker login -u YOUR_DOCKERHUB_USERNAME

# 3. Tag the image
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 4. Verify the image tag
docker images

# 5. Push the image
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 6. Pull the image
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2

# 7. View all containers
docker ps -a
```

## 13. Learning Outcomes

By the end of this session, I learned:

- How to view and manage Docker images.
- The purpose of Docker image repositories and tags.
- How to authenticate with Docker Hub.
- How to tag an existing Docker image.
- How to upload images using the `docker push` command.
- How to download images using the `docker pull` command.
- How to verify uploaded images in Docker Hub.
- How to stop and remove Docker containers.
- How to remove unnecessary local Docker images.

## Conclusion

In this session, I gained practical knowledge of Docker image management and Docker Hub integration. I learned how to tag, push, pull and manage Docker images using Linux terminal commands. This practical helped me understand how Docker images can be stored and shared through a centralized repository.
