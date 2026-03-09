# 🐳 The Ultimate Docker & Docker Compose Cheat Sheet

A quick-reference guide for everyday Docker commands, Dockerfile syntax, and Docker Compose operations.

---

## 📦 1. Image Commands (The Blueprints)
Images are the read-only templates used to create containers.

| Command | Description |
| :--- | :--- |
| `docker images` | List all locally stored images. |
| `docker pull <image>:<tag>` | Download an image from Docker Hub (e.g., `docker pull node:18`). |
| `docker build -t <name> .` | Build an image from a Dockerfile in the current directory (`.`) and tag it. |
| `docker tag <old_name> <new_name>`| Create a new tag (alias) for an existing image. |
| `docker push <username>/<image>` | Upload your local image to a registry like Docker Hub. |
| `docker rmi <image_id>` | Remove a specific image from your local system. |

---

## 🏃 2. Container Commands (The Running Apps)
Containers are the running, isolated instances of your images.

| Command | Description |
| :--- | :--- |
| `docker run <image>` | Create and start a container from an image. |
| `docker run -d <image>` | Run the container in the background (detached mode). |
| `docker run -p 80:3000 <image>` | Map host port 80 to container port 3000. |
| `docker run --name <name> <image>`| Assign a custom, memorable name to the container. |
| `docker ps` | List all currently **running** containers. |
| `docker ps -a` | List **all** containers (both running and stopped). |
| `docker start <container>` | Start an existing, stopped container. |
| `docker stop <container>` | Gracefully stop a running container. |
| `docker rm <container>` | Delete a stopped container. |
| `docker rm -f <container>` | Force-delete a container even if it is running. |

---

## 🔍 3. Debugging & Interacting
Commands to see what is happening inside your containers.

| Command | Description |
| :--- | :--- |
| `docker logs <container>` | Show the console output/logs of a container. |
| `docker logs -f <container>` | Follow the logs live (streaming). |
| `docker exec -it <container> sh` | Open an interactive terminal (`sh` or `bash`) inside a running container. |
| `docker top <container>` | Display the running processes inside a container. |

---

## 💾 4. Volumes & Networks
Volumes persist your data, and networks let containers talk to each other safely.

| Command | Description |
| :--- | :--- |
| `docker volume ls` | List all Docker volumes. |
| `docker volume create <name>` | Create a new managed volume for persistent data. |
| `docker run -v <vol>:<path> <image>`| Mount a named volume to a directory inside the container. |
| `docker network ls` | List all Docker networks. |
| `docker network create <name>` | Create a new custom bridge network. |
| `docker network inspect <name>` | View detailed info about a network (like container IP addresses). |

---

## 🧹 5. System & Cleanup (The Janitor)
Keep your hard drive clean and free of unused Docker data.

| Command | Description |
| :--- | :--- |
| `docker stats` | Show a live stream of container CPU and Memory usage. |
| `docker container prune` | Delete **all** stopped containers. |
| `docker image prune -a` | Delete **all** unused images. |
| `docker system prune` | **[CAUTION]** Delete all stopped containers, unused networks, and dangling images. |
| `docker system prune -a --volumes`| **[NUCLEAR]** Wipe absolutely everything that isn't currently running, including persistent data. |

---

## 📝 6. Dockerfile Reference
The essential instructions for writing a custom `Dockerfile`.

* **`FROM <image>`**: Defines the base OS or starting environment (Mandatory first step).
* **`WORKDIR <path>`**: Sets the default directory inside the container for subsequent commands.
* **`COPY <src> <dest>`**: Copies files from your local computer into the container.
* **`RUN <command>`**: Executes a terminal command *during the build process* (e.g., `npm install`).
* **`ENV <key>=<value>`**: Sets an environment variable inside the container.
* **`EXPOSE <port>`**: Documents which port the container listens on.
* **`CMD ["executable", "param"]`**: Defines the default command that runs *when the container starts*.

---

## 🐙 7. Docker Compose Commands
Managing multi-container applications using a `compose.yaml` file.

| Command | Description |
| :--- | :--- |
| `docker compose up` | Build (if needed), create, and start all containers defined in `compose.yaml`. |
| `docker compose up -d` | Start the containers in the background (detached). |
| `docker compose up --build` | Force a fresh rebuild of your custom images before starting. |
| `docker compose down` | Stop and remove all containers and networks created by `up`. |
| `docker compose down -v` | Stop, remove, **and delete all volumes** (wipes persistent data). |
| `docker compose logs -f` | View the combined, live streaming logs of all services. |
| `docker compose ps` | List the status of containers managed by the current compose file. |