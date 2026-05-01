# aws-ec2-ubuntu-manual-github-deploy

🚀 MERN Website Deployment on AWS EC2 (Ubuntu) using Private GitHub Repo & Docker

This project demonstrates manual deployment of a MERN stack application on an Ubuntu EC2 instance using Docker, with source code hosted in a private GitHub repository and authenticated via PAT + SSH keys.

🧰 Tech Stack
Cloud: Amazon Web Services EC2 (Ubuntu)
Containers: Docker
Code Hosting: GitHub (Private Repo)
Database: MongoDB
App Stack: MERN (MongoDB, Express, React, Node)


🖥️ Step 1 — Create EC2 Ubuntu Instance
Launch Ubuntu EC2
Storage: 70 GB
Allow ports: 22, 3000, 5000, 27017
Connect using SSH
ssh -i key.pem ubuntu@<EC2_PUBLIC_IP>
sudo su


🔐 Step 2 — Prepare GitHub Authentication (Windows)
Open Credential Manager → Remove all GitHub entries
GitHub → Settings → Developer Settings → Personal Access Token (Classic)
Generate token with admin permissions
Copy token

Clone via HTTPS once to cache credentials:

git clone https://github.com/<username>/<private-repo>.git

Use the token as password.


🧩 Step 3 — Update Project Code
Backend (server.js)
mongoose.connect("mongodb://mongo:27017/mern_demo")
Frontend (src/App.js)
const API_URL = 'http://<EC2_PUBLIC_IP>:5000/students';

Then:

git add .
git commit -m "Configured for EC2 Docker deployment"
git push


🔑 Step 4 — Configure SSH Key on EC2 for GitHub
git config --global user.name "your_username"
git config --global user.email "your_email"

ssh-keygen -t ed25519 -C "your_email"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
Copy the key → GitHub → Settings → SSH & GPG Keys → New SSH Key

Test:

ssh -T git@github.com


📥 Step 5 — Clone Private Repo using SSH
git clone git@github.com:<username>/<repo>.git
cd <repo>


🐳 Step 6 — Install & Configure Docker
apt update && apt upgrade -y
apt install docker.io -y
systemctl start docker
systemctl enable docker
usermod -aG docker ubuntu
systemctl restart docker
docker --version


🏗️ Step 7 — Build Docker Images
cd frontend
docker build -t frontend .

cd ../backend
docker build -t backend .

Check images:

docker images


🌐 Step 8 — Create Docker Network & Run Containers
docker network create mern-network

docker run -d --name mongo --network mern-network -p 27017:27017 mongo

docker run -d --name backend --network mern-network -p 5000:5000 backend

docker run -d --name frontend --network mern-network -p 3000:3000 frontend
♻️ MongoDB Container Management

Temporary start:

docker start mongo

Remove and recreate:

docker rm -f mongo
docker run -d --name mongo --network mern-network -p 27017:27017 mongo


🌍 Access the Application

Frontend:

http://<EC2_PUBLIC_IP>:3000

Backend API:

http://<EC2_PUBLIC_IP>:5000/students

✅ Outcome
Private repo securely cloned via SSH
MERN app containerized
MongoDB connected through Docker network
Website live on AWS EC2 public IP

📌 Notes
Ensure Security Group allows required ports
Replace <EC2_PUBLIC_IP> everywhere
Backend must connect to Mongo using service name mongo (Docker DNS)