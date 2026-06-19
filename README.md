# AWS WordPress Deployment on AWS EC2

## Project Summary

This project demonstrates the deployment of a secure and production-ready WordPress website on AWS EC2 using Ubuntu, Nginx, PHP, MySQL, and SSL.

The goal was to build a reliable hosting environment with better performance, security, and control compared to traditional shared hosting solutions.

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

* Successfully deployed a live WordPress website
* HTTPS enabled with SSL encryption
* Secure server access through AWS Security Groups
* Improved control compared to shared hosting
* Production-ready Linux-based hosting environment

---

## Technical Skills Demonstrated

* AWS EC2 Management
* Linux Server Administration
* Nginx Configuration
* WordPress Deployment
* MySQL Database Setup
* SSL Configuration
* Basic Troubleshooting and Server Security
## Screenshots

### EC2 Instance Running

![EC2 Instance](screenshots/P1-01-ec2-instance-running.png)

### Security Group Configuration

![Security Group](screenshots/P1-02-security-group-rules.png)

### Nginx and PHP Verification

![Nginx PHP](screenshots/P1-06-nginx-running-php-info.png)

### WordPress Website

![WordPress](screenshots/P1-10-wordpress.png)

### SSL Active

![SSL Active](screenshots/P1-13-ssl-active-lock.png)

### WordPress Theme Configuration

![WordPress Theme](screenshots/P1-17-wp-03-astra-installed.png)

---

## Challenges Faced

During deployment, I encountered configuration-related issues while connecting WordPress with the backend services.

The issue was resolved through troubleshooting server configurations and validating service connectivity.

This project strengthened my understanding of Linux server administration and cloud-based web hosting.

---

## Conclusion

This project provided hands-on experience with deploying and managing a WordPress application on AWS infrastructure using industry-standard tools and practices.
