# WordPress + MySQL with Docker Compose

## Project Overview

This project demonstrates how to deploy **WordPress and MySQL using Docker Compose** and run them in the **same Docker network**.
The goal is to explore the fundamentals of **multi-container applications**, **Docker Compose configuration**, **service networking**, and **persistent volumes**.

Using Docker Compose, both services are orchestrated together so that WordPress can communicate with the MySQL database seamlessly.

---

# Objectives

* Learn how **Docker Compose** simplifies multi-container deployments
* Understand **service-to-service communication** within Docker networks
* Configure **environment variables** for containerized applications
* Use **persistent volumes** for database and application data
* Deploy a functional **WordPress website backed by MySQL**

---

# Architecture

```
User Browser
      │
      │  http://<server-ip>:81
      ▼
+-------------------+
|   WordPress       |
|   Container       |
|  (Port 81 → 80)   |
+---------│---------+
          │
          │ Internal Docker Network
          │
+---------▼---------+
|      MySQL        |
|    Container      |
|    Port 3306      |
+-------------------+
```

Both containers are automatically placed in the **same Docker Compose network**, allowing WordPress to connect to MySQL using the service name `mysql` as the host.

---

# Technologies Used

* **Docker**
* **Docker Compose**
* **WordPress (latest image)**
* **MySQL 8.0**

---

# Project Structure

```
day33/
│
├── docker-compose.yml
├── .env
└── README.md
```

---

# Docker Compose Configuration

## Services

### MySQL Service

The MySQL container provides the database backend for WordPress.

Key configuration:

* Image: `mysql:8.0`
* Exposed Port: `3306`
* Persistent Volume: `mysql_wordpress`
* Environment variables define database credentials.

### WordPress Service

The WordPress container runs the web application.

Key configuration:

* Image: `wordpress:latest`
* Host Port: `81`
* Container Port: `80`
* Depends on MySQL
* Persistent Volume: `wordpress_vol`

---

# Environment Variables

Create a `.env` file in the same directory.

Example:

```
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=wppassword

WORDPRESS_DB_HOST=mysql:3306
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=wppassword
WORDPRESS_DB_NAME=wordpress
```

Docker Compose automatically loads variables from this file.

---

# Volumes

Volumes are used to **persist data even if containers are removed**.

| Volume          | Purpose                     |
| --------------- | --------------------------- |
| mysql_wordpress | Stores MySQL database files |
| wordpress_vol   | Stores WordPress site files |

Without volumes, data would be lost when containers stop.

---

# Networking Concept

Docker Compose automatically creates a **default bridge network** for the services in the compose file.

Example internal communication:

```
WordPress → mysql:3306
```

Here:

* `mysql` is the **service name**
* Docker DNS resolves it to the correct container IP.

This eliminates the need to manually configure IP addresses.

---

# Running the Project

### 1. Start Containers

```
docker compose up -d
```

### 2. Verify Containers

```
docker ps
```

### 3. Access WordPress

Open a browser:

```
http://<EC2-PUBLIC-IP>:81
```

Then complete the WordPress installation.

---

# Useful Docker Compose Commands

Start containers:

```
docker compose up -d
```

Stop containers:

```
docker compose down
```

View logs:

```
docker compose logs
```

Check running services:

```
docker compose ps
```

---

# Key Learnings

From this project I learned:

* How **Docker Compose manages multiple containers**
* How **services communicate using Docker networks**
* How **environment variables simplify configuration**
* How **persistent volumes protect application data**
* How to deploy a **real-world application stack using containers**

---

# Possible Improvements

Future enhancements could include:

* Adding **Nginx as a reverse proxy**
* Using **Docker secrets** for credentials
* Implementing **HTTPS with Let's Encrypt**
* Running containers in **production with Docker Swarm or Kubernetes**

---

# Conclusion

This project demonstrates how Docker Compose simplifies deploying **multi-container applications** like WordPress and MySQL.
By defining services, networks, and volumes in a single configuration file, the entire stack can be started with a single command.

It provides a strong foundation for learning **container orchestration, microservices architecture, and DevOps workflows**.

