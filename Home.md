# 1. Compactica Challenge MVP

This project started as a challenge:  
👉 given **three incomplete SQLite databases**, build something meaningful **using our stack (.NET + SQL + Angular)**.  

Instead of a minimal prototype, I decided to implement a **full-stack MVP** demonstrating:
- **.NET Backend API**
- **Angular Client**
- **SQLite datasets (offline)**
- **Multitenancy & role-based access**
- **Unit tests + E2E tests**
- **CI/CD foundations (GitHub Actions)**

---

## 2. Why this approach?
Because the task was open-ended, I decided to **mirror your production stack** and show that I can:
- Design and structure APIs
- Work with databases (SQL, Dapper, EF-style queries)
- Deliver UI/UX using Angular + Leaflet
- Apply clean architecture principles
- Ensure testability and CI/CD readiness

---

## 3. Demo Overview
- ✅ Select tenant → load dataset
- ✅ Heatmap rendering (compaction intensity)
- ✅ Color legend (Good / Warning / Issue)
- ✅ Parcel table with counters, filters, sorting
- ✅ PDF export with engineering details
- ✅ Role badge and versioning (v1, easily extendable)

📸 
![CleanShot 2025-08-29 at 12 38 17@2x](https://github.com/user-attachments/assets/e02fc9c1-2131-4000-8da1-f22f5f883aaf)

![CleanShot 2025-08-29 at 12 38 44@2x](https://github.com/user-attachments/assets/9e5c775a-267f-40d6-b52a-88f05d2174d6)

![CleanShot 2025-08-29 at 12 39 21@2x](https://github.com/user-attachments/assets/1e808f08-55b6-4f48-8540-d2f43678296f)

![CleanShot 2025-08-29 at 12 40 10@2x](https://github.com/user-attachments/assets/dc894da3-1ac1-449e-aa9c-d08e811654c9)

![CleanShot 2025-08-29 at 12 40 34@2x](https://github.com/user-attachments/assets/6c030658-1af3-4a7b-b627-6bcc2798f651)

**High-Level Overview**

<img width="500" height="800" alt="Untitled diagram _ Mermaid Chart-2025-08-29-153901" src="https://github.com/user-attachments/assets/a9eeb3f0-1738-43fa-98c8-c7c61be80126" />

**Key Principles**
* Multi-tenancy: tenants mapped to separate SQLite DB files; architecture allows migration to multi-tenant cloud DBs with minimal refactoring.
* Versioning: implemented `v1` API pattern – ready for future versions, ensures backward compatibility.
* Role-based access: prototype support for user roles.

**Cloud Extension**

* To migrate from SQLite → Cloud:
* Replace SqliteConnection with DbContext (EF Core).
* Configure DB-per-tenant via connection strings in KeyVault.
* Add caching (Redis) to reduce DB load.
* Use containerized deployments (Docker + Kubernetes).

--

--

## 4. Testing

**Unit Tests (xUnit)**  
* Validate API endpoints & services  
* Example: API normalizes compaction data correctly  

**End-to-End Tests (Playwright)**  
* Simulate real user flow:  
  - Select tenant  
  - View heatmap  
  - Filter parcels  
* Ensure UI + API + DB work together  

**Code Coverage**  
```
dotnet test /collect:"XPlat Code Coverage"
```

* Generates detailed coverage reports  
* Ready to publish via CI as artifacts  

---

## 5. CI/CD

**GitHub Actions Workflow** (`.github/workflows/ci.yml`)  

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 7.0.x
          cache: true

      - name: Restore
        run: dotnet restore

      - name: Build (Release)
        run: dotnet build --configuration Release --no-restore

      - name: Test + Coverage
        run: dotnet test --configuration Release --no-build --collect:"XPlat Code Coverage"
```

---

## 6. Getting Started

**Clone the repository:**
```
git clone https://github.com/bsobko-compatica/CompacticaChallange.git
cd CompacticaChallenge
```

**Backend (ASP.NET Core 7)**
```
cd CompacticaChallenge
dotnet run
```

API starts:  
`http://localhost:5180/`  
`https://localhost:7110/`  

**Frontend (Angular)**
```
cd ClientApp
npm install
npm start
```

UI starts on:  
`http://localhost:4200/`

---

## 7. First Run

* Select role (Viewer / Admin)  
* Select tenant (`borden`, `macdougall`, `scottsview`)  
* View compaction heatmap  
* Explore parcels table with status filters  
* Export detailed PDF report  

---

## 8. Next Steps

* Add proper identity & authentication  
* Extend datasets from SQLite → Cloud DB (Azure SQL, Cosmos)  
* Containerize with Docker + Kubernetes  
* Expand test coverage (integration + load testing)  
* Implement automated deployments (GitHub Actions → Azure)  