# TaskMinder - Task Management System

## 1. Introduction

### Overview
TaskMinder is a modern, multi-tenant task management platform designed to help users organize, track, and collaborate on tasks efficiently. It provides a seamless experience across devices, leveraging a Laravel API backend and a React.js frontend powered by **shadcn**. The application is deployed on AWS using **EC2, RDS, S3, API Gateway, Lambda, and CloudFront**.

### Key Features
- **User Authentication & Roles** (Admin, Manager, User)
- **Task Management** (Create, Assign, Update, Delete)
- **Task Categories & Priorities**
- **Notifications (Email/SMS)**
- **File Attachments & Storage (AWS S3)**
- **Search & Filtering**
- **Real-time Updates (WebSockets)**
- **Multi-Tenant Support** (Custom subdomains)
- **AWS-Powered Deployment**

---

## 2. Technology Stack

### Frontend
- **React.js** with **shadcn** UI components
- **React Router** for navigation
- **React Query** for API state management
- **Tailwind CSS** for styling

### Backend
- **Laravel API** (RESTful services)
- **Laravel Sanctum** for authentication
- **MySQL/PostgreSQL** (RDS) for database
- **Redis** for caching
- **AWS SNS/SES** for notifications

### AWS Services Used
- **EC2** – Hosts Laravel API
- **RDS** – Stores multi-tenant database
- **S3** – Stores task attachments and images
- **Lambda & API Gateway** – Serverless functions for notifications & automation
- **CloudFront** – Content delivery for faster frontend performance

---

## 3. System Architecture
TaskMinder follows a **multi-tier architecture**:
1. **Frontend (React.js)**
2. **Backend API (Laravel)**
3. **Database (RDS - MySQL/PostgreSQL)**
4. **Storage (S3 for attachments)**
5. **Authentication (Sanctum for API tokens)**
6. **Serverless Functions (AWS Lambda for automation)**
7. **Notifications (AWS SES/SNS for emails & SMS)**

---

## 4. Features Breakdown

### 4.1 User Management
- Sign up / Login
- Role-based permissions
- Profile management
- Multi-tenant support (subdomains per organization)

### 4.2 Task Management
- Create, assign, and update tasks
- Task categories (Work, Personal, etc.)
- Task priority levels (Low, Medium, High)
- Due date and deadline tracking

### 4.3 Task Collaboration
- Add comments to tasks
- File attachments (Stored on AWS S3)
- Real-time updates (WebSockets)
- Task activity history

### 4.4 Notifications
- Email reminders (AWS SES)
- SMS notifications (AWS SNS)
- Push notifications (Optional WebSockets implementation)

### 4.5 Search & Filtering
- Search tasks by keyword
- Filter by status, priority, assignee, or deadline
- Sort tasks based on urgency or completion rate

---

## 5. API Documentation

### Authentication
**Endpoint:** `/api/login`  
**Method:** `POST`   
**Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```
### Response

```json
{
  "token": "your-auth-token",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "user@example.com"
  }
}
```
### Create Task
**Endpoint:** `/api/tasks`  
**Method:** `POST`  
**Header:** `Authorization: Bearer {token}`    
**Body:**
```json
{
  "title": "Finish React UI",
  "description": "Complete the TaskMinder frontend design",
  "priority": "high",
  "due_date": "2025-02-10",
  "assigned_to": 2
}
```
### Response

```json
{
  "id": 101,
  "title": "Finish React UI",
  "status": "To Do",
  "priority": "high",
  "due_date": "2025-02-10",
  "assigned_to": 2
}
