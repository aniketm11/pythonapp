# Python Flask Server Deployment on AWS EC2 using Jenkins

# Project Introduction :-

1. This project shows how to deploy a Python Flask web application on an AWS EC2 server using Jenkins CI/CD.

2. The application is hosted on an EC2 instance and can be accessed publicly using the EC2 Public IP address on port 5000.

3. This project helps in understanding cloud deployment, Python server setup, GitHub integration, and basic DevOps automation using Jenkins.

# Architecture Flowchart

```text

Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins CI/CD
    │
    ▼
AWS EC2 Instance
    │
    ▼
Python Flask Application
```

---

# Project Structure

```bash
pythonapp/
│
├── app.py
├── requirements.txt
├── myenv/
├── README.md
└── img/
```

---

# AWS EC2 Details

| Service | Details |
|---|---|
| Cloud Provider | AWS |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Runtime | Python 3.9 |
| Framework | Flask |
| CI/CD Tool | Jenkins |

---

# Step 1 — Launch EC2 Instance

1. Open AWS Console
2. Go to EC2 Dashboard
3. Click **Launch Instance**
4. Select:
   - Amazon Linux 2023
   - t3.micro
5. Configure Security Group:
   - SSH → Port 22
   - HTTP → Port 80
   - Custom TCP → Port 5000

---

# Step 2 — Connect to EC2

```bash
ssh -i your-key.pem ec2-user@YOUR_PUBLIC_IP
```

---

# Step 3 — Update Server

```bash
sudo yum update -y
```

---

# Step 4 — Install Python & Pip

```bash
sudo yum install python3 -y
sudo yum install python3-pip -y
```

---

# Verify Installation

```bash
python3 --version
pip3 --version
```

---

# Step 5 — Clone GitHub Repository

```bash
git clone https://github.com/YOUR_USERNAME/pythonapp.git
```

---

# Move into Project Directory

```bash
cd pythonapp
```

---

# Step 6 — Create Virtual Environment

```bash
python3 -m venv myenv
```

---

# Activate Virtual Environment

```bash
source myenv/bin/activate
```

---

# Step 7 — Install Dependencies

```bash
sudo pip install -r requirements.txt
```

---

# Step 8 — Run Flask Application

```bash
python3 app.py
```

---

# Access Application

Open browser:

```bash
http://YOUR_PUBLIC_IP:5000
```

Example:

```bash
http://54.83.174.170:5000
```

---

# Application Output

```text
successfully deployed python application through jenkins!!!!!!!!, added webhook
```

---

# Screenshots

## EC2 Running Instance

![EC2 Instance](img/ec2.png)

---

## Python Pip Installation

```text
screenshots/pip-install.png
```

---

## Requirements Installation

```text
screenshots/requirements-install.png
```

---

## Final Browser Output

```text
screenshots/result.png
```

---

# requirements.txt

```txt
click==8.0.3
colorama==0.4.4
Flask==2.0.2
itsdangerous==2.0.1
Jinja2==3.0.3
MarkupSafe==2.0.1
Werkzeug==2.0.2
gunicorn==20.1.0
```

---

# Useful Commands

## Activate Environment

```bash
source myenv/bin/activate
```

---

## Deactivate Environment

```bash
deactivate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Flask Server

```bash
python3 app.py
```

---

# Security Group Configuration

| Type | Port |
|---|---|
| SSH | 22 |
| HTTP | 80 |
| Custom TCP | 5000 |

---

# Future Improvements

- Jenkins Automated Deployment
- Docker Containerization
- Nginx Reverse Proxy
- HTTPS SSL Setup
- AWS Load Balancer
- Auto Scaling Group
- Route53 Domain Setup

---

# Author

## Govardhan Madhav Gavhane

Electrical and Computer Engineering Student  
AWS & DevOps Learner

---

# Summary

This project successfully demonstrates deployment of a Python Flask application on AWS EC2 using Jenkins CI/CD integration. The server was configured on Amazon Linux 2023, Python dependencies were installed using pip, and the Flask application was hosted on port 5000. The application became publicly accessible through the EC2 public IP address, providing a practical implementation of cloud deployment and DevOps automation concepts using AWS, GitHub, Python, and Jenkins.

---
