# Task-Management-System
# 🚀 Task Management System

A full-stack Task Management System developed using **Spring Boot, Hibernate, JPA, PostgreSQL, REST APIs, and HTML**.  
The application enables users to register, log in, and manage their tasks efficiently through complete CRUD operations with proper User-Task relationship mapping.

# 📌 Features

## 👤 User Module
- User Registration
- User Login
- View User Details
- User-specific Task Management

## 📋 Task Module
- Create Task
- View All Tasks
- View Tasks By UserID
- Update Tasks
- Delete Tasks

## 🔗 Relationship Mapping
- One-to-Many relationship between Users and Tasks
- Each user can manage multiple tasks

## 🌐 Frontend Integration
- HTML-based frontend pages
- Form handling integrated with Spring Boot backend
- Navigation between pages using links and controller redirects
  
# 🛠️ Tech Stack

| Technology |         | Purpose |
|------------|         | ----------|
| Java |               | Programming Language |
| Spring Boot |        | Backend Framework |
| Spring Data JPA |    | Database Operations |
| Hibernate |          | ORM Framework |
| MySQL |              | Relational Database |
| REST APIs |          | Backend Communication |
| HTML |               | Frontend Pages |
| Maven |              | Dependency Management |

# 🏗️ Project Architecture
Controller Layer
        ↓
Service Layer
        ↓
Repository Layer
        ↓
Database (PostgreSQL)

# 📂 Project Structure
src/main/java
│
├── controller
│       UserController
│       TaskController
├── service
│       UserService
│       UserServiceImpl
│       TaskService
│       TaskServiceImpl
├── repository
│       UserRepository
│       TaskRepository
├── entities
│       User
│       Task
src/main/resources/static
├── index.html
├── register.html
├── login.html
├── dashboard.html
├── operations.html
├── add-task.html
├── update-task.html
├── delete-task.html
└── other frontend pages

# ⚙️ Functional Flow

User Registration/Login
            ↓
        Dashboard
            ↓
      Task Operations
(Create / View / Update / Delete)

# 🔥 REST API Endpoints

## 👤 User APIs

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/user/register` | Register User |
| GET | `/user/{id}` | Get User By ID |
| GET | `/user` | Get All Users |

## 📋 Task APIs

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/task/{userId}` | Create Task For User |
| GET | `/task` | Get All Tasks |
| GET | `/task/{taskId}` | Get Task By ID |
| GET | `/task/user/{userId}` | Get Tasks By User |
| PUT | `/task/update` | Update Task |
| DELETE | `/task/delete` | Delete Task |

# 💻 Frontend Pages

| Page | Purpose |
|------|----------|
| `index.html` | Home Page |
| `register.html` | User Registration |
| `login.html` | User Login |
| `dashboard.html` | User Dashboard |
| `operations.html` | Task Operations Menu |
| `add-task.html` | Add Task |
| `update-task.html` | Update Existing Task |
| `delete-task.html` | Delete Task |

# 🧠 Key Concepts Implemented

- Spring Boot MVC Architecture
- RESTful API Development
- Hibernate ORM
- JPA Entity Relationships
- CRUD Operations
- Form Handling
- Layered Architecture
- Database Integration
- Frontend & Backend Integration
  
# 📈 Future Enhancements

- JWT Authentication
- Session Management
- Role-Based Authorization
- Validation & Exception Handling
- CSS / Bootstrap UI Improvements
- Task Status Tracking
- Cloud Deployment
  
# 🎯 Learning Outcomes

Through this project, I gained practical experience in:
- Building full-stack applications using Spring Boot
- Designing REST APIs
- Implementing JPA/Hibernate relationships
- Integrating frontend forms with backend services
- Structuring scalable Java applications
- Managing relational databases with MySQL
  
# 👨‍💻 Author
Developed by Chandanpreet kaur
