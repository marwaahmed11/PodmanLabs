# Sprint 1: Docker Application Deployment Guide

## Requirements:
- Docker file for frontend (Don't use docker desktop/ docker compose)
- Docker file for backend
- Docker file for database
- Shell Script to build these docker files, tag them (backend-service:v1.0) and then push images to a registry (for example: docker hub)
- README file on GitHub to document the prerequisites and provide detailed, step-by-step instructions on how to set up and run the project

## MongoDB Database

### 1. Build the Database Image

You can either build your own database image or use the official MongoDB image.

```bash
cd database
docker build -t <image-name:tag> .
docker images
```

If the Dockerfile is **not in the current working directory**:

```bash
docker build -t <image-name:tag> -f <path-to-dockerfile> <build-context>
```

Example:

```bash
docker build -t mongodb:v2 .
```

### 2. Tag the Image

```bash
docker tag <image-name:tag> <repository/image-name:tag>
```

Example:

```bash
docker tag mongodb:v2 marwaahmed11/mongodb:v2
```

### 3. Push the Image to a Registry

Login to Docker Hub:

```bash
docker login docker.io
```

Push the image:

```bash
docker push marwaahmed11/mongodb:v2
```

### 4. Create a Docker Network

Create a custom network:

```bash
docker network create my-net
```

List available networks:

```bash
docker network ls
```

### 5. Create a MongoDB Container

```bash
docker run -d --name mongodb -p 27017:27017 --net my-net marwaahmed11/mongodb:v2
```

The container is connected to the `my-net` network.

### 6. Access the MongoDB Container

Open a shell inside the container:

```bash
docker exec -it mongodb /bin/bash
```

Check the MongoDB data directory:

```bash
ls -ltr /data/db
```

> `/data/db` is used by MongoDB to store database files.
>
> If the Dockerfile contains:
>
> ```dockerfile
> VOLUME ["/data/db"]
> ```
>
> Docker creates an **anonymous volume** unless a named volume or bind mount is explicitly specified.

You can check the volumes with:

```bash
docker volume ls
```

Access the MongoDB shell:

```bash
docker exec -it mongodb mongosh
```

Use the database:

```javascript
use todo-app
```

List databases:

```javascript
show dbs
```

Example output:

```text
admin      40.00 KiB
config     60.00 KiB
local      72.00 KiB
todo-app   72.00 KiB
```

Select the application database:

```javascript
use todo-app
```

List collections:

```javascript
show collections
```

Query the tasks collection:

```javascript
db.tasks.find().pretty()
```

---

# Backend — Express

## 1. Configure the MongoDB Connection

Go to the backend directory:

```bash
cd server
```

Edit `db.js`:

```bash
vi db.js
```

Make sure the backend uses the **MongoDB container name** as the hostname.

If both containers are connected to the same Docker network:

```javascript
"mongodb://mongodb:27017/todo-app"
```

The general format is:

```javascript
"mongodb://<db-container-name>:27017/todo-app"
```

For example, if the database container was created with:

```bash
docker run --name mongodb ...
```

then the connection should be:

```javascript
"mongodb://mongodb:27017/todo-app"
```

> **Important:** Do not use `localhost` for the MongoDB hostname from inside the backend container.
>
> `localhost` inside the backend container refers to the backend container itself, not the MongoDB container.


## 2. Build the Backend Image

```bash
cd server

docker build -t backend:v2 .

docker images
```

## 3. Tag and Push the Backend Image

Tag the image:

```bash
docker tag backend:v2 marwaahmed11/backend:v2
```

Push it to Docker Hub:

```bash
docker push marwaahmed11/backend:v2
```


## 4. Create the Backend Container

```bash
docker run -d --name backend -p 8088:8080  --net my-net marwaahmed11/backend:v2
```

## 5. Test the Backend

Using `curl`:

```bash
curl http://localhost:8088/api/tasks/ping
```

Or open the following URL in a browser:

```text
http://localhost:8088/api/tasks/ping
```
<img width="623" height="97" alt="image" src="https://github.com/user-attachments/assets/d8cba4ba-7904-4148-a86d-dc1090af6721" />

---

# Frontend — React

## 1. Go to the Frontend Services Directory

```bash
cd client/src/services
```

## 2. Configure the Backend URL

Edit `taskServices.js`:

```bash
vi taskServices.js
```

Make sure the frontend uses the correct backend URL:

```javascript
const apiUrl = "http://localhost:8088/api/tasks";
```

## 3. Build the Frontend Image

Go to the frontend directory:

```bash
cd client
```

Build the image:

```bash
docker build -t frontend:v2 .
```

## 4. Tag and Push the Frontend Image

```bash
docker tag frontend:v2 marwaahmed11/frontend:v2
```

Push to Docker Hub:

```bash
docker push marwaahmed11/frontend:v2
```

## 5. Create the Frontend Container

```bash
docker run -d --name frontend -p 8089:3000 --net my-net marwaahmed11/frontend:v2
```



The mapping is:

```text
Host port 8089 → Container port 3000
```


## 6. Verify the Application

You can test the application with:

```bash
curl http://localhost:8089/api/tasks
```
<img width="1381" height="747" alt="image" src="https://github.com/user-attachments/assets/0356be3f-c59b-43e1-9ef9-bc1b3f12e720" />


> Note: If the React application itself is served on port `3000`, the browser URL would normally be:
>
> ```text
> http://localhost:8089
> ```
>
> The `/api/tasks` endpoint is normally handled by the backend on port `8088`, unless your frontend development server is configured as a proxy.

---

## 7. Inspect the Frontend Container

Execute a command inside the container:

```bash
docker exec -it frontend ls -ltr /app
```

Example:

```text
total 1140
drwxrwxr-x    3 root root       4096 Jun  1 19:50 src
drwxrwxr-x    2 root root       4096 Jun  1 19:50 public
-rw-rw-r--    1 root root        869 Jun  1 19:50 package.json
-rw-rw-r--    1 root root    1140204 Jun  1 19:50 package-lock.json
-rw-rw-r--    1 root root       3382 Jun  4 18:49 README.md
-rw-rw-r--    1 root root        474 Aug 11 22:05 Dockerfile
drwxr-xr-x    1 root root       4096 Aug 11 22:26 node_modules
```

---

# Sprint 2: Dockerfile Best Practices

## Requirements:
- Create new docker image to reflect the newly added features for backend, frontend and push it to dockerhub with new version
- Create a docker compose file to build images and run containers

## 1. Multi-Stage Builds

Multi-stage builds allow you to separate the **build environment** from the **runtime environment**.

Example:

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build
```

A second stage can then contain only what is required to run the application.

Build the image:

```bash
docker build -t frontend:v2-multistage .
```

Check the image:

```bash
docker images
```

Run it:

```bash
docker run -d \
  --name frontend-test \
  -p 8099:3000 \
  --net my-net \
  frontend:v2-multistage
```

Test:

```text
http://localhost:8099
```

## 2. Use `&&` to Reduce Layers

Instead of:

```dockerfile
RUN npm install
RUN npm install react-scripts@3.4.1 -g
```

you can combine commands:

```dockerfile
RUN npm install && \
    npm install react-scripts@3.4.1 -g
```

This can reduce the number of image layers created by `RUN` instructions.

## 3. Squashing Layers

Docker can squash image layers during the build:

```bash
docker build -t frontend:v2-squashed --squash .
```

> `--squash` availability depends on the Docker builder/version being used.

## 4. Image Versioning

One common way to version container images is **Semantic Versioning (SemVer)**.

The format is:

```text
MAJOR.MINOR.PATCH
```

### MAJOR

Backward-incompatible changes.

```text
1.0.0 → 2.0.0
```

Example:

- Removed an API or Changed an existing API in an incompatible way

### MINOR

Backward-compatible feature additions.

```text
2.1.0 → 2.2.0
```

Example:

- Added a new endpoint or Added a new feature

### PATCH

Backward-compatible bug fixes.

```text
2.2.1 → 2.2.2
```

Example:

- Fixed a crash /typo/ bug
  
## 5. Docker Volumes

Docker provides several ways to persist data.

## 1. Anonymous Volume

Example:

```dockerfile
VOLUME ["/data/db"]
```

Docker automatically creates a volume with an automatically generated name.

Check volumes:

```bash
docker volume ls
```
## 2. Named Volume

Create a named volume:

```bash
docker volume create mongodb-data
```

Run MongoDB:

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  --network my-net \
  -v mongodb-data:/data/db \
  mongo:7.0-jammy
```

Here:

```text
mongodb-data → /data/db
```

`mongodb-data` is a **named volume**.

---

## 3. Bind Mount

A bind mount maps a directory from the host directly into the container.

Example:

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -v /home/user/mongodb:/data/db \
  mongo:7.0-jammy
```

The mapping is:

```text
Host                         Container

/home/user/mongodb  ───────► /data/db
```

## 6. Docker Secrets

Sensitive information such as database passwords should **not be hardcoded** inside a Dockerfile.

Avoid:

```dockerfile
ENV MONGO_PASSWORD=mysecretpassword
```

Instead, use a secret-management mechanism.

For Docker Compose, for example:

```yaml
services:
  mongodb:
    image: mongo:7.0
    secrets:
      - mongo_password

secrets:
  mongo_password:
    file: ./mongo_password.txt
```

The general principle is:

```text
Application
     │
     ├── Image
     │
     └── Secret
          │
          └── Database password
```

> **Best practice:** Keep passwords, API keys, tokens, and other credentials outside the Docker image and source code.

## Recommeded Videos 

### Docker for absolute beginners
- https://www.youtube.com/watch?v=zJ6WbK9zFpI
- https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ

### Docker compose
- https://www.youtube.com/watch?v=SXwC9fSwct8
