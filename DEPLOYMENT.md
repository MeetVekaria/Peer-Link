# 🚀 PeerLink Deployment Guide

This guide shows how to deploy **PeerLink** (Java backend + Next.js frontend) on different environments.

---

## 🔹 Option 1: Local Network

1. Build backend + frontend:
   ```bash
   mvn clean package
   cd ui && npm run build && cd ..

2. Run backend:
   ```bash
   java -jar target/p2p-1.0-SNAPSHOT.jar


3. Run frontend (prod mode):
   ```bash
   cd ui && npm start

➡️ Access at http://localhost:3000

Share your local IP with peers on the same network.

## 🔹 Option 2: Docker

Files provided:

-> Dockerfile.backend
-> Dockerfile.frontend
-> docker-compose.yml

Run:
   docker-compose up -d


➡️ Frontend → http://localhost:3000
➡️ Backend → http://localhost:8080

## 🔹 Option 3: Cloud
Backend

-> Heroku
   ```bash
   heroku create peerlink-backend
   git push heroku main

-> Railway: Connect repo → Build command mvn clean package → Start command java -jar target/p2p-1.0-SNAPSHOT.jar

Frontend

-> Vercel (recommended for Next.js): Set root dir = ui
-> Netlify: Build with npm run build → Deploy ui/out

## 🔹 4. VPS Deployment

For full control, use a VPS (e.g., DigitalOcean, AWS EC2).

-> Automated Setup
   chmod +x vps-setup.sh
   ./vps-setup.sh

-> Manual Setup

# Install dependencies
sudo apt update
sudo apt install -y openjdk-17-jdk nodejs npm nginx certbot python3-certbot-nginx

# Clone repo
git clone https://github.com/your-repo/peerlink.git
cd peerlink

# Build backend
mvn clean package

# Build frontend
cd ui
npm install
npm run build
cd ..

# Run backend with PM2
pm2 start --name peerlink-backend java -- -jar target/p2p-1.0-SNAPSHOT.jar

# Run frontend with PM2
cd ui
pm2 start npm --name peerlink-frontend -- start


-> Configure Nginx Reverse Proxy

   sudo cp nginx.conf.example /etc/nginx/sites-available/peerlink
   sudo ln -sf /etc/nginx/sites-available/peerlink /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx

-> Enable HTTPS with Let’s Encrypt

   sudo certbot --nginx -d yourdomain.com   

🔹 P2P Considerations

-> Open port range 49152–65535 on router & firewall
-> For wide-scale internet use, consider STUN/TURN servers
-> Always enable HTTPS, authentication, and encryption in production   