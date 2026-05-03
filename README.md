# 🏥 AmazeCare - Healthcare Management System

AmazeCare is a full-stack healthcare management system designed to streamline hospital operations by providing a centralized platform for patients, doctors, and administrators.

The system enables efficient management of patient records, doctor schedules, and appointment bookings while ensuring secure and scalable data handling.

---

## 🚀 Features

### 👤 Authentication & Security

* Secure login using JWT authentication
* Role-based access control (Admin, Doctor, Patient)
* Protected API endpoints

### 🩺 Doctor Management

* Add, update, and manage doctor details
* Assign specializations and schedules
* Automated time-slot generation

### 🧑‍🤝‍🧑 Patient Management

* Create and manage patient records
* Prevent duplicate patient entries
* Maintain patient history

### 📅 Appointment Management

* Book appointments based on doctor availability
* Filter by specialization, name, or date
* Appointment status handling (Pending / Approved / Rejected)
* Prevent double-booking of slots

### ⚙️ Admin Controls

* Manage doctors, patients, and appointments
* Monitor system activity
* Control scheduling and availability

---

## 🏗️ System Architecture

The application follows a layered architecture:

* **Frontend (Presentation Layer):** React.js
* **Backend (Application Layer):** Spring Boot (Java)
* **Database (Data Layer):** AWS RDS

This separation ensures scalability, maintainability, and efficient system performance.

---

## 🛠️ Tech Stack

### Frontend

* React.js
* HTML, CSS
* JavaScript

### Backend

* Java (Spring Boot)
* RESTful APIs

### Database

* AWS RDS (Relational Database)

### Tools

* Git & GitHub
* Postman (API testing)
* IntelliJ / VS Code

---

## 🔄 Workflow

1. User interacts with the frontend UI
2. Request is sent to backend via REST API
3. Backend processes business logic
4. Data is stored/retrieved from database
5. Response is sent back to frontend

---

## 📡 Sample API Endpoints

| Method | Endpoint           | Description         |
| ------ | ------------------ | ------------------- |
| POST   | `/api/auth/login`  | User authentication |
| GET    | `/api/doctors`     | Get doctor list     |
| POST   | `/api/patient`     | Add patient         |
| POST   | `/api/appointment` | Book appointment    |

---

## 🔐 Security

* JWT-based authentication
* Role-based authorization
* Input validation for data integrity

---

## 📊 Key Highlights

* Automated doctor scheduling system
* Duplicate patient prevention logic
* Cloud-based scalable database
* Modular and maintainable architecture
* Efficient API communication

---

## ⚠️ Limitations

* No real-time notifications
* Basic UI design
* No mobile application support

---

## 🔮 Future Enhancements

* Email/SMS notifications for appointments
* Mobile application support
* Advanced analytics dashboard
* Real-time chat/consultation
* Improved UI/UX design
* Multi-factor authentication

---

## 📂 Project Structure

```
AmazeCare/
├── Amazecare-backend/
├── Amazecare-frontend/
```

---

## 🧪 Setup Instructions

### 1. Clone Repository

```
git clone https://github.com/supriyachandra/Amazecare.git
```

### 2. Backend Setup

```
cd Amazecare-backend
# configure application.properties
mvn spring-boot:run
```

### 3. Frontend Setup

```
cd Amazecare-frontend
npm install
npm run dev
```

---

## 🎯 Conclusion

AmazeCare provides a scalable and efficient solution for managing healthcare operations by integrating modern technologies such as React, Spring Boot, and AWS RDS. It simplifies workflows, improves data consistency, and enhances user experience across all roles.

---
