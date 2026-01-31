# Noava Project Setup & Overview

Welcome to **Noava**, our flashcard-based learning platform built specifically for schools and classroom environments. This page documents the main versions, setup commands, secrets templates, and project structure to help all team members get started quickly.

---

## 1. Technology Versions

| Technology                  | Version          |
|------------------------------|----------------|
| Node.js                      | 20              |
| React                        | 18              |
| Tailwind CSS                 | 3               |
| Flowbite React               | 4               |
| .NET                         | 8               |
| Npgsql EF Core (PostgreSQL)  | 8               |
| PostgreSQL                   | 18              |
| Clerk                        | 5               |


---

## 2. User Secrets (secrets.json)

```json
{
    "ConnectionStrings": {
        "NoavaDatabaseLocal": "",
        "AzureBlobStorage": ""
    },
  "Clerk": {
    "SecretKeyDefault": "",
    "FrontendApiUrl": ""
  }
}
```

--- 

## 3. EF Core Migration Commands

Once your `NoavaDbContext` and entity configurations are ready, run:

```powershell
# Create the initial migration
dotnet ef migrations add AddModelTable--project noava

# Apply the migration to the database 
dotnet ef database update --project noava

# Show all migrations
dotnet ef migrations list --project noava
```

> Use a new migration name when adding new entities like `AddDecksTable`

---

## 4. Route-Based Project Structure
Noava is organized around routes, both in the frontend and backend. Each route corresponds to a page (frontend) or endpoint (backend) and has its own folder containing all code relevant to that route. Shared code, such as UI components, utility functions, or database models, are placed in common folders.

```bash
/frontend/src
├─ /assets
├─ /pages
│   ├─ /Decks
│   ├─ /Cards
│   └─ /Login
├─ /shared
    ├─ /components
    ├─ /hooks
    ├─ /services

/backend
├─ /Controllers
│   ├─ /Decks
│   ├─ /Cards
│   └─ /Login
├─ /Mappers
│   ├─ /Decks
│   ├─ /Cards
├─ /Models
│   ├─ /Enums
│   ├─ /Requests
│   ├─ /Decks
├─ /DTOs
│   ├─ /Request
│   ├─ /Response
├─ /Repositories
│   ├─ /Decks
│   ├─ /Cards
│   └─ /Login
├─ /Services
│   ├─ /Decks
│   ├─ /Cards
│   └─ /Login
├─ /Data
│   ├─ /Configurations
│   ├─ NoavaDbContext.cs
└─ Program.cs
```

## 5. Swagger API UI
Our backend API documentation can be found by starting the .NET backend application and navigating to http://localhost:5000/swagger/index.html in your browser. This is only available in dev.
