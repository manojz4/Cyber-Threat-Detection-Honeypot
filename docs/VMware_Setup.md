# VMware Lab Setup

## Overview

A virtual cybersecurity lab was created using VMware Workstation Pro to provide an isolated environment for deploying defensive security tools and simulating cyberattacks. The lab consists of an Ubuntu Server acting as the monitoring server and a Kali Linux machine acting as the attacker. The virtual infrastructure allows realistic attack simulation without affecting the host operating system or external networks.

---

# Virtual Machine Details

## VM 1 - Ubuntu Server

| Property | Value |
|----------|-------|
| Role | Monitoring Server |
| Operating System | Ubuntu Server 24.04 LTS |
| vCPU | 2 |
| RAM | 4 GB |
| Disk | 40 GB |
| Platform | VMware Workstation Pro |

Responsibilities

- Docker Host
- Cowrie Honeypot
- Apache Web Server
- Canary Token Hosting

---

## VM 2 - Kali Linux

| Property | Value |
|----------|-------|
| Role | Attacker Machine |
| Operating System | Kali Linux 2025 |
| vCPU | 2 |
| RAM | 4 GB |
| Disk | 40 GB |
| Platform | VMware Workstation Pro |

Responsibilities

- SSH Attack Simulation
- Network Reconnaissance
- Website Enumeration
- Canary Token Testing

---

# Network Configuration

Both virtual machines were configured with two network adapters.

Adapter 1 provides Internet connectivity through VMware NAT.

Adapter 2 provides an isolated communication channel through VMware Host-Only networking.

---

## Ubuntu Server

| Adapter | Network Type | Purpose |
|----------|--------------|----------|
| Adapter 1 | NAT (VMnet8) | Internet Access |
| Adapter 2 | Host-Only (VMnet4) | Internal Lab Communication |

---

## Kali Linux

| Adapter | Network Type | Purpose |
|----------|--------------|----------|
| Adapter 1 | NAT (VMnet8) | Internet Access |
| Adapter 2 | Host-Only (VMnet4) | Attack Network |

---

# IP Addressing Scheme

| Device | Host-Only IP |
|---------|--------------|
| Ubuntu Server | 192.168.60.10 |
| Kali Linux | 192.168.60.20 |

The Host-Only network was selected for attack simulation because it provides complete isolation from external systems while allowing communication between the attacker and target virtual machines.

---

# Why Two Network Adapters?

Using both NAT and Host-Only networking provides flexibility during project development.

### NAT Network

Used for

- Installing Ubuntu packages
- Docker image downloads
- Internet connectivity
- Canary Token communication
- Git operations

---

### Host-Only Network

Used for

- SSH attack simulation
- Internal communication
- Apache testing
- Honeypot deployment
- Isolated cybersecurity lab

---

# Network Verification

After assigning static IP addresses, connectivity was verified.

Ubuntu Server

```bash
ip a
```

Kali Linux

```bash
ip a
```

Connectivity Test

```bash
ping 192.168.60.10
```

Successful responses confirmed that both virtual machines were communicating over the Host-Only network.

---

# Virtual Lab Architecture

```
                     Windows Host

               VMware Workstation Pro

                     VMnet8 (NAT)
                  Internet Connection

                           │

          ┌────────────────┴──────────────┐

          │                               │

     Ubuntu Server                  Kali Linux

      Docker Host                  Attacker VM

          │                               │

          └──────── VMnet4 ───────────────┘

             Host-Only Network

               192.168.60.0/24
```

---

# Why VMware Workstation?

VMware Workstation Pro was selected because it provides

- Safe isolated environment
- Snapshot support
- Flexible networking
- Easy cloning
- Multiple virtual machine management
- Enterprise-grade virtualization
- Reliable Linux compatibility

---

# Advantages of the Lab

- No impact on host operating system
- Safe attack simulation
- Easy recovery using snapshots
- Repeatable deployment
- Controlled environment for testing

---

# Screenshots

Capture the following screenshots

```
VMware Home Screen

Ubuntu VM Settings

Kali VM Settings

Network Adapter Configuration

Ubuntu Login

Kali Login

Ubuntu IP Address

Kali IP Address

Successful Ping Test
```

Store screenshots inside

```
screenshots/vmware/
```

---

# Learning Outcomes

Through this phase the following skills were developed

- VMware Administration
- Virtual Machine Management
- Linux Installation
- Static IP Configuration
- Virtual Network Design
- NAT Networking
- Host-Only Networking
- Network Connectivity Testing

---

# Interview Questions

## Why did you use VMware instead of VirtualBox?

VMware Workstation Pro provides better networking capabilities, improved Linux compatibility, reliable snapshot management, and higher performance, making it suitable for building cybersecurity labs.

---

## Why use Host-Only networking?

Host-Only networking isolates the attack environment from the external network while allowing communication between virtual machines. This enables safe attack simulation.

---

## Why add a NAT adapter?

The NAT adapter provides Internet access for software installation, Docker image downloads, package updates, and communication with external services such as Canary Tokens.

---

## Why assign static IP addresses?

Static IP addresses ensure consistent communication between the attacker and target systems. They also simplify documentation, configuration, and repeatable testing.