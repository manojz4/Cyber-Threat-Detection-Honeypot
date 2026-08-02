# Docker Installation

## Overview

Docker was selected as the containerization platform for deploying the Cowrie SSH honeypot. Instead of manually installing Python packages and project dependencies, Docker provides an isolated and reproducible environment that simplifies deployment and management.

Docker Compose was used to define and manage the honeypot service through a single configuration file.

---

# Objectives

The objectives of this phase were:

- Install Docker Engine
- Install Docker Compose
- Verify Docker installation
- Verify Docker Compose installation
- Test Docker functionality
- Prepare the server for Cowrie deployment

---

# System Requirements

| Component | Details |
|-----------|---------|
| Operating System | Ubuntu Server 24.04 LTS |
| User | ubuntu |
| Internet Connection | Required |
| Privileges | Sudo |

---

# Step 1 – Update the System

Before installing Docker, the Ubuntu package index was updated to ensure the latest package information was available.

Command

```bash
sudo apt update
sudo apt upgrade -y
```

Purpose

- Updates package repository information.
- Installs the latest security updates.
- Reduces dependency-related installation issues.

---

# Step 2 – Install Required Packages

Docker requires several packages for secure repository management.

Command

```bash
sudo apt install -y \
ca-certificates \
curl \
gnupg \
lsb-release \
git
```

Purpose

- Enables secure package downloads.
- Provides tools required for Docker installation.
- Installs Git for project version control.

---

# Step 3 – Create Docker Keyring Directory

Docker packages are signed using GPG keys.

Command

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Purpose

Creates a secure directory for storing Docker's GPG key.

---

# Step 4 – Download Docker GPG Key

Command

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Purpose

Downloads Docker's official signing key and converts it into a format recognized by Ubuntu's package manager.

---

# Step 5 – Set Key Permissions

Command

```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Purpose

Allows the package manager to read the Docker signing key.

---

# Step 6 – Add Docker Repository

Command

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Purpose

Adds Docker's official repository to Ubuntu.

Using Docker's official repository ensures that the latest stable Docker packages are installed instead of older Ubuntu repository versions.

---

# Step 7 – Refresh Package Index

Command

```bash
sudo apt update
```

Purpose

Refreshes the package database after adding the Docker repository.

---

# Step 8 – Install Docker Engine

Command

```bash
sudo apt install -y \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```

Purpose

Installs:

- Docker Engine
- Docker CLI
- Container Runtime
- Buildx
- Docker Compose Plugin

---

# Step 9 – Verify Docker Installation

Command

```bash
docker --version
```

Example Output

```text
Docker version xx.xx.x
```

Verification

Confirms that Docker Engine has been successfully installed.

---

# Step 10 – Verify Docker Compose

Command

```bash
sudo docker compose version
```

Example Output

```text
Docker Compose version xx.xx.x
```

Verification

Confirms that Docker Compose is available for managing containers.

---

# Step 11 – Test Docker

Command

```bash
sudo docker run hello-world
```

Purpose

Downloads a small test image and executes it inside a container.

Successful execution confirms:

- Docker Engine is running.
- Images can be downloaded.
- Containers execute successfully.

Example Output

```text
Hello from Docker!
```

---

# Step 12 – Verify Running Containers

Command

```bash
sudo docker ps
```

Purpose

Displays active Docker containers.

At this stage no containers should be running because Cowrie has not yet been deployed.

---

# Docker Components Installed

| Component | Purpose |
|-----------|---------|
| Docker Engine | Runs containers |
| Docker CLI | Docker management |
| Containerd | Container runtime |
| Docker Buildx | Image building |
| Docker Compose | Multi-container management |

---

# Why Docker Was Used

Docker offers several advantages over manual software installation.

- Consistent deployment
- Simplified dependency management
- Easy backup and restoration
- Fast installation
- Isolation from the host operating system
- Reproducible environments
- Easy container updates

For this project, Docker significantly reduced the complexity of deploying the Cowrie honeypot.

---

# Verification Checklist

| Task | Status |
|-------|--------|
| System Updated | ✅ |
| Docker Repository Added | ✅ |
| Docker Installed | ✅ |
| Docker Compose Installed | ✅ |
| Docker Version Verified | ✅ |
| Hello World Executed | ✅ |

---

# Screenshots

Store screenshots in

```
screenshots/docker/
```

Capture

```
01-system-update.png

02-docker-version.png

03-docker-compose-version.png

04-hello-world.png

05-docker-ps.png
```

---

# Learning Outcomes

After completing this phase, the following skills were developed:

- Docker installation
- Repository management
- Container runtime understanding
- Docker Compose
- Linux package management
- Command-line administration

---

# Interview Questions

## Why did you use Docker instead of installing Cowrie directly?

Docker packages Cowrie and all required dependencies into a container. This simplifies deployment, avoids dependency conflicts, and makes the setup portable across systems.

---

## What is Docker Compose?

Docker Compose is a tool that defines and manages one or more Docker containers using a YAML configuration file. It enables consistent deployments with a single command.

---

## What is the purpose of the Hello World container?

The Hello World container verifies that:

- Docker is installed correctly.
- The Docker daemon is running.
- Images can be pulled from Docker Hub.
- Containers can execute successfully.

---

## What is Containerd?

Containerd is the container runtime responsible for creating, starting, stopping, and managing Docker containers.