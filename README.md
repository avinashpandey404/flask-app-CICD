# 🚀 CI/CD Pipeline – AWS EC2 Deployment

## 📌 Project Overview

In this project, I implemented a complete CI/CD (Continuous Integration and Continuous Deployment) pipeline using GitHub, Jenkins, Docker, and AWS EC2.

The main goal of this project was to automate the application build and deployment process. Whenever new code was pushed to the GitHub repository, Jenkins automatically triggered the pipeline, built the Docker image, and deployed the updated application to AWS EC2.

This automation reduced manual deployment effort, improved deployment consistency, and accelerated software delivery.

---
# 🏗️ CI/CD Pipeline Architecture

![CI/CD Pipeline](https://github.com/avinashpandey404/flask-app-CICD/blob/main/CICD%20pipeline.png)


# 🏗️ Architecture

```text
Developer Pushes Code
          ↓
GitHub Repository
          ↓
Webhook Trigger
          ↓
Jenkins Pipeline
          ↓
Build Application
          ↓
Create Docker Image
          ↓
Deploy to AWS EC2
          ↓
Updated Application Running
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| GitHub | Source Code Management |
| Jenkins | CI/CD Automation |
| Docker | Containerization |
| AWS EC2 | Application Hosting |
| Linux | Server Management |
| Shell Scripting | Deployment Automation |

---

# 🔥 Project Requirements

## AWS Resources

| Resource | Purpose |
|---|---|
| EC2 Instance | Jenkins + Docker Server |
| Security Group | Allow Required Ports |
| IAM Role | AWS Permissions |

---

# 🚀 Step-by-Step Implementation

---

# 🔹 STEP 1 — Launch AWS EC2 Instance

Go to:

AWS Console → EC2 → Launch Instance

## Configuration

### Name

```bash
jenkins-server
```

### AMI

```bash
Ubuntu Server 22.04
```

### Instance Type

```bash
t2.medium
```

### Why t2.medium?

Jenkins + Docker require more RAM than t2.micro.

### Security Group Ports

| Port | Purpose |
|---|---|
| 22 | SSH |
| 8080 | Jenkins |
| 5000 | Flask Application |

Launch the EC2 instance.

---

# 🔹 STEP 2 — Connect to EC2

```bash
ssh -i key.pem ubuntu@EC2-PUBLIC-IP
```

---

# 🔹 STEP 3 — Update Linux Server

```bash
sudo apt update && sudo apt upgrade -y
```

---

# 🔹 STEP 4 — Install Java

## Why?

Jenkins requires Java.

```bash
sudo apt install openjdk-17-jdk -y
```

Verify:

```bash
java -version
```

---

# 🔹 STEP 5 — Install Jenkins

## Add Jenkins Key

```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
/usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

## Add Jenkins Repository

```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```

## Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
```

## Start Jenkins

```bash
sudo systemctl start jenkins
```

## Enable Jenkins

```bash
sudo systemctl enable jenkins
```

## Verify Jenkins

```bash
sudo systemctl status jenkins
```

---

# 🔹 STEP 6 — Access Jenkins UI

Open browser:

```bash
http://EC2-PUBLIC-IP:8080
```

---

# 🔹 STEP 7 — Unlock Jenkins

Get Jenkins password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Paste password into Jenkins UI.

---

# 🔹 STEP 8 — Install Suggested Plugins

Click:

```bash
Install Suggested Plugins
```

---

# 🔹 STEP 9 — Create Jenkins Admin User

Create:

- username
- password
- email

Click:

```bash
Save and Continue
```

---

# 🔹 STEP 10 — Install Docker

## Why?

Pipeline creates Docker images.

## Install Docker

```bash
sudo apt install docker.io -y
```

## Start Docker

```bash
sudo systemctl start docker
```

## Enable Docker

```bash
sudo systemctl enable docker
```

Verify:

```bash
docker --version
```

---

# 🔹 STEP 11 — Give Jenkins Access to Docker

## Why?

Jenkins needs permission to run Docker commands.

```bash
sudo usermod -aG docker jenkins
```

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

---
---

# 🔹 STEP 11.5 — Create Deployment Shell Script

## Why We Use Shell Script?

Instead of manually typing Docker commands every time, we automate deployment using a shell script.

Shell scripting helps to:

- Automate deployment
- Reduce manual work
- Maintain consistency
- Simplify Jenkins pipeline
- Speed up deployments

---

# 📄 Create deploy.sh

```bash
nano deploy.sh
```

Paste this:

```bash
#!/bin/bash

echo "Stopping old container..."

docker stop flask-container || true

docker rm flask-container || true

echo "Building new Docker image..."

docker build -t flask-app .

echo "Starting new container..."

docker run -d -p 5000:5000 --name flask-container flask-app

echo "Deployment completed successfully!"
```

Save file.

---

# 🔹 Give Execute Permission

```bash
chmod +x deploy.sh
```

---

# 🔹 Test Script Manually

```bash
./deploy.sh
```

---

# 🔍 Shell Script Explanation

## docker stop flask-container

Stops running container.

---

## docker rm flask-container

Removes old container.

---

## docker build -t flask-app .

Builds new Docker image from Dockerfile.

---

## docker run -d -p 5000:5000

Starts updated application container.

---

# 🔹 Update Jenkinsfile to Use Shell Script

Replace old Jenkins stages with:

```groovy
pipeline {

    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/username/repo.git'
            }
        }

        stage('Run Deployment Script') {
            steps {
                sh './deploy.sh'
            }
        }
    }
}
```

---

# 🔍 Why Using Shell Script in Jenkins is Better?

| Without Shell Script | With Shell Script |
|---|---|
| Long Jenkinsfile | Cleaner Jenkinsfile |
| Hard to manage commands | Easy automation |
| Manual debugging | Easier troubleshooting |
| Repeated commands | Reusable deployment logic |

---

# 🧠 Real DevOps Industry Practice

In real production environments:

- Jenkins pipelines call shell scripts
- Shell scripts handle deployment logic
- Easier maintenance for DevOps teams
- Better automation and scalability

---

# 🔹 STEP 12 — Install Git

```bash
sudo apt install git -y
```

Verify:

```bash
git --version
```

---

# 🔹 STEP 13 — Create Flask Application

## Project Structure

```text
flask-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── deploy.sh
└── Jenkinsfile
```

---

# 🔹 STEP 14 — Create requirements.txt

```txt
flask
```

---

# 🔹 STEP 15 — Create app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "CI/CD Pipeline Working!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

# 🔹 STEP 16 — Create Dockerfile

```dockerfile
FROM python:3.11

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 5000

