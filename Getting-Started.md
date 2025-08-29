# Getting Started

Clone the repository:

```bash
git clone https://github.com/<org>/<repo>.git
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

## `Architecture.md`
## Architecture High-Level Overview
<img width="2523" height="3840" alt="Untitled diagram _ Mermaid Chart-2025-08-29-153901" src="https://github.com/user-attachments/assets/141c6c0b-f604-4b13-b98f-a3a12452f2c9" />


### Key Principles
* Multi-tenancy: tenants mapped to separate SQLite DB files; architecture allows migration to multi-tenant cloud DBs with minimal refactoring.
* Versioning: implemented v1 API pattern – ready for future versions, ensures backward compatibility.
* Role-based access: prototype support for user roles.

### Cloud Extension

* To migrate from SQLite → Cloud:
* Replace SqliteConnection with DbContext (EF Core).
* Configure DB-per-tenant via connection strings in KeyVault.
* Add caching (Redis) to reduce DB load.
* Use containerized deployments (Docker + Kubernetes).