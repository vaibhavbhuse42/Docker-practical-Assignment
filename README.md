# Docker Practical Assignment – README

## Student Details

* **Name:** Vaibhav Navnath Bhuse
* **Course:** Docker Practical
* **Assignment:** Hands-on Docker Practical

---

## Tools & Environment

* OS: Ubuntu / Windows with WSL
* Docker Version: Latest Stable
* Docker Hub Account: (your-username)

---

## Part 1: Practical-Based MCQs (Execution Proof)

> **Note:** All MCQs were answered after practical Docker execution.

### MCQ 1

**Answer:** B – The container was restarted, not recreated

📸 **Screenshot:** 

![](/img/Screenshot%20(155).png)

---

### MCQ 2

**Answer:** B – Application inside the container is listening on a different port

📸 **Screenshot:** Port mapping verification using docker ps

![](/img/Screenshot%20(156).png)

---

### MCQ 3

**Answer:** B – Images and containers are separate entities

📸 **Screenshot:** docker ps -a and docker images output

![](/img/Screenshot%20(157).png)

---

### MCQ 4

**Answer:** C – Image was not rebuilt

📸 **Screenshot:** File modified in container but missing in new container

---

### MCQ 5

**Answer:** C – Docker stats

📸 **Screenshot:** docker stats command output

![](/img/Screenshot%20(158).png)
---

### MCQ 6

**Answer:** B – The image is used by a running or stopped container

📸 **Screenshot:** Error message while deleting image in use

![](/img/Screenshot%20(159).png)

---

### MCQ 7

**Answer:** C – Other containers remain unchanged

📸 **Screenshot:** Multiple containers from same image

![](/img/Screenshot%20(161).png)

---

### MCQ 8

**Answer:** C – All filesystem changes made inside the container

📸 **Screenshot:** docker commit demonstration

![](/img/Screenshot%20(162).png)

![](/img/Screenshot%20(163).png)

---

### MCQ 9

**Answer:** B – Repository is private

📸 **Screenshot:** Docker Hub repository visibility

![](/img/Screenshot%20(164).png)

![](/img/Screenshot%20(165).png)
---

### MCQ 10

**Answer:** B – Containers persist unless explicitly removed

📸 **Screenshot:** docker ps -a after Docker service restart

![](/img/Screenshot%20(166).png)


---

## Part 2: Scenario-Based Practical

## Scenario 1: Modify Existing Image & Push to Docker Hub

### Steps Performed

1. Pulled official image from Docker Hub
2. Created and ran container
3. Accessed container using exec
4. Created directory and file with custom data
5. Committed container to new image
6. Tagged and pushed image to Docker Hub
7. Pulled image again and verified data

### Commands Used

```bash
docker pull ubuntu
docker run -it ubuntu /bin/bash
mkdir /data
cd /data
echo "Docker Practical" > info.txt
exit
docker commit <container_id> myuser/custom-image
docker push myuser/custom-image
```

📸 **Screenshots:**

* Running container
* File creation inside container
* Docker Hub image push

![](/img/Screenshot%20(168).png)

![](/img/Screenshot%20(165).png)

---

## Scenario 2: Create Image Using Dockerfile

### Dockerfile

```Dockerfile
FROM ubuntu
RUN apt update && apt install -y nginx
RUN mkdir /app && echo "Hello Docker" > /app/info.txt
CMD ["nginx", "-g", "daemon off;"]
```

### Steps

* Built image using Dockerfile
* Ran container
* Verified nginx and file existence

📸 **Screenshot:** Docker build, run & verification
![](/img/Screenshot%20(171).png)

---

## Scenario 3: Docker Compose

### docker-compose.yml

```yaml
version: '3'
services:
  web:
    image: nginx
    container_name: my_nginx
    ports:
      - "8080:80"
```

### Steps

* Started services
* Verified running containers
* Stopped and removed services

📸 **Screenshot:** docker-compose up & down
![](/img/Screenshot%20(174).png)

---

## Commands Summary (All Practical Commands)

### Basic Docker Commands

```bash
docker --version
docker images
docker ps
docker ps -a
docker pull ubuntu
docker run -it ubuntu /bin/bash
docker stop <container_id>
docker start <container_id>
docker rm <container_id>
docker rmi <image_id>
```

### Container Modification & Commit

```bash
docker exec -it <container_id> /bin/bash
mkdir /data
echo "Docker Practical Data" > /data/info.txt
cat /data/info.txt
docker commit <container_id> myusername/custom-image:latest
```

### Docker Hub Commands

```bash
docker login
docker tag myusername/custom-image:latest myusername/custom-image:v1
docker push myusername/custom-image:v1
docker pull myusername/custom-image:v1
```

### Dockerfile Commands

```bash
docker build -t myusername/dockerfile-image .
docker run -d -p 8080:80 myusername/dockerfile-image
```

### Docker Compose Commands

```bash
docker-compose up -d
docker-compose ps
docker-compose down
```

---

## Conclusion

In this Docker Practical Assignment, all tasks were performed through hands-on execution using Docker commands and tools. Practical-based MCQs were verified by real container operations. Advanced scenarios such as modifying existing images, creating images using Dockerfile, and managing containers with Docker Compose were successfully completed.

This assignment helped in understanding:

* Difference between Docker images and containers
* Data persistence behavior of containers
* Image creation, tagging, and publishing on Docker Hub
* Writing and building Dockerfiles
* Managing multi-container applications using Docker Compose

All required screenshots are attached, and the assignment is compiled into a single structured submission as per the given instructions.

---

✅ **Docker Practical Assignment Completed Successfully**
