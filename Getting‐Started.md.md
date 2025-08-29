# Getting Started

## Clone
```bash
git clone https://github.com/<org>/<repo>.git
cd CompaticaChallenge

### Backend (ASP.NET Core 7)
`cd CompaticaChallenge`
`dotnet run`

API starts on:
http://localhost:5180/
https://localhost:7110/

### Frontend (Angular)
`cd ClientApp`
`npm install`
`npm start`

UI starts on http://localhost:4200/
![CleanShot 2025-08-29 at 12 38 17@2x](https://github.com/user-attachments/assets/e02fc9c1-2131-4000-8da1-f22f5f883aaf)


---

## 3. Architecture.md
```markdown
# Architecture

## High-Level Overview
```mermaid
flowchart TD
    subgraph Client
        UI[Angular UI - Leaflet Map + Table]
    end

    subgraph Backend
        API[ASP.NET Core API]
        DB[(SQLite Datasets per Tenant)]
    end

    subgraph Testing
        UT[xUnit Unit Tests]
        E2E[Playwright E2E Tests]
        CI[GitHub Actions CI/CD]
    end

    UI --> API
    API --> DB
    UT --> API
    E2E --> UI
    CI --> UT
    CI --> E2E

