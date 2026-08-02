# Apache Web Server Setup

## Overview

Apache HTTP Server was deployed on the Ubuntu Server to simulate an organization's internal web server. Instead of serving production content, Apache hosted a fake employee portal and decoy documents to encourage attacker interaction.

The web server acts as the second layer of the deception environment. While Cowrie captures SSH-based attacks, Apache captures HTTP requests and provides access to Canary Token-enabled documents that generate real-time alerts when opened.

---

# Objectives

The objectives of this phase were:

- Install Apache2 Web Server
- Deploy a fake employee portal
- Host decoy documents
- Capture HTTP requests
- Integrate Apache with Canary Tokens

---

# Why Apache?

Apache was selected because it is:

- Open-source
- Lightweight
- Reliable
- Easy to configure
- Widely used in enterprise environments

Using Apache makes the virtual server appear more realistic to an attacker.

---

# Installation

Update package repository

```bash
sudo apt update
```

Install Apache

```bash
sudo apt install apache2 -y
```

---

# Start Apache Service

Start Apache

```bash
sudo systemctl start apache2
```

Enable Apache at boot

```bash
sudo systemctl enable apache2
```

---

# Verify Installation

Check service status

```bash
sudo systemctl status apache2
```

Expected Output

```text
Active: active (running)
```

Verification confirms that Apache is running successfully.

---

# Web Root Directory

Apache serves web content from

```text
/var/www/html/
```

All project web files were stored inside this directory.

---

# Creating the Fake Employee Portal

The default Apache page was replaced with a simple employee login portal.

Original page

```text
index.html
```

Backup

```bash
sudo mv /var/www/html/index.html /var/www/html/index.html.bak
```

Create a new page

```bash
sudo nano /var/www/html/index.html
```

Example HTML

```html
<!DOCTYPE html>
<html>

<head>
<title>Employee Portal</title>
</head>

<body>

<h1>Employee Login Portal</h1>

<form>

Username

<input type="text">

<br><br>

Password

<input type="password">

<br><br>

<input type="submit">

</form>

</body>

</html>
```

Purpose

The login page acts as a decoy interface to make the web server appear legitimate during attack simulations.

---

# Hosting Decoy Documents

The generated Canary Token document was copied into Apache's web directory.

Example

```bash
sudo cp Employee_Salary_2026.docx /var/www/html/
```

Verification

```bash
ls -lh /var/www/html/
```

Example Output

```text
index.html

Employee_Salary_2026.docx
```

---

# Testing the Web Server

From Kali Linux

Open Firefox

Visit

```text
http://192.168.60.10
```

Expected Result

The Employee Login Portal is displayed.

---

# Testing the Decoy Document

Access

```text
http://192.168.60.10/Employee_Salary_2026.docx
```

The document downloads successfully.

Opening the document later triggers the Canary Token.

---

# Apache Logging

Apache automatically records web requests.

Access Log

```text
/var/log/apache2/access.log
```

Error Log

```text
/var/log/apache2/error.log
```

View Access Log

```bash
cat /var/log/apache2/access.log
```

Follow Access Log

```bash
sudo tail -f /var/log/apache2/access.log
```

Purpose

Apache logs record:

- Client IP Address
- Requested Resource
- HTTP Method
- Timestamp
- Response Code

These logs provide evidence of web-based attacker activity.

---

# Role of Apache in the Project

Apache serves as the web-facing component of the deception environment.

Workflow

Attacker

↓

Visits Website

↓

Views Fake Employee Portal

↓

Downloads Decoy Document

↓

Canary Token Activated

↓

Administrator Receives Alert

---

# Verification Checklist

| Task | Status |
|-------|--------|
| Apache Installed | ✅ |
| Apache Running | ✅ |
| Employee Portal Created | ✅ |
| Document Hosted | ✅ |
| HTTP Access Tested | ✅ |
| Apache Logs Generated | ✅ |

---

# Screenshots

Store screenshots inside

```text
screenshots/apache/
```

Capture

```text
01-apache-installed.png

02-apache-status.png

03-employee-portal.png

04-document-hosted.png

05-document-download.png

06-access-log.png
```

---

# Security Benefits

Apache provides

- Web service simulation
- HTTP request logging
- Realistic attack surface
- Decoy document hosting
- Integration with Canary Tokens

It complements the SSH honeypot by expanding monitoring to web-based interactions.

---

# Learning Outcomes

After completing this phase, practical experience was gained in

- Apache Administration
- Linux Web Hosting
- HTTP Service Management
- Security Logging
- Deception Technology
- Web Server Monitoring

---

# Interview Questions

## Why did you deploy Apache?

Apache was deployed to simulate a real organizational web server. It hosts deceptive content that encourages attacker interaction and supports security monitoring through HTTP logs.

---

## Why create a fake employee portal?

A fake employee portal increases the realism of the environment and provides an opportunity for attackers to interact with deceptive resources rather than production systems.

---

## Where are Apache logs stored?

Apache stores its logs in

```text
/var/log/apache2/
```

The two primary log files are:

- access.log
- error.log

---

## What information is available in Apache logs?

Apache records

- Client IP Address
- Request Time
- HTTP Method
- Requested Resource
- Response Code
- User-Agent (depending on configuration)

These logs help identify suspicious web activity and support incident investigation.

---

# Conclusion

Apache successfully provided a realistic web environment for the project. It hosted the fake employee portal and decoy documents, enabling web-based attack simulation. Combined with Cowrie and Canary Tokens, Apache formed an essential part of the project's multi-layered deception and monitoring strategy.