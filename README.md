# .NET 9 Web API Template

Starter template for building RESTful APIs with .NET 9 using a modular, production-ready architecture. Includes Swagger/OpenAPI, JWT Authentication, and Entity Framework Core (MySQL via Pomelo).

## Features

- **.NET 9 Web API**
- **EF Core (Pomelo MySQL)** + migrations
- **JWT Bearer Authentication**
- **Swagger/OpenAPI**
- **Modular architecture**: Controllers, Services, Repositories, DTOs, Mappings, etc.

## Technologies & Packages

- Pomelo.EntityFrameworkCore.MySql
- Microsoft.EntityFrameworkCore.Design
- Microsoft.EntityFrameworkCore.Tools
- Microsoft.AspNetCore.Authentication.JwtBearer
- Swashbuckle.AspNetCore

## Project Structure

- **Controllers/**: API endpoints.
- **Models/**: Entity/domain models (POCO).
- **Data/**: `DbContext`, EF configuration, seeding (if any).
- **Services/**: Business logic.
- **Repositories/**: Data access and abstraction.
- **Dtos/**: Request/response objects.
- **Mappings/**: DTO <-> Model mapping (e.g., AutoMapper).
- **Helpers/**: General utilities.

## Prerequisites

- .NET SDK 9.x
- MySQL Server 8.x
- (Optional) EF Core CLI

## Configuration

Edit `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=YourDbName;User=your_user;Password=your_password;TreatTinyAsBoolean=true;"
  },
  "Jwt": {
    "Issuer": "your-issuer",
    "Audience": "your-audience",
    "Key": "your-very-strong-secret-key",
    "ExpiresInMinutes": 60
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Information"
    }
  },
  "AllowedHosts": "*"
}
```