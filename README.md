# Smart Egypt Explorer — AI-Powered Tourism Platform (Graduation Project)

Backend system for a full-stack AI-powered tourism platform designed to help travelers explore Egypt with AI-generated itineraries, a rich cultural InfoBank, real-time multilingual voice translation, QR ticket booking, and an Admin/Business Dashboard API.

---

## Architecture & Highlights

- **6-Layer Onion Architecture** organized across **7 projects** in a single .NET solution for clean separation of concerns, testability, and maintainability
- **45+ RESTful API Endpoints** backed by **20+ Entity Framework Core tables** in SQL Server
- **Cross-Platform AI Integration** bridging ASP.NET Core with Python FastAPI services (handling serialization and JSON casing differences cleanly across services)
- **Production Deployment** on Monster ASP.NET Hosting

### Solution Structure

- `Core/` — Domain entities, service abstractions, and business logic
- `Infrastructure/` — Data persistence, EF Core context, and external service implementations
- `Shared/` — Shared DTOs and cross-cutting models
- `SmartEgyptExplorer/` — ASP.NET Core Web API presentation layer
- `SmartEgyptExplorer.Web.sln` — Visual Studio solution file

---

## Key Features

- **AI Trip Planner:** Integrated with a Python FastAPI AI model to generate and persist complete multi-day itineraries (days, activities, meals, hotels, and budget breakdowns) to SQL Server.
- **Egypt InfoBank:** Seeded **3,779+ curated records** via a custom CSV data seeder, exposed through paginated and filterable public REST endpoints.
- **Session-Based Voice Translation:** Text and audio translation integrating a Python FastAPI Speech-to-Speech AI pipeline supporting **Arabic, English, French, and German**.
- **Ticket Booking & QR Generation:** Automated pricing calculation, unique booking ID generation, and QR code ticket issuance.
- **Admin & Business Dashboard API:** Separate API surface with dedicated JWT authentication and an approval workflow pipeline for business owners.

---

## Tech Stack

- **Backend:** C#, ASP.NET Core Web API, Entity Framework Core, LINQ
- **Database:** Microsoft SQL Server
- **Architecture & Patterns:** 6-Layer Onion Architecture, Repository & Unit of Work, DTO Mapping, Custom CSV Seeding
- **Security:** JWT Authentication & Role-Based Authorization
- **AI Integration:** Python FastAPI (Trip Planning & Speech-to-Speech Translation pipelines)
- **Tools & Deployment:** Swagger / OpenAPI, Postman, Git, GitHub, Monster ASP.NET Hosting

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Mohamed3-Said/SmartEgyptExplorer.Web.git
   cd SmartEgyptExplorer.Web
   ```
2. **Configure settings**
   Update the SQL Server connection string, JWT settings, and FastAPI AI service base URLs in `appsettings.json` (or User Secrets).
3. **Apply EF Core migrations**
   ```bash
   dotnet ef database update
   ```
4. **Run the API**
   ```bash
   dotnet run
   ```
   Open Swagger UI in your browser to explore and test the endpoints.

---

## Author

**Mohamed Saeed** — Backend .NET Developer  
[LinkedIn](https://www.linkedin.com/in/mohamed-saeed3) · [GitHub](https://github.com/Mohamed3-Said)
