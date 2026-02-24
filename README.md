# Notes API

REST API built with ASP.NET Core and Entity Framework Core.

## 🚀 Features

- User registration
- Secure password hashing (ASP.NET Identity)
- SQLite database
- Entity Framework Core migrations
- Swagger documentation
- Clean project structure

## 🛠 Technologies

- ASP.NET Core
- Entity Framework Core
- ASP.NET Identity
- SQLite
- Swagger

## 📦 API Endpoints

### Authentication

POST /api/Auth/register

Registers a new user.

### Notes (in progress)

CRUD operations for notes.

## ▶️ How to run

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/NotesApi.git
```

Go to project folder:

```bash
cd NotesApi
```

Apply migrations:

```bash
dotnet ef database update
```

Run project:

```bash
dotnet run
```

Swagger available at:

```
http://localhost:5000/swagger
```

---

## 🎯 Project Purpose

This project was created as a backend learning project to practice:

- REST API development
- Authentication
- Database integration
- Clean architecture principles
- Git workflow