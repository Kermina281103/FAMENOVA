<img width="1021" height="408" alt="AdminDashboard" src="https://github.com/user-attachments/assets/5c2ef9cb-a739-4961-a95a-9d8bfc054816" />
<img width="1021" height="408" alt="Prescriptions02" src="https://github.com/user-attachments/assets/55977365-be9e-45c6-b0ad-89a4c2da3f56" />
<img width="1021" height="408" alt="Prescriptions" src="https://github.com/user-attachments/assets/e7e76054-8251-48b8-a0f1-9890afa4eb29" />
<img width="1021" height="408" alt="Categories" src="https://github.com/user-attachments/assets/bada2c93-70c5-41e4-86b5-30db1705c0a2" />
# Famenova API

ASP.NET Core Web API for **Famenova**, a pharmacy management and online pharmacy system: medicine catalog with stock by batch, customer orders with online payment, and prescription orders reviewed by a pharmacist.

Frontend repository: https://github.com/Kermina281103/fameova01 (branch `Front`)

## Features
- **Authentication**: register, login, refresh tokens, logout, forgot and reset password, email OTP. JWT with roles `Admin` and `Customer`.
- **Catalog**: categories, medicines, products and medicine batches with stock adjustment (admin writes).
- **Cart and orders**: cart, create order from cart, pay, cancel, my orders. Admin can ship, mark delivered, refuse, cancel and refund.
- **Online payment**: Paymob integration with a payment webhook.
- **Prescription orders**: customer uploads a prescription, the pharmacist reviews it, edits medicines, requests clarification and sends it for approval. Customer and admin have a message thread.
- **Admin dashboard API**: sales, KPIs, order status, inventory, top products, profit.
- Global exception handling and a consistent response format.

## Tech stack
C#, .NET 9, ASP.NET Core Web API, Entity Framework Core with SQL Server, ASP.NET Core Identity, JWT, Redis, AutoMapper, MailKit, Paymob, OpenAPI with Scalar.

## Architecture
Clean Architecture with five projects:
```
Famenova.API             controllers, middleware, startup
Famenova.Application     services and business logic
famenova.Domain          entities, constants, roles
famenova.Infrastructure  EF Core, repositories, JWT, payments, email
Famenova.Shared          DTOs and shared types
```
Patterns: Repository, Unit of Work, Specification, dependency injection.

## Getting started
Requirements: .NET 9 SDK, SQL Server, Redis.

```bash
git clone https://github.com/Kermina281103/FAMENOVA.git
cd FAMENOVA
git checkout feature/Front-contracts
cd Famenova.API
dotnet user-secrets set "EmailSettings:Password" "<your app password>"
dotnet ef database update
dotnet run
```
Set your SQL Server connection string and Redis address in `appsettings.json` or user-secrets. Never commit passwords or keys.

The API runs on https://localhost:7215. In development open `/scalar` for the API reference. CORS allows the Angular client at http://localhost:4200.

## Author
Kermina Maged. LinkedIn: https://www.linkedin.com/in/kerminamaged/
