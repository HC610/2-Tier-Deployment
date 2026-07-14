# AWS Two-Tier Architecture Deployment

## Task Overview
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

## Architecture Layout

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
* **Bootstrap Script (User Data):**
  Pass this script in the EC2 configuration under **Advanced Details > User Data** to configure the database connection string automatically on startup:

```bash
#!/bin/bash
# Update system packages
sudo apt-get update -y

# Configure environment variable pointing to the Database VM's Private IP
export DB_HOST="mongodb://10.0.3.93:27017/posts"
echo "export DB_HOST=\"mongodb://10.0.3.93:27017/posts\"" >> ~/.bashrc

# Start the application using PM2
cd /home/ubuntu/app
pm2 stop all || true
pm2 start app.js --update-env
sudo systemctl restart nginx
