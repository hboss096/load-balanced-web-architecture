# 🚀 Load Balanced Web Architecture (AWS)

## 📌 Overview
Designed and implemented a high-availability web architecture using AWS.

Architecture:
User → Application Load Balancer → Target Group → 2 EC2 Instances

---

## 🛠️ Stack
- AWS EC2 (Amazon Linux 2023)
- Apache HTTP Server
- Application Load Balancer (ALB)
- Target Groups & Health Checks
- Security Groups
- Path-Based Routing

---

## ⚙️ What I Implemented
- Deployed 2 web servers
- Configured ALB for traffic distribution (round-robin)
- Implemented health checks
- Secured EC2 to allow traffic only from ALB
- Configured path-based routing (/app1, /app2)
- Troubleshot OS firewall issue affecting health checks

---

## 🎯 Key Learning
- High availability design
- ALB health check behavior
- Network troubleshooting
- Security hardening (SG vs OS firewall)

---

Built as part of hands-on AWS & DevOps practice.
