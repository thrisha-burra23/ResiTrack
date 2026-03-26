# ResiTrack – Smart Apartment Complaint Management System

ResiTrack is a role-based complaint management platform designed for apartment communities. It enables residents to raise complaints, administrators to manage them, and staff to resolve issues efficiently.

---

## 🚧 Project Status

This project is currently under active development.

* Backend authentication system is completed ✅
* Frontend integration is in progress 🚧
* Core system architecture is defined

---

## Architecture

```
Frontend (React)
        ↓
Backend API (Node.js / Express)
        ↓
Database (MongoDB)
```

Future integrations:

* Redis (caching, rate limiting)
* Socket.IO (real-time updates)

---

## Key Features (Planned)

* Role-based access (Resident, Admin, Staff)
* Complaint lifecycle tracking
  OPEN → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED
* Real-time updates
* JWT authentication
* Scalable API design

---

## Tech Stack

### Frontend

* React
* React Router
* React Hook Form
* Tailwind CSS
* shadcn/ui

### Backend

* Node.js
* Express.js
* MongoDB
* JWT Authentication
* Zod Validation

---

## Repositories

Frontend:
https://github.com/thrisha-burra23/ResiTrack-Frontend

Backend:
https://github.com/thrisha-burra23/ResiTrack-Backend

---

## Setup Instructions

### Backend

```bash
cd resitrack-backend
npm install
npm run dev
```

### Frontend

```bash
cd resitrack-frontend
npm install
npm run dev
```

---

## Future Improvements

* Complaint module implementation
* Role-based dashboards
* Redis caching
* Real-time communication
* AI-based complaint categorization

---

## Author

Thrisha
