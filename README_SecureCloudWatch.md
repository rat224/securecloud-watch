# 🚀 SecureCloud Watch  
### Cloud Security Monitoring Dashboard  

**Tech Stack:** React.js · Tailwind CSS · Vite · Java Spring Boot · REST API · H2 Database · Docker  

---

## 📌 Overview  
SecureCloud Watch is a full-stack cloud security monitoring dashboard that displays real-time alerts, IAM activity, suspicious login attempts, and cloud resource misconfigurations. It includes a modern React.js frontend and a Spring Boot backend with a clean, scalable architecture suitable for cloud integrations like AWS CloudTrail.

---

## 🛠 Features  
- 🔐 Token-based login (auth-ready structure)  
- 📊 Interactive charts with Recharts  
- 🚨 Real-time security alert panel  
- 🧩 Modular Spring Boot REST API  
- 🎨 Responsive UI with Tailwind CSS  
- 🗄 H2 in-memory database for development  
- 🐳 Docker support (frontend + backend)  
- 📦 Ready for future cloud integrations  

---

## 📁 Project Structure  
```
securecloud-watch/
├── backend/          # Spring Boot API
├── frontend/         # React Dashboard (Vite)
└── docker-compose.yml
```

---

## ▶️ Running the Backend  
Requirements: Java 17, Maven  
```
cd backend
mvn spring-boot:run
```
API Running at:  
http://localhost:8080/api/alerts

---

## ▶️ Running the Frontend  
Requirements: Node.js (v18+)  
```
cd frontend
npm install
npm run dev
```

Dashboard URL:  
http://localhost:5173

Login credentials:  
```
username: admin
password: password
```

---

## 🐳 Running with Docker (Full Stack)  
```
docker-compose up --build
```

Frontend → http://localhost:3000  
Backend → http://localhost:8080  

---

## 🔮 Future Enhancements  
- AWS CloudTrail log ingestion  
- WebSocket-based live alert streaming  
- Role-based access control  
- Vulnerability scanner module  
- PostgreSQL/MongoDB support  

---

## ⭐ If you like this project  
Please ⭐ star the GitHub repository!

