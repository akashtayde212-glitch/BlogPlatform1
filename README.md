# 📝 Blog Management System

A full-stack **Blog Management System** built using **Spring Boot**, **Spring Security**, **Thymeleaf**, and **PostgreSQL**. The application provides secure authentication and role-based authorization, allowing users to create and manage blog posts while administrators oversee platform activities.

---

## 📖 Project Overview

The Blog Management System is a role-based web application designed to enable users to create, manage, and publish blog posts securely. Administrators have additional privileges to manage users, moderate content, and review reports, ensuring effective platform management.

---

## 🚀 Features

### 🔐 Authentication & Authorization

* User Registration
* Secure Login
* Password Encryption using BCrypt
* Role-Based Access Control (Admin/User)
* Session-Based Authentication

### 👤 User Features

* User Dashboard
* Create New Blog Posts
* View Published Blogs
* Manage Personal Profile
* Submit and View Reports

### 🛠️ Admin Features

* Admin Dashboard
* Manage Users
* Manage Blog Posts
* Moderate User Posts
* Review User Reports

---

## 🔑 Role-Based Access

| Feature            | User | Admin |
| ------------------ | ---- | ----- |
| Register/Login     | ✅    | ✅     |
| Create Blog Post   | ✅    | ❌     |
| View Blogs         | ✅    | ✅     |
| Manage Own Profile | ✅    | ❌     |
| Manage Users       | ❌    | ✅     |
| Moderate Posts     | ❌    | ✅     |
| View Reports       | ❌    | ✅     |

---

## 🏗️ Tech Stack

| Technology      | Description                    |
| --------------- | ------------------------------ |
| Java            | Programming Language           |
| Spring Boot     | Backend Framework              |
| Spring Security | Authentication & Authorization |
| Spring Data JPA | Data Access Layer              |
| Hibernate       | ORM Framework                  |
| Thymeleaf       | Server-Side Templating Engine  |
| PostgreSQL      | Database                       |
| HTML5           | Frontend Markup                |
| CSS3            | Styling                        |
| Bootstrap       | Responsive UI                  |
| Maven           | Dependency Management          |
| Git & GitHub    | Version Control                |

---

## 🔒 Security Features

* Password encryption using BCrypt
* Role-based authorization
* Session-based authentication
* Protected routes using Spring Security
* Custom login page and access control

---

## 🛡️ Spring Security Configuration

* Custom login and logout functionality
* BCrypt password encoder
* URL-based authorization
* Role-based access restrictions
* Session management
* Access denied handling

---

## 🏛️ Application Architecture

```text
Client (Browser)
        ↓
Spring Boot Controllers
        ↓
Service Layer
        ↓
Repository Layer (JPA)
        ↓
PostgreSQL Database
```

---

## ⚙️ Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/akashtayde212-glitch/BlogManagementSystem.git
```

### Configure Database

Update the `application.properties` file:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/blogdb
spring.datasource.username=postgres
spring.datasource.password=your_password
```

### Run the Application

```bash
mvn spring-boot:run
```

Open your browser and visit:

```text
http://localhost:8080
```

---

## 📂 Project Structure

```bash
src
├── main
│   ├── java
│   │   └── com.tyss
│   │       ├── controller
│   │       ├── service
│   │       ├── repo
│   │       ├── entity
│   │       ├── dto
│   │       ├── config
│   │       └── security
│   │
│   └── resources
│       ├── templates
│       ├── static
│       └── application.properties
```

---

# 📸 Application Screenshots

## 🔐 Authentication

### Login Page

<img width="1912" height="910" alt="login-page" src="https://github.com/user-attachments/assets/07f796ea-a4be-4bc9-9176-a3a43af78889" />

### Register Page

<img width="1918" height="908" alt="register-page" src="https://github.com/user-attachments/assets/455df801-2fed-4934-97ab-21588fe9cec0" />

---

## 🛠️ Admin Dashboard

### Admin Dashboard

<img width="1892" height="898" alt="admin-dashboard" src="https://github.com/user-attachments/assets/5c1b8c74-d0bb-4743-b9e2-8de353531ac8" />

### Manage Blog Posts

<img width="1901" height="906" alt="manage-blog-posts" src="https://github.com/user-attachments/assets/c8d11d0c-28a3-4b8d-b48f-a13b4717b9d3" />

### Manage Users

<img width="1906" height="906" alt="manage-users" src="https://github.com/user-attachments/assets/426e1208-8c1b-4f9c-a2cc-e418e922ebfc" />

### Post Moderation

<img width="1902" height="898" alt="post-moderation" src="https://github.com/user-attachments/assets/4b5b9220-0e29-445b-bf72-592a326f12aa" />

### User Reports

<img width="1891" height="897" alt="user-reports" src="https://github.com/user-attachments/assets/d925d25d-86ee-470f-8f9b-0be7e5d31ecd" />

---

## 👤 User Dashboard

### User Dashboard

<img width="1908" height="902" alt="user-dashboard" src="https://github.com/user-attachments/assets/ca8fdf68-6d70-46f6-a0da-2a7e93ed9817" />

### User Home Page

<img width="1905" height="903" alt="user-home-page" src="https://github.com/user-attachments/assets/ba40a1a1-b4e2-46aa-bcce-c0694ed9dd46" />

### Create New Blog Post

<img width="1897" height="903" alt="create-new-user-blog-post" src="https://github.com/user-attachments/assets/046c4083-e04d-47be-a0db-c95c31bf1804" />

### User Profile

<img width="1898" height="897" alt="user-profile" src="https://github.com/user-attachments/assets/750b4f04-8d93-45cd-a0c3-8bd26542ddaf" />

---

## 📚 Key Learnings

* Implemented secure authentication and authorization using Spring Security.
* Developed role-based access control for Admin and User modules.
* Built CRUD operations using Spring Data JPA and Hibernate.
* Integrated PostgreSQL with Spring Boot.
* Designed dynamic web pages using Thymeleaf.
* Applied layered architecture (Controller-Service-Repository pattern).
* Followed the MVC design pattern.
* Used Dependency Injection provided by the Spring Framework.

---

## 👨‍💻 Author

**Akash Tayde**


