# Cyber Threat Detection and Security Monitoring Using Honeypot and Canary Token Technology

## Project Overview

This project demonstrates a deception-based cybersecurity monitoring environment designed to detect and analyze unauthorized activities within an isolated virtual infrastructure. A Docker-based Cowrie SSH honeypot, Apache web server, and Canary Token-enabled decoy documents are deployed on an Ubuntu Server virtual machine, while Kali Linux is used to simulate attacker activities.

The primary objective is to study attacker behaviour, monitor unauthorized access attempts, and generate alerts when deceptive resources are accessed. The project provides practical exposure to security monitoring, attack detection, honeypot deployment, and deception technologies using open-source tools.

---

# Objectives

- Build an isolated cybersecurity lab using VMware Workstation Pro.
- Deploy a Docker-based Cowrie SSH honeypot.
- Capture unauthorized SSH login attempts and attacker interactions.
- Configure an Apache web server to host deceptive resources.
- Deploy Canary Token-enabled documents for real-time intrusion alerts.
- Simulate attacks using Kali Linux.
- Collect security events for monitoring and basic incident analysis.
- Document the complete deployment and testing process.

---

# Project Architecture

```
                    Windows Host
                          │
                  VMware Workstation
                          │
                 VMnet4 (Host-Only)
                   192.168.60.0/24
                          │
        ┌─────────────────┴─────────────────┐
        │                                   │
        │                                   │
 Ubuntu Server                      Kali Linux
192.168.60.10                    192.168.60.20
        │                                   │
        │                                   │
  Docker Engine                             │
        │                                   │
  ┌─────────────┐                           │
  │   Cowrie    │◄──── SSH Attack ──────────┘
  └─────────────┘
        │
  ┌─────────────┐
  │  Apache2    │◄──── HTTP Requests
  └─────────────┘
        │
  ┌─────────────┐
  │Canary Token │◄──── Document Access
  └─────────────┘
        │
    Email Alert
```

---

# Technologies Used

| Category | Technologies |
|----------|--------------|
| Virtualization | VMware Workstation Pro |
| Operating System | Ubuntu Server 24.04 LTS |
| Attacker Machine | Kali Linux 2025 |
| Container Platform | Docker, Docker Compose |
| Honeypot | Cowrie |
| Web Server | Apache2 |
| Deception Technology | Canary Tokens |
| Protocols | SSH, HTTP |
| Version Control | Git, GitHub |
| Operating Environment | Linux |

---

# Implemented Components

✅ VMware Virtual Lab

- Ubuntu Server Deployment
- Kali Linux Deployment
- Host-Only and NAT Network Configuration
- Static IP Configuration

---

✅ Docker Environment

- Docker Engine Installation
- Docker Compose Installation
- Container Verification
- Image Management

---

✅ Cowrie SSH Honeypot

- Docker-based Deployment
- SSH Honeypot Configuration
- Port Mapping (2222)
- SSH Login Capture
- Attacker Session Logging

---

✅ Apache Web Server

- Apache2 Installation
- Fake Employee Portal
- Decoy Document Hosting
- HTTP Access Logging

---

✅ Canary Tokens

- Microsoft Word Canary Token
- Decoy Document Deployment
- Email Alert Generation
- Unauthorized Document Access Detection

---

# Attack Demonstration

The project was validated by simulating attacks from a Kali Linux virtual machine.

### SSH Attack

```
ssh -p 2222 test@192.168.60.10
```

Cowrie captures:

- Username
- Password
- Login Attempts
- Session Information

---

### Web Access

```
http://192.168.60.10
```

The attacker accesses the fake employee portal and downloads a sensitive-looking document.

---

### Canary Token Detection

Opening the Canary Token document generates an email notification containing:

- Timestamp
- Public IP Address
- User Agent
- Token Identifier

---

# Repository Structure

```
Cyber-Threat-Detection-and-Security-Monitoring/
│
├── README.md
├── docker-compose.yml
├── .gitignore
│
├── docs/
│   ├── VMware_Setup.md
│   ├── Docker_Installation.md
│   ├── Cowrie_Deployment.md
│   ├── Apache_Setup.md
│   └── Canary_Token.md
│
├── screenshots/
│
└── diagrams/
```

---

# Screenshots

The repository includes screenshots demonstrating:

- VMware Virtual Machines
- Network Configuration
- Docker Installation
- Docker Containers
- Cowrie SSH Honeypot
- SSH Attack Simulation
- Apache Web Server
- Canary Token Email Alert

---

# Security Workflow

```
Attacker
    │
    ▼
SSH Connection
    │
    ▼
Cowrie Honeypot
    │
    ▼
Security Logs Generated
    │
    ▼
Attacker Browses Website
    │
    ▼
Apache Web Server
    │
    ▼
Downloads Decoy Document
    │
    ▼
Canary Token Triggered
    │
    ▼
Email Alert Generated
    │
    ▼
Security Investigation
```

---

# Learning Outcomes

This project provided practical experience in:

- Honeypot Deployment
- Docker Container Management
- Linux Server Administration
- Virtual Network Configuration
- Security Monitoring
- Deception Technology
- Attack Simulation
- SSH Security
- Apache Web Server Administration
- Incident Detection
- GitHub Documentation

---

# Future Enhancements

The following features are planned for future implementation:

- OpenCanary Integration
- Wazuh SIEM
- Suricata IDS
- pfSense Firewall
- Centralized Log Analysis
- MITRE ATT&CK Mapping
- Ansible Automation
- Cloud Deployment

---

# Author

**Manoj Kantilal Padvi**

PG-DITISS (CDAC Hyderabad)

Bachelor of Engineering

Cybersecurity Enthusiast