# 🏛️ Panchayat AI Backend

An **AI-powered Panchayat/Society management backend** built with Spring Boot that allows residents to ask questions about rules and regulations using natural language.

## 🚀 Features

- 🔐 User authentication & role-based authorization
- 👨‍💼 Admin/Secretary can upload and delete rulebook PDFs
- 👤 Residents can ask questions about Panchayat/Society rules
- 🤖 AI-powered answers based on uploaded rulebooks
- 🗄️ MySQL database integration
- 📱 Backend designed for mobile/web frontend integration

## 🛠️ Tech Stack

- **Java 21**
- **Spring Boot 4**
- **Spring Security**
- **Spring Data JPA / Hibernate**
- **MySQL**
- **REST APIs**
- **AI / LLM**

## 🔄 Workflow

```text
Rulebook PDF
     ↓
Document Processing
     ↓
AI / Knowledge Base
     ↓
Resident Question
     ↓
AI Generated Answer
```

## ⚙️ Run Locally

```bash
git clone https://github.com/<your-username>/panchayat-ai-backend.git
cd panchayat-ai-backend
mvn spring-boot:run
```

Configure your **MySQL database and AI API credentials** in `application.properties` or environment variables.

## 🎯 Objective

To make Panchayat/Society rules **easy to access and understand** by allowing residents to simply ask questions instead of manually searching through lengthy rulebook documents.

## 👨‍💻 Developer

**Ujjwal Kumar Rai**  
B.Tech CSE | Java Backend & Cybersecurity Enthusiast
