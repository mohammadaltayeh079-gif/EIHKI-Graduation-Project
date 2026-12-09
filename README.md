
# EIHKI - Mental Well-being Application

A mental well-being application developed as a university graduation project.

## About The Project

EIHKI is a mental well-being application designed to provide users with access to psychological support services through a digital platform.

The project includes a mobile application, an administrative interface, a backend system, and a database.

## Project Architecture

The project is divided into four main components:

| Component | Description |
|---|---|
| Backend | Handles business logic, APIs, and application services. |
| App Frontend | Mobile application for users. |
| Admin Frontend | Administrative interface for managing the platform. |
| Database | Stores and manages application data. |


## System Architecture

The system follows a centralized backend architecture where both the mobile application and the admin dashboard communicate with the same Backend API.

```mermaid
flowchart TD
    A[App Frontend - React Native]
    B[Admin Frontend]
    C[Backend API - ASP.NET Core]
    D[Database - SQL Server]

    A <--> C
    B <--> C
    C <--> |ADO.NET| D
```

## Technologies Used

- C#
- ASP.NET Core Web API
- ADO.NET
- Microsoft SQL Server
- React Native

## My Contribution

My main responsibility in this project was Backend Development.

My work focused on:

- Developing backend functionality using C#.
- Building Web APIs.
- Working with SQL Server.
- Database integration using ADO.NET.
- Supporting communication between the backend and frontend.

## Project Repositories

The project is organized into four separate repositories:

- [Backend](https://github.com/mohammadaltayeh079-gif/backend)
- [App Frontend](https://github.com/mohammadaltayeh079-gif/app_frontend)
- [Admin Frontend](https://github.com/mohammadaltayeh079-gif/admin_frontend)
- [Database](https://github.com/mohammadaltayeh079-gif/database)

## Project Status

Completed - University Graduation Project.

## Developer

Mohammad Altayeh

GitHub: [mohammadaltayeh079-gif](https://github.com/mohammadaltayeh079-gif)
