# TalentLens
### Recruiter-Focused Resume Analysis and Candidate Ranking Platform

TalentLens is a recruiter-focused resume analysis and candidate ranking platform built using **React, Java, Spring Boot Microservices, and MySQL**.

The application enables recruiters to manage users, authenticate securely, upload PDF resumes, extract resume text, analyze candidate information, calculate ATS-style scores, rank candidates, and manage candidate records through a centralized dashboard.

---

## 🌐 Live Demo

[Visit TalentLens Application](https://resume-ranking-frontend-kohf.onrender.com)

## 📂 GitHub Repository

[View TalentLens Repository](https://github.com/pratiksha-bawaskar/talentlens-resume-analyzer)

---

## ✨ Key Features

### 🔐 Authentication and User Management
- User registration and login
- JWT-based authentication
- Persistent user session
- Secure access to protected application resources

### 📄 Resume Management
- Upload PDF resumes
- Extract resume text using Apache PDFBox
- Process and analyze resume information
- Manage candidate information

### 📊 Resume Analysis and Candidate Ranking
- ATS-style resume scoring
- Candidate ranking based on calculated scores
- Candidate search and filtering
- Detailed candidate information view
- Candidate status management
- Download candidate reports

### 🏗️ Microservices Architecture
- API Gateway for routing client requests
- Eureka Server for service registration and discovery
- Separate User, Resume, and Ranking services
- REST API communication between application components

### 🖥️ Recruiter Dashboard
- Centralized candidate management
- Resume analysis results
- Candidate ranking overview
- TalentLens dashboard interface

---

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- Axios
- CSS
- Framer Motion
- React Icons

### Backend
- Java
- Spring Boot
- Spring Boot Microservices
- Spring Cloud API Gateway
- Spring Cloud Netflix Eureka
- Spring Web
- REST APIs
- JWT Authentication

### Database
- MySQL

### Resume Processing
- Apache PDFBox

### Deployment
- Render

---

## 🏗️ System Architecture

TalentLens follows a microservices architecture in which application functionality is divided into independent services.

```text
                     React Frontend
                           |
                           v
                      API Gateway
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
     User Service     Resume Service   Ranking Service
          |                |                |
          +----------------+----------------+
                           |
                           v
                      MySQL Database


                      Eureka Server
                (Service Registration
                  and Discovery)
```

### Microservices Overview

**1. API Gateway**

- Acts as the entry point for frontend requests.
- Routes requests to the appropriate backend services.

**2. Eureka Server**

- Provides service registration and discovery.
- Allows registered microservices to locate one another.

**3. User Service**

- Handles user creation and login.
- Manages authentication-related functionality.

**4. Resume Service**

- Handles PDF resume uploads.
- Extracts resume text using Apache PDFBox.
- Processes resume information.

**5. Ranking Service**

- Handles ATS-style scoring.
- Calculates candidate rankings.
- Supports candidate-related ranking operations.

**6. MySQL Database**

- Provides persistent storage for application data.

---

## 🔄 Application Workflow

1. Recruiter opens the TalentLens application.
2. Recruiter registers or logs in.
3. JWT authentication is used for protected requests.
4. Recruiter uploads a PDF resume.
5. Resume Service extracts text using Apache PDFBox.
6. Resume information is processed for analysis.
7. Ranking Service calculates ATS-style scores and candidate rankings.
8. Recruiter views candidate information and ranking results on the dashboard.
9. Recruiter can search, filter, manage candidate status, and download reports.

---

## 📁 Project Structure

The project is organized into frontend and backend microservice components.

```text
talentlens-resume-analyzer/
│
├── frontend/
│
├── backend/
│   ├── api-gateway/
│   ├── eureka-server/
│   ├── user-service/
│   ├── resume-service/
│   └── ranking-service/
│
└── README.md
```

*Note: This is a logical overview of the architecture. Update folder names to match the actual repository structure.*

---

## ⚙️ Application Setup

### Prerequisites

- Java Development Kit (JDK)
- Node.js and npm
- MySQL
- Git
- Maven

### 1. Clone the Repository

```bash
git clone https://github.com/pratiksha-bawaskar/talentlens-resume-analyzer.git
cd talentlens-resume-analyzer
```

### 2. Configure the Database

- Make sure MySQL is running.
- Create the required database.
- Configure the database URL, username, and password in the relevant service configuration files.

Do not commit actual database passwords or secret credentials to GitHub.

### 3. Start the Backend Services

Start the backend services according to their configuration and dependency order.

A typical startup order is:

1. Eureka Server
2. API Gateway
3. User Service
4. Resume Service
5. Ranking Service

Ensure that each service is configured with the correct database and service-discovery settings.

### 4. Start the Frontend

Open a separate terminal in the frontend directory:

```bash
npm install
npm start
```

Use the actual start script defined in the frontend `package.json`. If the project uses Vite, use `npm run dev` instead.

---

## 🔒 Security

- JWT-based authentication
- Protected application requests
- Centralized API request routing through API Gateway

Authentication and authorization behavior depends on the implemented security configuration of the individual services.

---

## 🚀 Deployment

The application is deployed using Render.

The frontend and backend services are deployed as separate application components. The frontend communicates with the backend through the configured API Gateway endpoint.

[Open Live Application](https://resume-ranking-frontend-kohf.onrender.com)

---

## 🔮 Future Enhancements

- Advanced resume analysis capabilities
- Improved candidate filtering
- Enhanced reporting and analytics
- Additional recruiter dashboard features
- Improved application security
- Expanded automated testing

---

## 👩‍💻 Author

**Pratiksha Bawaskar**

- GitHub: [pratiksha-bawaskar](https://github.com/pratiksha-bawaskar)
- Portfolio: [Visit My Portfolio](https://pratikshab-portfolio.netlify.app/)
