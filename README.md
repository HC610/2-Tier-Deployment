# AWS Two-Tier Architecture Deployment

## 📌 Task Overview
This project demonstrates how to deploy a secure **two-tier architecture** on AWS. 

We isolate our database from the internet while keeping our web application accessible to users by using:
* **Public Subnet:** Application Server (Node.js & Nginx)
* **Private Subnet:** Database Server (MongoDB)

---

## 🛠️ Technology Stack
* **Cloud:** AWS VPC, EC2, Internet Gateway, Route Tables
* **Web/Proxy:** Nginx, PM2
* **Runtime & DB:** Node.js, MongoDB

---

## 🏗️ Architecture Layout

The application is split into two layers to ensure the database has no direct public exposure:

1. **User** accesses the application via the Internet.
2. **Traffic** enters the **Public Subnet** through the Internet Gateway to reach the Application EC2.
3. **Nginx** reverse-proxies the request to the local Node.js application.
4. **Node.js** queries the MongoDB database in the **Private Subnet** using its private IP address.

---

## 🌐 VPC & Subnet Setup

* **VPC CIDR:** `10.0.0.0/16`

| Subnet Name | Purpose | CIDR Block | Route Table Setting |
| :--- | :--- | :--- | :--- |
| **Public Subnet** | Application Tier | `10.0.2.0/24` | Route to Internet Gateway (`0.0.0.0/0`) |
| **Private Subnet** | Database Tier | `10.0.3.0/24` | Local route only (No internet access) |

---

## 🔒 Security Groups

### 1. Application Security Group (`app-sg`)
Controls public web traffic and secure admin access.

| Protocol | Port | Source | Purpose |
| :--- | :--- | :--- | :--- |
| **HTTP** | `80` | `0.0.0.0/0` | Allows users to access the web app |
| **SSH** | `22` | `YOUR_IP/32` | Secure remote terminal access |

### 2. Database Security Group (`db-sg`)
Restricts access strictly to the application tier.

| Protocol | Port | Source | Purpose |
| :--- | :--- | :--- | :--- |
| **Custom TCP** | `27017` | `app-sg` (Security Group ID) | Allows DB queries **only** from the App Server |
| **SSH** | `22` | `YOUR_IP/32` | Secure remote terminal access |

---

## 🖥️ EC2 Deployment & Provisioning

### 1. Database Server (MongoDB)
* **Subnet:** Private Subnet (`10.0.3.0/24`)
* **Private IP:** `10.0.3.93`
* **Configuration:** MongoDB must bind to its private IP or `0.0.0.0` in `/etc/mongod.conf` to accept internal VPC requests.

### 2. Application Server (Node.js + Nginx)
* **Subnet:** Public Subnet (`10.0.2.0/24`)
* **Private IP:** `10.0.2.124`
* **Configuration:** Node.js app connects dynamically to the MongoDB instance via environment variables utilizing the database's private IP.

---

## ✅ Final Verification
* **App Access:** Paste the Application EC2 public IP into your browser. The page should load successfully.
* **DB Connection:** Verify that data (such as posts or entries) reads from and writes to the MongoDB instance.
* **Database Isolation:** Verify that you **cannot** connect to the MongoDB private instance from your local terminal.
