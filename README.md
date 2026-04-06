# SmartHospital Management System

A full-stack Hospital Management System built using ASP.NET Core (Web API + MVC).
This project enables management of doctors, patients, departments, and appointments.

---

## Features

* Doctor Management (Add, View)
* Department Management
* Patient Management
* Appointment Booking System
* Admin Dashboard
* Authentication using JWT
* MVC Frontend with Web API Backend

---

## Project Structure

```
SmartHospital/
│
├── SmartHospital.API
│   ├── Controllers
│   ├── Models
│   ├── DTOs
│   ├── Services
│   ├── Repositories
│   └── Data
│
├── SmartHospital.MVC
│   ├── Views
│   ├── Controllers
│   └── ViewModels
│
└── SmartHospital.sln
```

---

## Technologies Used

* ASP.NET Core Web API
* ASP.NET Core MVC
* Entity Framework Core
* SQL Server
* Bootstrap
* JWT Authentication
* AutoMapper

---

## Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

---

### 2. Configure Database

Update connection string in `appsettings.json`:

```
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=SmartHospitalDB;Trusted_Connection=True;"
}
```

---

### 3. Apply Migrations

```
dotnet ef database update
```

---

### 4. Run the Application

```
dotnet run
```

---

## API Authentication

This project uses JWT authentication.

Example header:

```
Authorization: Bearer <your-token>
```

---

## Future Improvements

* Billing system
* Email notifications
* Role-based authorization
* Improved UI responsiveness

---

## Author

Priti Kumari

---

## Support

If you find this project useful, consider giving it a star on GitHub.
