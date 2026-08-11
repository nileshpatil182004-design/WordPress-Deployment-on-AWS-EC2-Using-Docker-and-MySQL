# WordPress-Deployment-on-AWS-EC2-Using-Docker-and-MySQL

A complete, step-by-step guide to deploying a WordPress website using Docker containers on an AWS EC2 (Ubuntu) instance, with MySQL as the database backend. This document is written so that anyone new to the project can follow along and reproduce the deployment from scratch.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Prerequisites](#3-prerequisites)
4. [Step 1: Launch an AWS EC2 Instance](#step-1-launch-an-aws-ec2-instance)
5. [Step 2: Configure Security Group Rules](#step-2-configure-security-group-rules)
6. [Step 3: Connect to the EC2 Instance](#step-3-connect-to-the-ec2-instance)
7. [Step 4: Install Docker on Ubuntu](#step-4-install-docker-on-ubuntu)
8. [Step 5: Create a Docker Network](#step-5-create-a-docker-network)
9. [Step 6: Run the MySQL Container](#step-6-run-the-mysql-container)
10. [Step 7: Run the WordPress Container](#step-7-run-the-wordpress-container)
11. [Step 8: Verify the Running Containers](#step-8-verify-the-running-containers)
12. [Step 9: Complete the WordPress Installation](#step-9-complete-the-wordpress-installation)
13. [Step 10: Log In to the WordPress Dashboard](#step-10-log-in-to-the-wordpress-dashboard)
14. [Useful Docker Commands](#14-useful-docker-commands)
15. [Project Summary](#15-project-summary)
16. [Troubleshooting Notes](#16-troubleshooting-notes)

---

## 1. Project Overview

This project demonstrates how to deploy a fully functional WordPress website using Docker containers on an Ubuntu-based AWS EC2 instance. MySQL is used as the database engine, and both the WordPress and MySQL containers communicate with each other through a custom, isolated Docker bridge network. Only port 80 (HTTP) is exposed to the internet, while the database port remains private within the Docker network.

**Technologies used:**

| Component        | Technology              |
|-------------------|--------------------------|
| Cloud Provider    | AWS EC2                 |
| Operating System  | Ubuntu Server (24.04 LTS recommended) |
| Web Server        | WordPress (Apache + PHP) |
| Database          | MySQL 8.4                |
| Containerization  | Docker                   |
| Networking        | Docker Bridge Network    |
| Access Protocol   | HTTP (Port 80)           |

---

## 2. Architecture

The diagram below illustrates how a request flows from the user's browser, through AWS EC2, into the Docker containers, and back with a response.

![WordPress Deployment Architecture](img/Architecture.png)

**Request flow:**

1. The user accesses the website through a web browser.
2. The request travels over the internet to the EC2 instance's public IP on port 80.
3. The EC2 Security Group allows inbound HTTP (port 80) and SSH (port 22) traffic.
4. The Docker Engine on the EC2 instance receives the request.
5. The WordPress container (Apache + PHP) serves the website.
6. The WordPress container communicates with the MySQL container over the private Docker network (`wordpress-net`) on port 3306.
7. MySQL executes the required queries and returns data to WordPress.
8. WordPress returns the final response to the user's browser.

**Key architectural points:**

- WordPress and MySQL run in isolated Docker containers.
- Containers communicate using a custom Docker bridge network (`wordpress-net`).
- Data is persisted using Docker volumes, so container restarts do not result in data loss.
- Only port 80 (HTTP) is exposed publicly; MySQL's port 3306 is accessible only within the Docker network.

---

## 3. Prerequisites

Before starting, make sure you have the following:

- An active AWS account
- Basic knowledge of EC2, Security Groups, and SSH
- A key pair (`.pem` file) to access the EC2 instance
- Ubuntu Server 24.04 LTS (recommended)

---

## Step 1: Launch an AWS EC2 Instance

Launch a new EC2 instance using the Ubuntu Server AMI. The screenshot below shows the EC2 console with the instance list after launch.

![EC2 Instances Console](img/awsconsole.png)

Once the instance state shows **Running** and the status checks pass, the instance is ready for the next step.

---

## Step 2: Configure Security Group Rules

Update the Security Group attached to the EC2 instance to allow the following inbound traffic:

| Type | Protocol | Port Range | Source     |
|------|----------|------------|------------|
| SSH  | TCP      | 22         | My IP      |
| HTTP | TCP      | 80         | 0.0.0.0/0  |

- **SSH (22):** Restricted to your own IP address for secure remote access.
- **HTTP (80):** Open to all so that the WordPress site is publicly reachable.

---

## Step 3: Connect to the EC2 Instance

Connect to the instance from your local terminal using SSH and the downloaded key pair:

```bash
ssh -i your-key.pem ubuntu@YOUR-EC2-PUBLIC-IP
```

---

## Step 4: Install Docker on Ubuntu

Once connected to the instance, install Docker with the following commands:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install docker.io -y
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

This updates the package index, installs Docker, enables the Docker service to start on boot, and adds the current user to the `docker` group so that `docker` commands can be run without `sudo`.

---

## Step 5: Create a Docker Network

Create a dedicated Docker network so that the WordPress and MySQL containers can communicate securely, without exposing the database to the outside world:

```bash
docker network create wordpress-net
docker network ls
```

---

## Step 6: Run the MySQL Container

Start the MySQL container on the custom network, with a persistent volume for data storage:

```bash
docker run -d --name mydb \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=wordpressdb \
  -e MYSQL_USER=wordpress \
  -e MYSQL_PASSWORD=wordpresspass \
  -v mysql_data:/var/lib/mysql \
  --network wordpress-net mysql:8.4
```

Docker will pull the `mysql` image (if not already present locally) and start the container. The screenshot below shows this process running on the EC2 instance, along with the subsequent command used to launch the WordPress container.

![MySQL and WordPress Container Setup](images/02-mysql-wordpress-containers.png)

---

## Step 7: Run the WordPress Container

Start the WordPress container, linking it to the MySQL container and mapping port 80 on the host to port 80 in the container:

```bash
docker run -d --name wordpress1 \
  --link mydb:mysql \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_USER=root \
  -e WORDPRESS_DB_PASSWORD=root \
  -e WORDPRESS_DB_NAME=wordpressdb \
  -p 80:80 \
  -v wordpress_data:/var/www/html \
  --network wordpress-net wordpress
```

Docker will pull the `wordpress` image and start the container, connecting it to the MySQL database through the shared Docker network.

---

## Step 8: Verify the Running Containers

Confirm that both containers are up and running:

```bash
docker ps
```

You should see both the `wordpress1` and `mydb` containers listed with a status of `Up`, along with their exposed ports (`0.0.0.0:80->80/tcp` for WordPress and `3306/tcp` for MySQL).

---

## Step 9: Complete the WordPress Installation

Open a web browser and navigate to the EC2 instance's public IP address:

```
http://YOUR-EC2-PUBLIC-IP
```

This launches the WordPress installation wizard. Fill in the site title, an admin username, a password (WordPress will suggest a strong password automatically), and an email address, then click **Install WordPress**.

![WordPress Installation Screen](img/wordpress.png)

Once the installation completes successfully, a confirmation screen is displayed with the chosen username.

![WordPress Installation Success](img/output.png)

---

## Step 10: Log In to the WordPress Dashboard

Click **Log In** and enter the administrator credentials created during installation.

![WordPress Login Screen](img/logindone.png)

After logging in, the WordPress admin dashboard becomes accessible, confirming that the site is fully operational.

![WordPress Admin Dashboard](img/finaloutput.png)

The WordPress website is now live and running on AWS EC2 using Docker.

---

## 14. Useful Docker Commands

```bash
# View WordPress container logs
docker logs -f wordpress1

# View MySQL container logs
docker logs -f mydb

# Stop containers
docker stop wordpress1 mydb

# Start containers
docker start wordpress1 mydb

# Remove containers
docker rm -f wordpress1 mydb

# Remove volumes (deletes all data permanently)
docker volume rm wordpress_data mysql_data
```

---

## 15. Project Summary

| Component        | Technology            |
|-------------------|------------------------|
| EC2 OS            | Ubuntu 24.04 LTS       |
| Web Server        | WordPress (Apache + PHP) |
| Database          | MySQL 8.4              |
| Containerization  | Docker                 |
| Networking        | Docker Bridge Network (`wordpress-net`) |
| Access            | HTTP (Port 80)         |

---

## 16. Troubleshooting Notes

- **Cannot reach the site in a browser:** Confirm the EC2 Security Group allows inbound traffic on port 80, and that the WordPress container is running (`docker ps`).
- **WordPress cannot connect to the database:** Verify that `WORDPRESS_DB_HOST` matches the MySQL container's name (or alias set with `--link`), and that both containers are on the same Docker network.
- **Data lost after container restart:** Ensure the `-v` volume flags were used when starting the containers, so that WordPress files and MySQL data persist outside the container filesystem.
- **Port already in use:** If port 80 is already bound on the host, either stop the conflicting process or map WordPress to a different host port, e.g. `-p 8080:80`, and access the site via `http://YOUR-EC2-PUBLIC-IP:8080`.

---
