# 🎨 PeerLink UI

Frontend for the **PeerLink P2P file sharing app**, built with **Next.js**, **TypeScript**, and **Tailwind CSS**.

---

## ✨ Features

- Drag & drop file upload  
- Share & receive files via invite codes  
- Responsive, modern interface  

---

## ⚡ Prerequisites

- Node.js **18+** + npm  
- Java **11+** (for backend server)  

---

## 🚀 Setup & Run

**Install deps**
```bash
cd ui
npm install
```

**Dev server (port 3000)**
```bash
npm run dev
```
**Production build**
```bash
npm run build
npm start
```

🔄 How to Use

-> Share a file → Upload via UI → Get invite code → Share code
-> Receive a file → Enter invite code → Download directly

🖥️ Backend Integration

Requires Java backend on http://localhost:8080
. Start it from project root:
   mvn clean package
   java -jar target/p2p-1.0-SNAPSHOT.jar

📂 Structure

   src/app → Next.js pages
   src/components → React components
   public/ → Static assets

