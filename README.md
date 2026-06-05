# DevAPIX Deployment

This repository contains the central deployment orchestration files for the **DevAPIX Microservices Ecosystem**. It uses Docker Compose to build, configure, and run the entire platform locally with a single command.

---

# 📌 Architecture Overview

DevAPIX is composed of the following repositories and services:

| Component                | Description                                              |
| ------------------------ | -------------------------------------------------------- |
| Config Repository        | Centralized configuration files for all microservices    |
| Config Server            | Fetches and serves configurations from Config Repository |
| API Gateway              | Routing and application entry point                      |
| Auth Service             | Authentication and JWT token generation                  |
| API Catalog Service      | Core API management and cataloging                       |
| API Subscription Service | Subscription and payment management                      |
| DevAPIX UI               | Frontend web application                                 |

---

# 📋 Prerequisites

Before getting started, ensure the following tools are installed:

* Docker Desktop
* Git
* Java 17+ (for local development)
* Maven 3.9+ (for local development)

---

# 🚀 Quick Start Guide

## 1️⃣ Clone All Repositories

Since DevAPIX follows a microservices architecture, clone all repositories into a common root directory.

```bash
# Create root directory
mkdir DevAPIX
cd DevAPIX

# Clone deployment repository
git clone https://github.com/YOUR-USERNAME/devapix-deployment.git .

# Clone configuration repository
git clone https://github.com/YOUR-USERNAME/config-repo.git

# Clone microservices
git clone https://github.com/YOUR-USERNAME/config-server.git
git clone https://github.com/YOUR-USERNAME/api-gateway.git
git clone https://github.com/YOUR-USERNAME/auth-service.git
git clone https://github.com/YOUR-USERNAME/api-catalog-service.git
git clone https://github.com/YOUR-USERNAME/api-subscription-service.git
git clone https://github.com/YOUR-USERNAME/devapix-ui.git
```

---

## 2️⃣ Configure Environment Variables

Copy the sample environment file:

```bash
cp .env.example .env
```

Open the `.env` file and update all required values:

* PostgreSQL credentials
* JWT secret keys
* Razorpay credentials
* Email configuration
* Any third-party API keys

> ⚠️ Never commit the `.env` file to GitHub.

---

## 3️⃣ Build and Start the Platform

From the root directory containing `docker-compose.yml`, run:

```bash
docker-compose up --build -d
```

This command will:

* Build Docker images
* Create required containers
* Configure networking
* Start all services in detached mode

---

## 4️⃣ Access the Application

Once all containers are running:

| Service                       | URL                   |
| ----------------------------- | --------------------- |
| Frontend UI                   | http://localhost:3000 |
| API Gateway                   | http://localhost:8080 |
| Config Server                 | http://localhost:8888 |
| Eureka Dashboard (if enabled) | http://localhost:8761 |

---

## 5️⃣ Verify Running Containers

Check running containers:

```bash
docker ps
```

View logs:

```bash
docker-compose logs -f
```

---

## 6️⃣ Stop the Platform

Stop all services:

```bash
docker-compose down
```

Stop and remove volumes:

```bash
docker-compose down -v
```

---

# 📂 Project Structure

```text
DevAPIX/
│
├── docker-compose.yml
├── init-dbs.sql
├── .env.example
├── README.md
│
├── config-repo/
├── config-server/
├── api-gateway/
├── auth-service/
├── api-catalog-service/
├── api-subscription-service/
└── devapix-ui/
```

---

# 🔄 Service Startup Flow

```text
config-repo
      │
      ▼
config-server
      │
      ▼
api-gateway
      │
      ├── auth-service
      │
      ├── api-catalog-service
      │
      └── api-subscription-service
      │
      ▼
   devapix-ui
```

---

# 🔐 Security Notes

* Never commit `.env` files.
* Store JWT secrets securely.
* Rotate production credentials regularly.
* Use HTTPS in production deployments.
* Restrict database access in production environments.

---

# 📝 Initial Git Setup

If creating the deployment repository for the first time:

## Initialize Git Repository

```bash
git init
```

## Add Infrastructure Files

```bash
git add docker-compose.yml
git add init-dbs.sql
git add .env.example
git add README.md
git add .gitignore
```

## Commit Changes

```bash
git commit -m "Initial commit: Add infrastructure and deployment orchestration files"
```

## Connect GitHub Repository

```bash
git branch -M main

git remote add origin https://github.com/YOUR-USERNAME/devapix-deployment.git
```

## Push to GitHub

```bash
git push -u origin main
```

---

# 🚫 .gitignore

Create a `.gitignore` file and include:

```gitignore
.env

target/
.idea/
.vscode/

*.log
*.class

node_modules/
dist/
build/
```

This prevents sensitive information and generated files from being committed.

---

# 🛠️ Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Security
* Spring Cloud Gateway
* Spring Cloud Config
* JWT Authentication
* Maven

### Database

* PostgreSQL

### Frontend

* React.js
* Redux Toolkit
* Tailwind CSS

### DevOps

* Docker
* Docker Compose
* GitHub

---

# 👨‍💻 Maintainer

**DevAPIX Team**

A centralized API Marketplace and Subscription Platform built using Spring Boot Microservices, React, PostgreSQL, Docker, and Cloud-Native Architecture.

---
