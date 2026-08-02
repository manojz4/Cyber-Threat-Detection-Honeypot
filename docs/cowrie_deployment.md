# Cowrie Honeypot Deployment

## Overview

Cowrie is an open-source medium-interaction SSH and Telnet honeypot designed to detect, log, and analyze unauthorized access attempts. It emulates a Linux server, allowing attackers to interact with a fake shell while recording their activities for security analysis.

In this project, Cowrie was deployed inside a Docker container on Ubuntu Server to simplify installation, improve portability, and isolate dependencies.

---

# Objectives

The objectives of this phase were:

- Deploy a Docker-based Cowrie honeypot.
- Simulate an SSH server.
- Capture unauthorized login attempts.
- Record attacker interaction.
- Store logs for investigation.

---

# Why Cowrie?

Traditional SSH servers reject invalid login attempts.

Cowrie behaves differently.

Instead of immediately rejecting attackers, it:

- Presents a fake Linux shell.
- Allows interaction.
- Records attacker commands.
- Logs usernames and passwords.
- Generates attack evidence.

This provides valuable insight into attacker behaviour.

---

# Deployment Architecture

```

Docker Engine
│
└────────── Cowrie Container
│
SSH Port 2222
│
Attacker (Kali Linux)

```

---

# Project Directory

```

~/Cowrie-Docker

```

---

# Docker Compose Configuration

The deployment was managed using Docker Compose.

File

```

docker-compose.yml

```

Configuration

```yaml
services:
  cowrie:
    image: cowrie/cowrie:latest
    container_name: cowrie
    restart: unless-stopped

    ports:
      - "2222:2222"

    volumes:
      - cowrie-etc:/cowrie/cowrie-git/etc
      - cowrie-var:/cowrie/cowrie-git/var

volumes:
  cowrie-etc:
  cowrie-var:
```

---

# Pull Docker Image

Command

```bash
sudo docker compose pull
```

Purpose

Downloads the official Cowrie Docker image from Docker Hub.

---

# Deploy Cowrie

Command

```bash
sudo docker compose up -d
```

Purpose

Creates and starts the Cowrie container in detached mode.

---

# Verify Running Container

Command

```bash
sudo docker ps
```

Example Output

```text
CONTAINER ID

IMAGE

cowrie/cowrie:latest

STATUS

Up
```

Verification

Confirms that the Cowrie container is running successfully.

---

# Verify Honeypot Status

Command

```bash
sudo docker logs cowrie
```

Expected Output

```text
Ready to accept SSH connections
```

Verification

This confirms that:

- Cowrie started successfully.
- SSH service is active.
- Honeypot is waiting for attacker connections.

---

# SSH Honeypot

Cowrie listens on

```
TCP Port 2222
```

Port 2222 was selected instead of Port 22 to avoid conflicts with the Ubuntu Server's SSH service.

---

# Attack Simulation

The attacker machine was Kali Linux.

SSH Connection

```bash
ssh -p 2222 test@192.168.60.10
```

When prompted

```text
yes
```

Password

Any password can be entered.

Example

```text
password123
```

Cowrie presents a fake Linux shell.

Example

```text
test@server:~$
```

The attacker believes they are connected to a legitimate Linux server.

---

# Captured Information

Cowrie records

- Username
- Password
- Login Time
- Session Duration
- Commands Executed
- Source IP Address

This information assists in security monitoring and attacker analysis.

---

# Log Verification

View logs

```bash
sudo docker logs cowrie
```

Example

```text
New connection

Login attempt

Authentication attempt

Session closed
```

The generated logs provide evidence of attacker interaction.

---

# Docker Commands Used

Start

```bash
sudo docker compose up -d
```

Stop

```bash
sudo docker compose down
```

Restart

```bash
sudo docker restart cowrie
```

View Running Containers

```bash
sudo docker ps
```

View Logs

```bash
sudo docker logs cowrie
```

Follow Logs

```bash
sudo docker logs -f cowrie
```

---

# Security Benefits

Cowrie enables

- SSH attack detection
- Credential collection
- Attacker behaviour monitoring
- Security event logging
- Deception-based defense
- Incident investigation

---

# Why Docker Deployment?

The project initially attempted a manual Docker build using the latest Cowrie source code. During testing, compatibility issues prevented the container from starting correctly.

To ensure a stable deployment, the official Docker image was used.

Advantages

- Stable deployment
- Reduced installation complexity
- Automatic dependency management
- Faster setup
- Reliable updates

---

# Verification Checklist

| Task | Status |
|-------|--------|
| Docker Image Pulled | ✅ |
| Container Created | ✅ |
| Container Running | ✅ |
| SSH Port Active | ✅ |
| SSH Login Tested | ✅ |
| Logs Generated | ✅ |

---

# Screenshots

Store screenshots inside

```
screenshots/cowrie/
```

Capture

```
01-docker-compose.png

02-docker-pull.png

03-container-running.png

04-ready-to-accept-ssh.png

05-ssh-login-kali.png

06-cowrie-logs.png
```

---

# Learning Outcomes

This phase provided practical experience in

- Docker Container Deployment
- SSH Honeypot Configuration
- Linux Administration
- Cyber Deception
- Security Monitoring
- Attack Simulation
- Log Analysis

---

# Interview Questions

## What is a Honeypot?

A honeypot is a deliberately deployed decoy system designed to attract attackers, monitor their activities, and collect security intelligence without exposing production systems.

---

## Why was Cowrie selected?

Cowrie is an open-source SSH/Telnet honeypot that provides interactive attacker engagement while recording authentication attempts and commands executed during a session.

---

## Why use Docker instead of manual installation?

Docker simplifies deployment by packaging Cowrie and its dependencies into a portable container. This avoids dependency conflicts and enables consistent deployments.

---

## Why does Cowrie listen on Port 2222?

Port 22 is reserved for the Ubuntu Server's SSH service. Using Port 2222 avoids conflicts while allowing Cowrie to emulate an SSH service.

---

## What information does Cowrie capture?

Cowrie captures:

- Source IP Address
- Username
- Password
- Session Time
- Commands Executed
- Session Logs

This information supports security monitoring and attacker behaviour analysis.