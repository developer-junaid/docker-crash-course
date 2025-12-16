# 🐳 Docker Crash Course

A hands-on guide to Dockerizing a Frontend React App.

📺 **Learned from:** [JavaScript Mastery](https://youtu.be/H5FAxTBuNM8?si=4Faicc79aXotC6Wk)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-react--docker-blue?logo=docker)](https://hub.docker.com/r/developerjunaid/react-docker)

---

## 📝 Notes

![Docker Notes 1](docker-01.png)

![Docker Notes 2](docker-02.png)

---

## 📑 Table of Contents

- [Getting Started](#-getting-started)
- [Building & Running Images](#-building--running-images)
- [Working with Volumes](#-working-with-volumes)
- [Managing Containers](#-managing-containers)
- [Publishing to Docker Hub](#-publishing-to-docker-hub)
- [Docker Compose](#-docker-compose)

---

## 🚀 Getting Started

### Fetch and Run a Base Image

```bash
docker run -it ubuntu
```

This pulls the Ubuntu image and runs it in interactive mode.

---

## 🏗️ Building & Running Images

### Create a Docker Image

```bash
docker build -t hello-docker .
```

### List All Images

```bash
docker images
```

### Run an Image

```bash
docker run hello-docker
```

### Run with Interactive Shell

```bash
docker run -it hello-docker sh
```

### Run with Port Mapping

Expose Docker's internal ports to your host system:

```bash
docker run -p 5173:5173 react-docker
```

---

## 📂 Working with Volumes

Mount the container to your local codebase for live development:

```bash
docker run -p 5173:5173 -v "$(pwd):/app" -v /app/node_modules react-docker
```

| Flag                   | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| `-v "$(pwd):/app"`     | Mounts current directory to `/app` in container       |
| `-v /app/node_modules` | Preserves container's node_modules (avoids conflicts) |

> 💡 **Tip:** This is especially useful during development for hot-reloading.

---

## 🧹 Managing Containers

### List Running Containers

```bash
docker ps
```

### List All Containers (including stopped)

```bash
docker ps -a
```

### Remove All Inactive Containers

```bash
docker container prune
```

### Remove a Specific Container

```bash
docker rm <container_id>
```

Force remove a running container:

```bash
docker rm <container_id> --force
```

---

## 🌐 Publishing to Docker Hub

### Step 1: Login to Docker

```bash
docker login
```

### Step 2: Tag Your Image

```bash
docker tag react-docker developerjunaid/react-docker
```

### Step 3: Push to Docker Hub

```bash
docker push developerjunaid/react-docker
```

---

## 🎼 Docker Compose

Docker Compose simplifies multi-container workflows using a YAML configuration file.

### Initialize a New Project

```bash
docker init
```

Follow the interactive prompts to generate `Dockerfile` and `compose.yaml`.

### Build and Run with Compose

```bash
docker compose up
```

### Run in Detached Mode

```bash
docker compose up -d
```

### Stop and Remove Containers

```bash
docker compose down
```

---

## 📁 Project Structure

```
docker-crash-course/
├── hello-docker/        # Simple Node.js Docker example
├── react-docker/        # React app with manual Docker setup
├── react-docker-compose/ # React app with Docker Compose
└── Readme.md
```

---

## 📚 Quick Reference

| Command                                    | Description                      |
| ------------------------------------------ | -------------------------------- |
| `docker build -t <name> .`                 | Build an image                   |
| `docker run <image>`                       | Run a container                  |
| `docker run -p <host>:<container> <image>` | Run with port mapping            |
| `docker ps`                                | List running containers          |
| `docker images`                            | List images                      |
| `docker rm <id>`                           | Remove container                 |
| `docker rmi <image>`                       | Remove image                     |
| `docker compose up`                        | Start services from compose.yaml |
| `docker compose down`                      | Stop and remove services         |

---

<p align="center">
  Made with ❤️ while learning Docker
</p>
