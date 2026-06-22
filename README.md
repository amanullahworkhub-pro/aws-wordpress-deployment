# AWS WordPress Deployment on AWS EC2


## Key Features

- Deployed WordPress on AWS EC2 (Ubuntu)
- Configured Nginx web server
- Installed and secured MySQL database
- Enabled HTTPS with Let's Encrypt SSL
- Configured AWS Security Groups
- Connected WordPress with backend database
- Verified live website accessibility

---

## Project Summary

This project demonstrates the deployment of a secure and production-ready WordPress website on AWS EC2 using Ubuntu, Nginx, PHP, MySQL, and SSL.

The goal was to build a reliable hosting environment with better performance, security, and control compared to traditional shared hosting solutions.

---

## Key Technologies

- AWS EC2
- Ubuntu Linux
- Nginx
- PHP
- MySQL
- WordPress
- Let's Encrypt SSL
- AWS Security Groups

---

## Business Problem

Many website owners face common challenges:

* Slow website performance
* Limited control over server configuration
* Security concerns
* Lack of SSL protection
* Difficulty scaling as traffic grows

To address these challenges, I deployed WordPress on AWS infrastructure with a secure Linux server configuration.

---

## Solution Implemented

The following components were configured and integrated:

* AWS EC2 (Ubuntu Server)
* Nginx Web Server
* PHP
* MySQL Database
* WordPress
* Let's Encrypt SSL Certificate
* AWS Security Groups

The server was configured to securely handle web traffic and deliver WordPress content over HTTPS.

---

## Architecture

![Architecture](architecture.png)

---

## Deployment Process

1. Launched an Ubuntu EC2 instance on AWS
2. Configured Security Groups for SSH, HTTP, and HTTPS access
3. Connected to the server via SSH
4. Installed and configured Nginx
5. Installed PHP and required extensions
6. Installed and secured MySQL
7. Deployed WordPress manually
8. Configured SSL using Let's Encrypt
9. Tested website accessibility and functionality

---

## Project Outcomes

* Successfully deployed a publicly accessible WordPress website on AWS EC2
* Enabled HTTPS using Let's Encrypt SSL
* Configured secure inbound access using AWS Security Groups
* Improved control compared to shared hosting
* Implemented a Linux-based hosting environment with Nginx and MySQL

---

## Technical Skills Demonstrated

* AWS EC2 Management
* Linux Server Administration
* Nginx Configuration
* WordPress Deployment
* MySQL Database Setup
* SSL Configuration
* Basic Troubleshooting and Server Security

---

## Screenshots


### EC2 Instance Running

![EC2 Instance](screenshots/P1-01-ec2-instance-running.png)

### Security Group Configuration

![Security Group](screenshots/P1-02-security-group-rules.png)

### Nginx and PHP Verification

![Nginx PHP](screenshots/P1-06-nginx-running-php-info.png)

### Live Website Homepage

![Homepage](screenshots/P1-live-website-homepage.png)

### Menu Section

![Menu](screenshots/P1-live-website-menu-section.png)

### Reservation Section

![Reservation](screenshots/P1-live-website-reservation-section.png)

### SSL Active

![SSL](screenshots/P1-13-ssl-active-lock.png)

### WordPress Theme Configuration

![Theme](screenshots/P1-17-wp-03-astra-installed.png)

---

## Challenges Faced

During the deployment process, I encountered several real-world configuration issues while setting up the WordPress environment.

### WordPress Import Issue

While importing the website content, the process failed due to PHP upload and execution limits. I investigated the issue, modified the PHP configuration, restarted the required services, and successfully completed the import process.

### WordPress Configuration Challenges

During the initial setup, WordPress configuration required troubleshooting related to application settings and server-side configuration. I verified the database connection, reviewed configuration files, and validated service status to ensure a successful deployment.

### SSL and Web Server Validation

After deployment, I verified Nginx, PHP, and SSL configurations to ensure secure HTTPS access and proper website functionality.

Resolving these issues provided practical experience in Linux troubleshooting, WordPress administration, Nginx configuration, and AWS-hosted web infrastructure.

---

## Conclusion

This project demonstrates my ability to deploy, configure, secure, and troubleshoot a WordPress application on AWS EC2.

The deployment included Linux server administration, Nginx configuration, MySQL database setup, SSL implementation, WordPress installation, and troubleshooting real-world deployment issues.

The final result was a secure and functional WordPress environment running on AWS infrastructure.
