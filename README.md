# 🚀 DOCKER & CI/CD DEPLOYMENT ON AWS

## 📌 Project Overview

This project focuses on researching and implementing **Docker containerization** combined with a complete **CI/CD pipeline** deployed on AWS cloud infrastructure.

The system demonstrates how modern DevOps tools can automate the entire software lifecycle — from code commit to production deployment.

---

## 🎯 Objectives

- Understand Docker architecture and containerization
- Compare Docker with Virtual Machine (VM)
- Deploy Docker containers on AWS EC2
- Build a complete CI/CD pipeline
- Automate build, push, and deployment processes
- Integrate modern DevOps tools into a real-world system

---

## 🛠 Technologies Used

- 🐳 Docker
- 📦 Docker Compose
- ☁ AWS EC2
- 🐙 GitHub
- 🤖 Jenkins
- ⚙ Ansible
- 📦 Docker Hub
- 🔐 SSH

---

## 🏗 System Architecture

The system includes **two AWS EC2 servers**:

### 1️⃣ Jenkins + Ansible Server
- Receives webhook from GitHub
- Builds Docker image
- Pushes image to Docker Hub
- Executes Ansible playbook for deployment

### 2️⃣ Docker Host Server
- Pulls latest Docker image
- Stops old container
- Runs new container automatically

---

## 🔄 CI/CD Workflow

1. Developer pushes code to GitHub
2. GitHub triggers webhook
3. Jenkins pulls source code
4. Jenkins builds Docker image
5. Jenkins pushes image to Docker Hub
6. Jenkins executes Ansible playbook
7. Ansible connects via SSH to Docker Host
8. Docker Host:
   - Pulls new image
   - Stops old container
   - Deploys updated container

✅ Application is automatically updated

---

## 📂 Project Implementation Steps

1. Create `Dockerfile`
2. Build Docker image
3. Push image to Docker Hub
4. Create 2 AWS EC2 servers
5. Install Jenkins & Ansible on Server 1
6. Configure SSH key connection
7. Configure GitHub Webhook
8. Create Ansible playbook
9. Configure Jenkins Job
10. Test automatic deployment

---

## 📊 Docker vs Virtual Machine

| Feature | Virtual Machine | Docker |
|----------|-----------------|---------|
| Boot Time | Minutes | Seconds |
| Resource Usage | Heavy | Lightweight |
| OS | Separate OS per VM | Shared Host Kernel |
| Performance | Lower | Higher |

---

## 💡 Practical Benefits

- Faster development cycle
- Automated deployment
- Consistent environments
- Reduced infrastructure cost
- Scalable cloud-based deployment

---

## 🔮 Future Improvements

- Integrate Kubernetes for orchestration
- Add monitoring (Prometheus, Grafana)
- Improve security configuration
- Optimize CI/CD pipeline
- Add GitHub Actions alternative

---

## 👩‍💻 Team Members

- Huỳnh Ngọc Diễm Ly
- Nguyễn Thanh Tín
- Võ Tiểu Bảo
- Nguyễn Ngô Thế Anh

Instructor: Ths. Lương Minh Huấn  
Sai Gon University – Faculty of Information Technology  
October 2024

---

## 📌 Conclusion

This project successfully demonstrates a complete Docker-based CI/CD deployment model on AWS.  

It provides hands-on experience with real DevOps tools and cloud infrastructure, building a strong foundation for modern software deployment practices.
