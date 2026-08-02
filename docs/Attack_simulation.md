# Attack Simulation and Security Monitoring

## Overview

The purpose of this phase was to validate the deployed security monitoring environment by simulating common attacker activities from a Kali Linux virtual machine. The attacks were performed within an isolated VMware lab to ensure no impact on external systems.

The simulation demonstrates how multiple security components work together to detect, monitor, and investigate suspicious activities.

---

# Test Environment

## Attacker Machine

| Property | Value |
|----------|-------|
| Operating System | Kali Linux 2025 |
| Host-Only IP | 192.168.60.20 |

---

## Monitoring Server

| Property | Value |
|----------|-------|
| Operating System | Ubuntu Server 24.04 LTS |
| Host-Only IP | 192.168.60.10 |

Services Running

- Docker
- Cowrie SSH Honeypot
- Apache Web Server
- Canary Token Document

---

# Attack Scenario

The attack simulation was divided into three stages.

```
Reconnaissance

↓

SSH Attack

↓

Website Access

↓

Document Download

↓

Canary Token Triggered

↓

Security Investigation
```

---

# Stage 1 – Network Verification

Before launching attacks, connectivity between the attacker and target systems was verified.

Command

```bash
ping 192.168.60.10
```

Purpose

Ensures that Kali Linux can communicate with the Ubuntu Server over the Host-Only network.

Expected Result

Successful ICMP replies.

---

# Stage 2 – SSH Attack Simulation

The attacker attempts to access the SSH service exposed by the Cowrie honeypot.

Command

```bash
ssh -p 2222 test@192.168.60.10
```

Purpose

Simulates an attacker attempting to gain unauthorized SSH access.

Expected Behaviour

Cowrie presents a fake Linux login environment.

---

# Stage 3 – Credential Submission

After connecting,

the attacker enters arbitrary credentials.

Example

Username

```
test
```

Password

```
password123
```

Purpose

Demonstrates credential harvesting by the honeypot.

---

# Stage 4 – Fake Shell Interaction

After authentication,

Cowrie provides a simulated Linux shell.

Example commands executed

```bash
ls

pwd

whoami

cat /etc/passwd

uname -a
```

Purpose

Observe attacker behaviour without exposing the real operating system.

---

# Stage 5 – Cowrie Logging

Cowrie records the interaction.

Captured Information

- Source IP Address
- Username
- Password
- Login Time
- Commands Executed
- Session Details

Verification

```bash
sudo docker logs cowrie
```

The generated logs confirm that the attacker session was successfully recorded.

---

# Stage 6 – Web Server Enumeration

After SSH interaction,

the attacker browses the target web server.

URL

```
http://192.168.60.10
```

Result

The Employee Portal page is displayed.

Purpose

Simulate an attacker exploring the server for additional resources.

---

# Stage 7 – Decoy Document Discovery

The attacker identifies a document hosted on the server.

Example

```
Employee_Salary_2026.docx
```

URL

```
http://192.168.60.10/Employee_Salary_2026.docx
```

The document is downloaded successfully.

---

# Stage 8 – Canary Token Trigger

The downloaded document is opened on a system with Internet connectivity.

Result

A Canary Token alert email is automatically generated.

Information Included

- Timestamp
- Public IP Address
- User-Agent
- Memo
- Token Identifier

---

# Stage 9 – Apache Logging

Apache records the document request.

Log Location

```text
/var/log/apache2/access.log
```

Verification

```bash
sudo tail -f /var/log/apache2/access.log
```

Example Information

- Client IP
- Requested Resource
- HTTP Method
- Timestamp
- Response Code

---

# Stage 10 – Incident Investigation

The administrator correlates information from

- Cowrie Logs
- Apache Logs
- Canary Token Email

to reconstruct the attack timeline.

---

# Complete Detection Workflow

```
Attacker

↓

Network Connectivity

↓

SSH Connection

↓

Cowrie Honeypot

↓

Credential Logging

↓

Fake Shell

↓

Attacker Visits Website

↓

Apache Web Server

↓

Downloads Decoy Document

↓

Document Opened

↓

Canary Token Activated

↓

Email Alert Generated

↓

Administrator Reviews Logs

↓

Incident Investigation Completed
```

---

# Security Components Involved

| Component | Function |
|-----------|----------|
| VMware | Isolated virtual environment |
| Kali Linux | Attack simulation |
| Ubuntu Server | Monitoring server |
| Docker | Container platform |
| Cowrie | SSH attack detection |
| Apache | Web service simulation |
| Canary Token | Document access detection |

---

# Evidence Collected

The attack simulation generated the following evidence:

- SSH connection attempts
- Username entered
- Password entered
- Fake shell session
- Apache access logs
- Document download
- Canary Token email alert

These artifacts demonstrate successful monitoring of attacker activity.

---

# Verification Checklist

| Activity | Status |
|----------|--------|
| Ping Test | ✅ |
| SSH Attack | ✅ |
| Fake Shell | ✅ |
| Cowrie Logs | ✅ |
| Apache Access | ✅ |
| Document Download | ✅ |
| Canary Token Trigger | ✅ |
| Email Alert | ✅ |

---

# Screenshots

Store screenshots inside

```
screenshots/attack/
```

Capture

```
01-ping-test.png

02-ssh-connection.png

03-cowrie-session.png

04-cowrie-logs.png

05-employee-portal.png

06-document-download.png

07-apache-access-log.png

08-canary-email.png
```

---

# Learning Outcomes

This attack simulation demonstrated practical experience in

- SSH Honeypot Monitoring
- Attack Simulation
- Security Logging
- Web Server Monitoring
- Deception Technology
- Security Event Correlation
- Incident Investigation
- Defensive Cybersecurity

---

# Interview Questions

## Why did you simulate attacks?

The simulated attacks were performed to validate that the deployed security monitoring components correctly detected, recorded, and reported suspicious activities.

---

## What evidence was generated?

The attack generated:

- Cowrie authentication logs
- SSH session logs
- Apache HTTP access logs
- Canary Token email alerts

These artifacts provide evidence for security monitoring and investigation.

---

## Why correlate multiple logs?

A single log source provides only partial visibility.

Combining Cowrie logs, Apache logs, and Canary Token alerts enables a more complete understanding of attacker actions and helps reconstruct the attack timeline.

---

## What is the advantage of this approach?

Using multiple defensive technologies provides layered detection. SSH attacks, web activity, and document access are monitored independently, improving visibility into attacker behaviour within the environment.

---

# Conclusion

The attack simulation successfully validated the complete monitoring workflow. Unauthorized SSH access attempts were captured by Cowrie, web activity was recorded by Apache, and document access triggered a Canary Token email alert. Together, these components demonstrated a practical implementation of deception-based cyber threat detection and security monitoring in an isolated virtual environment.