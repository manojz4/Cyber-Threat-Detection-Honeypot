# Canary Token Integration

## Overview

Canary Tokens are deception-based security mechanisms that generate alerts whenever a monitored resource is accessed. They are lightweight, easy to deploy, and do not require additional infrastructure.

In this project, a Microsoft Word Canary Token document was generated and hosted on the Apache web server. When the document was downloaded and opened, an email notification was automatically generated, demonstrating successful detection of unauthorized document access.

---

# Objectives

The objectives of this phase were:

- Understand Canary Token technology.
- Generate a Microsoft Word Canary Token.
- Deploy the token inside the Apache web server.
- Simulate unauthorized document access.
- Receive and analyze the generated alert.

---

# Why Canary Tokens?

Traditional monitoring solutions mainly detect network attacks.

Canary Tokens provide an additional layer of detection by monitoring access to deceptive resources.

Advantages include:

- Lightweight deployment
- Real-time alerts
- Easy integration
- Minimal resource usage
- Deception-based detection

---

# What is a Canary Token?

A Canary Token is a unique tracking object embedded inside a document, URL, or other resource.

Whenever someone accesses the protected resource, an alert is automatically generated and sent to the configured recipient.

Unlike malware, Canary Tokens are passive detection mechanisms that simply notify administrators of unauthorized access.

---

# Token Type Used

The following Canary Token was used in this project:

| Token Type | Microsoft Word Document (.docx) |
|------------|---------------------------------|

Filename

```
Employee_Salary_2026.docx
```

---

# Generating the Token

Website

https://canarytokens.org

Steps performed

1. Selected **Microsoft Word Document**.
2. Entered the project email address.
3. Added a descriptive memo.
4. Generated the document.
5. Downloaded the document.

The generated document contains an embedded Canary Token that silently communicates with the Canary Token server when opened.

---

# Deploying the Token

The generated Word document was copied into Apache's web directory.

Command

```bash
sudo cp Employee_Salary_2026.docx /var/www/html/
```

Verification

```bash
ls -lh /var/www/html/
```

Example

```
index.html

Employee_Salary_2026.docx
```

---

# Attack Simulation

The attacker machine was Kali Linux.

The document was downloaded using the web browser.

URL

```
http://192.168.60.10/Employee_Salary_2026.docx
```

The downloaded document was later opened on a system with Internet connectivity.

---

# Alert Generation

Once the document was opened, the Canary Token generated an email notification.

The received alert confirmed that the document had been accessed successfully.

---

# Information Collected

The generated email contained information including

- Alert Timestamp
- Public IP Address
- User-Agent Information
- Memo
- Token Identifier

This information can be used to identify unauthorized access to sensitive documents.

---

# Detection Workflow

```
Administrator

↓

Generate Canary Token

↓

Deploy Document

↓

Apache Web Server

↓

Attacker Downloads Document

↓

Attacker Opens Document

↓

Canary Token Activated

↓

Email Alert Generated

↓

Administrator Investigates
```

---

# Integration with the Project

The Canary Token acts as the final detection layer.

Complete workflow

```
SSH Attack

↓

Cowrie Logs

↓

Attacker Browses Website

↓

Apache Server

↓

Downloads Decoy Document

↓

Canary Token Activated

↓

Email Alert

↓

Security Investigation
```

---

# Security Benefits

The deployment provides

- Real-time detection
- Deception technology
- Unauthorized document monitoring
- Early warning capability
- Incident evidence

Unlike traditional logging, administrators receive immediate notification when protected resources are accessed.

---

# Verification Checklist

| Task | Status |
|-------|--------|
| Token Generated | ✅ |
| Document Downloaded | ✅ |
| Document Hosted | ✅ |
| Document Download Tested | ✅ |
| Email Alert Received | ✅ |

---

# Screenshots

Store screenshots inside

```
screenshots/canary/
```

Capture

```
01-token-generation.png

02-generated-document.png

03-document-hosted.png

04-document-download.png

05-email-alert.png

06-alert-details.png
```

---

# Learning Outcomes

This phase provided practical experience in

- Deception Technology
- Security Monitoring
- Threat Detection
- Document Tracking
- Incident Notification
- Security Awareness

---

# Interview Questions

## What is a Canary Token?

A Canary Token is a deception-based security mechanism that generates an alert whenever a monitored resource is accessed.

---

## Why did you use a Word document?

Sensitive Office documents are commonly targeted in enterprise environments. Hosting a Word document as a decoy provides a realistic scenario for detecting unauthorized access.

---

## Does a Canary Token prevent attacks?

No.

A Canary Token is a detection mechanism.

Its purpose is to notify administrators when deceptive resources are accessed.

---

## What happens after the document is opened?

When the document is opened on a system with Internet access, the embedded Canary Token contacts the Canary Token service, which sends an alert email to the configured recipient.

---

## Why is a Canary Token useful?

It provides immediate notification that a supposedly confidential resource has been accessed. This helps security teams investigate potential unauthorized activity quickly.

---

# Conclusion

The Canary Token successfully demonstrated deception-based threat detection by generating a real-time email alert when the decoy document was opened. Combined with Cowrie and Apache, it provided an additional layer of monitoring, allowing unauthorized document access to be detected and investigated effectively.

-------------------------------------------------------------------

Step 4 - Install OpenCanary
sudo apt install python3-pip python3-venv -y

Create environment:

mkdir ~/opencanary
cd ~/opencanary

python3 -m venv venv

Activate:

source venv/bin/activate

Install:

pip install opencanary

Generate config:

opencanaryd --copyconfig
Step 5 - Configure OpenCanary

Edit:

nano ~/.opencanary.conf

Enable services like:

SSH
HTTP
FTP

We'll configure this together after installation.

Step 6 - Canary Tokens

Go to:

https://canarytokens.org

Create:

Word Document
PDF
URL Token

Copy them into:

/var/www/html

Example filenames:

Salary_2026.xlsx

HR_Database.pdf

Passwords.docx