# Getting Started

Clone the repository:

```bash
git clone https://github.com/bsobko-compatica/CompacticaChallange.git
cd CompacticaChallenge

### Backend (ASP.NET Core 7)
cd CompacticaChallenge
dotnet run

API starts:
http://localhost:5180/
https://localhost:7110/

### Frontend (Angular)
cd ClientApp
npm install
npm start

UI starts on: http://localhost:4200/

### First run

Select role (e.g., Viewer / Admin).
Select Tenant (e.g., borden, macdougall, scottsview).
View compaction heatmap.
Explore the parcels table with status filters.


---
```markdown
# Architecture

## High-Level Overview

flowchart TD
  %% --- Client ---
  subgraph Client
    UI[Angular UI — Leaflet Heatmap + Table]
  end

  %% --- Backend ---
  subgraph Backend
    API[ASP.NET Core API]
    DB[(SQLite Datasets per Tenant)]
  end

  %% --- Testing ---
  subgraph Testing
    CI[GitHub Actions CI/CD]
    UT[xUnit Unit Tests]
    E2E[Playwright E2E Tests]
  end

  %% --- Flows ---
  UI --> API
  API --> DB
  UT --> API
  E2E --> UI
  CI --> UT
  CI --> E2E

### Key Principles
* Multi-tenancy: tenants mapped to separate SQLite DB files; architecture allows migration to multi-tenant cloud DBs with minimal refactoring.
* Versioning: implemented `v1` API pattern – ready for future versions, ensures backward compatibility.
* Role-based access: prototype support for user roles.

### Cloud Extension

* To migrate from SQLite → Cloud:
* Replace SqliteConnection with DbContext (EF Core).
* Configure DB-per-tenant via connection strings in KeyVault.
* Add caching (Redis) to reduce DB load.
* Use containerized deployments (Docker + Kubernetes).


---

