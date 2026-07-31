# 🔧 Mechanic Shop Workshop

A modern workshop management system built with **ASP.NET Core** following **Clean Architecture** and **CQRS** principles.

The project simulates a real-world backend architecture while focusing on scalability, maintainability, and clean software design. It serves as a practical implementation of modern .NET development practices rather than a simple CRUD application.

---

## ✨ Features

- 👤 Customer Management
- 🚗 Vehicle Management
- 🔧 Workshop & Service Operations
- 🔐 JWT Authentication & Authorization
- 📦 Clean Architecture
- ⚡ CQRS Pattern
- 🗄️ Entity Framework Core
- 📚 Swagger / OpenAPI
- 📝 Logging with Serilog
- 📊 Monitoring using Seq
- 🐳 Docker Support
- 🌐 Blazor Frontend
- 📌 API Versioning
- ⚙️ Dependency Injection
- 🛡️ Global Exception Handling
- 🚀 Production-Oriented Architecture

---

# 🏗️ Architecture

The solution follows **Clean Architecture** to separate responsibilities and improve maintainability.

```
Presentation
│
├── Blazor
├── Web API
│
Application
│
Domain
│
Infrastructure
```

### Design Patterns

- Clean Architecture
- CQRS
- Repository Pattern
- Dependency Injection
- Result Pattern
- Unit of Work (EF Core)

---

# 🛠️ Tech Stack

| Technology | Usage |
|------------|------|
| ASP.NET Core | Backend |
| Blazor | Frontend |
| C# | Programming Language |
| Entity Framework Core | ORM |
| SQL Server | Database |
| JWT | Authentication |
| Swagger | API Documentation |
| Docker | Containerization |
| Serilog | Logging |
| Seq | Log Visualization |
| Git & GitHub | Version Control |

---

# 📂 Project Structure

```
MechanicShopWorkshop
│
├── API
├── Application
├── Domain
├── Infrastructure
├── Blazor
└── Shared
```

Each layer has a dedicated responsibility following Clean Architecture principles.

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/jawadalkatreeb-05/MechanicShopWorkshop.git
```

---

## Run the Project

```bash
dotnet restore
dotnet build
dotnet run
```

or

Run directly using Visual Studio.

---

# 🐳 Docker

The project supports Docker for containerized deployment.

```bash
docker compose up --build
```

---

# 📖 API Documentation

Swagger UI is available after running the API.

```
https://localhost:{PORT}/swagger
```

---

# 📸 Screenshots

> Screenshots will be added soon.

- Blazor Dashboard
- Swagger UI
- Login Page
- Workshop Management
- Database Diagram

---

# 🎯 Learning Objectives

This project was created to practice real-world backend development concepts including:

- Scalable Software Architecture
- Domain Separation
- CQRS
- Authentication & Authorization
- Logging & Monitoring
- Docker
- API Design
- Clean Code Principles

---

# 🚧 Future Improvements

- Redis Caching
- Background Services
- RabbitMQ Integration
- Email Notifications
- Unit Testing
- Integration Testing
- CI/CD Pipeline
- Cloud Deployment (Azure)

---

# 👨‍💻 Author

**Jawad Alkatreeb**

Backend .NET Developer

📧 LinkedIn:
https://linkedin.com/in/jawad-alkatreeb

🌐 Portfolio:
https://jawadalkatreeb-05.github.io/MyPortfolio/

💻 GitHub:
https://github.com/jawadalkatreeb-05

---

# ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
