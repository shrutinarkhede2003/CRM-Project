# CRM Software

A modern full-stack Customer Relationship Management (CRM) system developed using **Spring Boot**, **React.js**, and **MySQL**.  
This platform helps businesses manage customers, leads, tasks, and sales pipelines efficiently with secure authentication and role-based access control.

---

# Dashboard Preview

![CRM Dashboard](./img10.jpeg)

---

# Features

## User Authentication & Authorization
- JWT-based authentication
- Secure login & registration
- Role-based access (Admin / Sales Representative)
- Spring Security integration

## Customer Management
- Add, update, delete customers
- Store customer contact details
- Assign customers to sales representatives

## Lead Management
- Track potential clients
- Lead status management:
  - New
  - Contacted
  - Converted
  - Lost
- Assign leads to sales representatives

## Task Management
- Create and manage tasks
- Assign tasks to users
- Track task progress
- Due date and priority management

## Sales Pipeline Management
- Track sales deals
- Update deal status
- Revenue monitoring dashboard

## Dashboard Analytics
- Total revenue overview
- Customer statistics
- Active leads tracking
- Task completion monitoring
- Sales performance charts

---

# Tech Stack

## Frontend
- React.js
- Axios
- React Router
- Tailwind CSS / CSS

## Backend
- Java
- Spring Boot
- Spring Security
- JWT Authentication
- REST APIs

## Database
- MySQL

## Tools
- Swagger/OpenAPI
- Postman
- Git & GitHub

---

# Project Structure

```bash
CRM-Project/
│
├── crm-backend/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── model/
│   ├── security/
│   ├── dto/
│   └── application.properties
│
├── crm-frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── utils/
│   │   └── App.js
│
└── README.md
```

---

# API Endpoints

## Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register` | Register user |
| POST | `/api/login` | Login user |
| GET | `/api/users/me` | Get current user |

---

## Customer APIs

| Method | Endpoint |
|---|---|
| GET | `/api/customers` |
| GET | `/api/customers/{id}` |
| POST | `/api/customers` |
| PUT | `/api/customers/{id}` |
| DELETE | `/api/customers/{id}` |

---

## Lead APIs

| Method | Endpoint |
|---|---|
| GET | `/api/leads` |
| POST | `/api/leads` |
| PUT | `/api/leads/{id}` |
| DELETE | `/api/leads/{id}` |

---

## Task APIs

| Method | Endpoint |
|---|---|
| GET | `/api/tasks` |
| POST | `/api/tasks` |
| PUT | `/api/tasks/{id}` |
| DELETE | `/api/tasks/{id}` |

---

## Sales APIs

| Method | Endpoint |
|---|---|
| GET | `/api/sales` |
| POST | `/api/sales` |
| GET | `/api/sales/{id}` |
| PUT | `/api/sales/{id}` |

---

# Database Tables

- users
- customers
- leads
- tasks
- sales

---

# Security Features

- JWT Authentication
- Password Encryption
- Role-Based Authorization
- Protected Routes
- Secure REST APIs

---

# Installation & Setup

## Clone Repository

```bash
git clone https://github.com/shrutinarkhede2003/CRM-Project.git
```

---

# Backend Setup

## Navigate to Backend Folder

```bash
cd crm-backend
```

## Configure MySQL Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/crm_db
spring.datasource.username=root
spring.datasource.password=your_password
```

## Run Backend

```bash
mvn spring-boot:run
```

Backend runs on:

```bash
http://localhost:8080
```

---

# Frontend Setup

## Navigate to Frontend Folder

```bash
cd crm-frontend
```

## Install Dependencies

```bash
npm install
```

## Run Frontend

```bash
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# Swagger API Documentation

Access Swagger UI:

```bash
http://localhost:8080/swagger-ui.html
```

---

# Future Enhancements

- Email Notifications
- PDF/CSV Report Export
- Dark Mode Toggle
- Real-Time Notifications
- Advanced Analytics
- Mobile Responsive Improvements

---

# Testing

## Backend
- JUnit
- Mockito

## API Testing
- Postman
- Swagger UI

## Frontend
- Manual Testing
- Jest (Optional)

---

# Author

**Shruti Narkhede**

- GitHub: https://github.com/shrutinarkhede2003

---