CMD ["python", "app.py"]
```

---

# 🔹 STEP 17 — Create Jenkinsfile

```groovy
pipeline {

    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/username/repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop flask-container || true'
                sh 'docker rm flask-container || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name flask-container flask-app'
            }
        }
    }
}
```

---

# 🔹 STEP 18 — Push Project to GitHub

## Initialize Git

```bash
git init
```

## Add Files

```bash
git add .
```

## Commit

```bash
git commit -m "Initial commit"
```

## Add Remote Repository

```bash
git remote add origin https://github.com/username/repo.git
```

## Push Code

```bash
git push -u origin main
```

---

# 🔹 STEP 19 — Configure Jenkins Job

Go to Jenkins Dashboard.

Click:

```bash
New Item
```

Enter:

```bash
flask-cicd-pipeline
```

Choose:

```bash
Pipeline
```

Click OK.

---

# 🔹 STEP 20 — Configure Pipeline

Scroll to:

```bash
Pipeline Section
```

Select:

```bash
Pipeline script from SCM
```

Choose:

```bash
Git
```

Enter:

- GitHub repository URL
- Branch: main
- Script Path: Jenkinsfile

Save the job.

---

# 🔹 STEP 21 — Configure GitHub Webhook

Go to:

GitHub Repository → Settings → Webhooks

## Add Webhook

### Payload URL

```bash
http://EC2-PUBLIC-IP:8080/github-webhook/
```

### Content Type

```bash
application/json
```

### Event

```bash
Just the push event
```

Save webhook.

---

# 🔹 STEP 22 — Trigger Pipeline Automatically

Whenever code is pushed:

```bash
git push origin main
```

## Automatic Workflow

```text
GitHub detects push
        ↓
Webhook triggers Jenkins
        ↓
Jenkins pipeline starts
        ↓
Docker image built
        ↓
Container updated automatically
```

---

# 🔹 STEP 23 — Verify Deployment

Open browser:

```bash
http://EC2-PUBLIC-IP:5000
```

## Output

```bash
CI/CD Pipeline Working!
```

---

# 🔄 Complete CI/CD Workflow

```text
Developer Pushes Code
          ↓
