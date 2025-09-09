# 🔗 PeerLink – P2P File Sharing

PeerLink is a **peer-to-peer file sharing app** where users can upload files and share them directly via **invite codes (ports)**.  
Simple, direct, no central storage.

---

## 📂 Project Structure

- **Backend (Java, Maven)** – `src/main/java/p2p`
  - `App.java` → Entry point  
  - `controller/` → REST APIs  
  - `service/` → Business logic  
  - `utils/` → Helpers  
- **Frontend (Next.js)** – `ui/`
  - `src/app` → Pages  
  - `src/components` → UI components  

---

## ✨ Features

- Drag & drop upload  
- Invite code–based sharing  
- Direct P2P transfer between peers  
- Modern responsive UI  

---

## ⚡ Prerequisites

- Java 11+  
- Maven  
- Node.js 18+ + npm  

---

## 🚀 Getting Started

### Quick Start

**Linux/macOS**
```bash
./start.sh


Windows

start.bat


This builds the backend and launches both backend + frontend servers.

Manual Setup

Backend

mvn clean package
java -jar target/p2p-1.0-SNAPSHOT.jar


➡️ Runs at http://localhost:8080


🔄 How It Works

1. Upload → File goes to backend → Unique invite code (port) generated

2. Share → Invite code sent to peer

3. Download → Peer enters code → Direct transfer starts

🏗️ Architecture
[ Next.js UI ] ⇆ [ Java Server ] ⇆ [ Peer Device ]

-> UI handles upload, download, and invite input

-> Backend manages file storage & port codes

-> Peer connects directly to host for transfer

🧩 Low-Level Design (LLD)
classDiagram
    class NextJSApp { +upload() +download() +connect() }
    class FileUploadComponent { +dragDrop() +validate() }
    class FileDownloadComponent { +enterCode() +progress() }
    class App { +main() +startServer() }
    class FileController { +uploadFile() +generateCode() }
    class FileService { +store() +transfer() }
    class FileUtils { +validate() +generatePort() }

    NextJSApp --> FileUploadComponent
    NextJSApp --> FileDownloadComponent
    FileUploadComponent --> FileController
    FileDownloadComponent --> FileController
    FileController --> FileService
    FileService --> FileUtils


🔐 Security Notes

-> Currently no encryption or authentication. For production add:
-> HTTPS/TLS
-> User authentication
-> File encryption
-> Port validation

🚢 Deployment

Options:

-> Local network
-> Docker (docker-compose.yml, backend/frontend Dockerfiles)
-> Cloud (Heroku, Railway, Vercel, Netlify)
-> VPS

For details, see DEPLOYMENT.md.