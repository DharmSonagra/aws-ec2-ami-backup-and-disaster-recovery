# aws-ec2-ami-backup-and-disaster-recovery
# AWS EC2 Backup and Disaster Recovery Using AMI

## Project Overview

This project demonstrates how to create a backup of an AWS EC2 instance using an Amazon Machine Image (AMI) and restore the server by launching a new EC2 instance from that AMI.

I first deployed a website on an Amazon Linux EC2 instance using Apache HTTP Server. After configuring the website, I created a custom AMI of the original instance and launched a second EC2 instance using that AMI.

The recovered EC2 instance successfully hosted the same website without manually reinstalling Apache or recreating the website.

## Project Objectives

- Understand Amazon EC2 and AMI.
- Deploy a website using Apache HTTP Server.
- Create a custom AMI backup.
- Understand EBS volumes and snapshots.
- Launch a new EC2 instance using a custom AMI.
- Perform a practical disaster recovery test.
- Compare the original and recovered EC2 instances.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Host the website |
| Amazon AMI | Create a reusable server image |
| Amazon EBS | Provide persistent block storage |
| EBS Snapshots | Store backups of EBS volumes |
| Amazon VPC | Provide network connectivity |
| Security Groups | Control inbound and outbound traffic |
| IAM | Manage AWS permissions |

## Project Architecture

```text
                  AWS Cloud
                      |
                     VPC
                      |
                Public Subnet
                      |
             Original EC2 Instance
                      |
              Amazon Linux 2023
                      |
                Apache Server
                      |
                 Website
                      |
                 Create AMI
                      |
                Custom AMI
                      |
              Launch New EC2
                      |
             Recovered EC2 Instance
                      |
                Apache Server
                      |
              Recovered Website
```

## Implementation Steps

### 1. Launch Original EC2 Instance

- Launched an Amazon Linux 2023 EC2 instance.
- Selected an appropriate instance type.
- Configured a key pair for SSH access.
- Configured a Security Group.

Inbound Security Group Rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

### 2. Connect to EC2 Instance

Connected to the EC2 instance 

```bash
ssh -i "your-key.pem" ec2-user@YOUR_PUBLIC_IP
```

### 3. Install Apache Web Server

Updated the Linux packages and installed Apache.

```bash
sudo dnf update -y
sudo dnf install httpd -y
```

Started and enabled the Apache service.

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

### 4. Create a Website

Created an HTML file inside the Apache document root.

```bash
sudo vi /var/www/html/index.html
```

Added HTML and CSS content to create a simple website.

Restarted Apache:

```bash
sudo systemctl restart httpd
```

Accessed the website using the EC2 public IPv4 address:

```text
http://YOUR_PUBLIC_IP
```

### 5. Create a Custom AMI

- Opened EC2 → Instances.
- Selected the original EC2 instance.
- Navigated to Actions → Image and templates → Create image.
- Entered the AMI name: `website-backup`.
- Kept the default reboot option enabled.
- Created the AMI.
- Waited until the AMI status changed to Available.

### 6. Launch a New EC2 Instance from AMI

- Opened EC2 → AMIs.
- Selected the custom AMI `website-backup`.
- Clicked Launch instance from AMI.
- Configured the new EC2 instance.
- Selected the appropriate key pair and Security Group.
- Launched the recovered instance.

### 7. Test Disaster Recovery

Copied the public IPv4 address of the recovered EC2 instance and opened it in a web browser.

The website loaded successfully on the second EC2 instance.

This confirmed that the AMI contained the operating system, installed Apache software, and website files stored on the captured EBS-backed volume.

## Linux Commands Used

| Command | Description |
|---|---|
| `sudo dnf update -y` | Update Linux packages |
| `sudo dnf install httpd -y` | Install Apache |
| `sudo systemctl start httpd` | Start Apache |
| `sudo systemctl enable httpd` | Enable Apache at boot |
| `sudo systemctl status httpd` | Check Apache status |
| `sudo nano /var/www/html/index.html` | Create/edit website |
| `sudo systemctl restart httpd` | Restart Apache |
| `curl http://localhost` | Test website locally |

## Original EC2 vs Recovered EC2

| Feature | Original EC2 | Recovered EC2 |
|---|---|---|
| Instance | Original server | New server |
| AMI | Amazon Linux 2023 | Custom AMI |
| Apache | Installed manually | Already installed |
| Website | Created manually | Restored from AMI |
| Private IP | Original private IP | New private IP |
| Public IP | Original public IP | New public IP |
| Storage | Original EBS volume | New EBS volume |

## What I Learned

- How to launch and configure EC2 instances.
- How to connect to Linux EC2 using SSH.
- How to install and configure Apache.
- How to host a static website on AWS.
- How to create custom AMIs.
- How EBS snapshots are used with AMIs.
- How to launch EC2 instances from custom AMIs.
- How to perform basic server backup and recovery.
- How to test website availability after recovery.

Display screenshots in this README using:

```markdown
![Original EC2 Instance](screenshots/01-original-ec2-instance.png)

![Original Website](screenshots/04-original-website.png)

![AMI Available](screenshots/06-ami-available.png)

![Recovered EC2 Instance](screenshots/07-recovered-ec2-instance.png)

![Recovered Website](screenshots/08-recovered-website.png)
```

## Important AWS Concepts

**AMI (Amazon Machine Image):** A template containing information required to launch an EC2 instance, including its operating system and configured software.

**EBS (Elastic Block Store):** Persistent block storage attached to EC2 instances.

**EBS Snapshot:** A point-in-time backup of an EBS volume.

**Disaster Recovery:** The process of restoring services and infrastructure after a failure.

**Important:** An AMI does not copy the original EC2 instance's public IP, private IP, or Security Group configuration. These must be configured separately when launching the replacement instance.

## Security and Cost Management

- Restricted SSH access to my own IP address.
- Allowed HTTP traffic on port 80 for website access.
- Kept private keys secure.
- Did not upload AWS credentials or PEM files to GitHub.
- Terminated unused EC2 instances after testing.
- Deregistered unused AMIs and removed associated snapshots when no longer required.
- Released unused Elastic IP addresses.

## Project Result

Successfully deployed a website on Amazon EC2, created a custom AMI backup, and launched a second EC2 instance from that AMI.

The recovered website worked successfully, demonstrating a practical AWS backup and disaster recovery workflow.

## Author

**Dharm Sonagra**

Cloud Computing | AWS | Linux | DevOps Learning

**Project Status:** Completed