GitHub Repository Updated
          ↓
Webhook Triggers Jenkins
          ↓
Jenkins Pulls Latest Code
          ↓
Docker Image Created
          ↓
Old Container Removed
          ↓
New Container Started
          ↓
Updated Application Live on EC2
```

---

# 🚨 Common Errors & Fixes

# 1️⃣ Jenkins Not Accessible

## Error

```bash
This site can't be reached
```

## Reason

Port 8080 blocked in Security Group.

## Fix

Allow port 8080 in Security Group.

---

# 2️⃣ Jenkins Service Not Running

## Error

```bash
inactive (dead)
```

## Fix

```bash
sudo systemctl restart jenkins
```

Check logs:

```bash
sudo journalctl -u jenkins
```

---

# 3️⃣ Java Not Installed

## Error

```bash
Jenkins requires Java
```

## Fix

```bash
sudo apt install openjdk-17-jdk -y
```

---

# 4️⃣ GitHub Authentication Failed

## Error

```bash
Invalid username or token
```

## Reason

GitHub removed password authentication.

## Fix

Use GitHub Personal Access Token (PAT).

---

# 5️⃣ Webhook Not Triggering Jenkins

## Fix

Verify webhook URL:

```bash
http://EC2-PUBLIC-IP:8080/github-webhook/
```

---

# 6️⃣ Docker Permission Denied

## Error

```bash
permission denied while trying to connect to Docker daemon socket
```

## Fix

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

---

# 7️⃣ Docker Build Failed

## Reasons

- Invalid Dockerfile
- Missing files
- Syntax errors

## Fix

Verify Dockerfile and project structure.

---

# 8️⃣ Port Already in Use

## Error

```bash
Bind for 0.0.0.0:5000 failed
```

## Fix

```bash
docker ps
docker stop container-name
docker rm container-name
```

---

# 9️⃣ Container Exits Immediately

## Fix

Check logs:

```bash
docker logs container-name
```

---

# 🔟 Jenkins Pipeline Syntax Error

## Error

```bash
WorkflowScript: unexpected token
```

## Fix

Validate Jenkinsfile syntax.

---

# 1️⃣1️⃣ Git Clone Failed

## Error

```bash
Repository not found
```

## Fix

Verify:

- repository URL
- PAT token
- GitHub access

---

# 1️⃣2️⃣ Docker Image Not Found

## Fix

```bash
docker images
```

Verify image creation.

---

# 1️⃣3️⃣ Jenkins Workspace Permission Issue

## Fix

```bash
sudo chown -R jenkins:jenkins /var/lib/jenkins
```

---

# 1️⃣4️⃣ EC2 Low Memory Issue

## Reason

t2.micro insufficient for Jenkins + Docker.

## Fix

Use:

```bash
t2.medium
```

---

# 1️⃣5️⃣ Flask App Not Accessible

## Fix

Use:

```python
app.run(host='0.0.0.0')
```

Open port 5000 in Security Group.

---

# 1️⃣6️⃣ Docker Daemon Not Running

## Fix

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

# 🧠 Key Learnings

Through this project, I gained hands-on experience with:

- Jenkins CI/CD Pipelines
- Docker Containerization
- GitHub Integration
- Linux Administration
- Shell Scripting
- AWS EC2 Deployment
- Troubleshooting & Debugging
- DevOps Automation

---

# 🏆 Interview Summary

## Explain Your Project

```text
In this project, I implemented a complete CI/CD pipeline using GitHub, Jenkins, Docker, and AWS EC2. Whenever code was pushed to GitHub, Jenkins automatically triggered the pipeline, pulled the latest code, built Docker images, and deployed the updated application to EC2. This automation reduced manual deployment effort, improved consistency, and accelerated software delivery.
```
🏆 Interview Answer
Q: What issues did you face during your CI/CD project?
Answer:During the project, I faced issues related to GitHub authentication, Docker permissions, Jenkins pipeline failures, webhook configuration, container port conflicts, and application accessibility. I resolved these by configuring GitHub Personal Access Tokens, assigning Docker permissions to Jenkins users, debugging Jenkinsfile syntax, opening required security group ports, and checking Docker container logs for troubleshooting.
