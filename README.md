
# AWS EC2 + Nginx + Gunicorn – Production-Style Deployment

This project demonstrates how to deploy a simple web application on a **single AWS EC2 instance** using **production patterns**, without over-engineering the setup.

The focus is on **infrastructure fundamentals**, not application logic.

---

## 🧩 Problem Statement

How do you deploy a web application on EC2 in a production-safe way when:
- Traffic is low
- A load balancer is not yet required
- Security and correctness still matter

---

## 🏗 Architecture Overview
**Key principles:**
- Application server is **never exposed publicly**
- Reverse proxy handles all inbound traffic
- Only required ports are open

---

## ⚙️ Components Used

- **AWS EC2** – Compute
- **Security Groups** – Network-level firewall
- **Nginx** – Reverse proxy, HTTP entrypoint
- **Gunicorn** – Production WSGI server
- **Linux** – Process & service management

---

## 🔐 Security Design

| Port | Purpose | Exposure |
|----|------|---------|
22 | SSH | Restricted |
80 | HTTP | Public |
8000 | App | ❌ Closed |

✅ Backend service runs on `localhost`  
✅ App port is **not reachable from the internet**

---

## 🚀 Deployment Flow

1. Launch EC2 (Amazon Linux)
2. Configure Security Groups
3. Install required packages
4. Run application via Gunicorn
5. Configure Nginx as reverse proxy
6. Validate access via public IP

---

## ❌ Why No Load Balancer?

This setup intentionally avoids ALB/NLB because:
- Single backend instance
- No horizontal scaling required
- Nginx already handles routing safely

ALB becomes useful **only when multiple instances exist**.

---

## ✅ When This Pattern Makes Sense

✔ Small apps  
✔ Low traffic websites  
✔ Internal tools  
✔ Learning foundational DevOps concepts  

---

## 📈 Next Extensions (Not covered here)

- HTTPS (TLS termination)
- Auto Scaling Groups
- ALB-based deployments
- Infrastructure as Code (Terraform)

---

## 🧠 What This Project Demonstrates

- Understanding of **production deployment layers**
- Difference between app servers and web servers
- Secure traffic handling
- Infrastructure-first thinking

---

## 👤 Author

Rakesh Kumar  
Infrastructure & Network Engineer  
Cloud & DevOps (AWS, Azure)

LinkedIn: https://www.linkedin.com/in/rakeshkumar1986
