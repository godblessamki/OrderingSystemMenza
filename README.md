<div align="center">

# 🍽️ UTB.Minute

**A Modern, Real-Time Cloud-Native University Canteen Ordering & Kitchen Management Platform**

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![.NET Aspire](https://img.shields.io/badge/.NET_Aspire-Orchestrated-blueviolet?logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/aspire/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![EF Core 10](https://img.shields.io/badge/Entity_Framework_Core-10.0-512BD4)](https://learn.microsoft.com/en-us/ef/core/)
[![Keycloak](https://img.shields.io/badge/Keycloak-OIDC_%26_RBAC-e05d44?logo=keycloak&logoColor=white)](https://www.keycloak.org/)
[![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![Tests](https://img.shields.io/badge/xUnit-15%20Passed-brightgreen?logo=xunit)](UTB.Minute.WebApi.Tests)

<p align="center">
  <img src="docs/images/aspire-dashboard.png" alt=".NET Aspire Orchestration Dashboard" width="100%" />
</p>

</div>

---

## 📖 Overview

**UTB.Minute** is an end-to-end, high-performance web platform designed to streamline meal pre-ordering, kitchen preparation, and menu administration for campus dining facilities (Menza). Built on the **.NET 10** ecosystem with **.NET Aspire**, the solution combines high concurrency guarantees, real-time push synchronization via **Server-Sent Events (SSE)**, identity management via **Keycloak (OIDC)**, and a dual-client **Blazor WebAssembly** frontend architecture.

---

## ✨ Key Features

- **⚡ Real-Time Push Notifications (SSE):** Kitchen staff and students receive immediate, live updates when orders are placed, status updates occur, or meal portions change — powered by ASP.NET Core `System.Threading.Channels` and Server-Sent Events with zero polling overhead.
- **🛡️ Optimistic Concurrency Control:** Prevents race conditions during peak rush hours (e.g., hundreds of students ordering the final remaining meal portion simultaneously) using Entity Framework Core `[ConcurrencyCheck]`. Race conflicts yield an HTTP `409 Conflict` gracefully handled in the UI.
- **🏛️ Strict Clean Architecture & Contract Isolation:** Zero EF Core entities leak beyond the database boundary. All controllers, Minimal APIs, and clients communicate exclusively through shared, strongly-typed Data Transfer Objects (`UTB.Minute.Contracts`).
- **🔐 Enterprise Identity & Access Management (Keycloak):** Integrated OpenID Connect (OIDC) identity provider with pre-configured realm settings and Role-Based Access Control (RBAC) supporting **Admin**, **Cook**, and anonymous **Student** roles.
- **📱 Frictionless Student Experience:** Students browse daily menus and place orders as guests without cumbersome account registration. Active order tokens are preserved in browser `LocalStorage` and dynamically synced with real-time status notifications.
- **🍳 Kitchen Display System (KDS):** Live order ticket dashboard for canteen cooks with one-click transitions and strict backend state-machine validation (`Preparing` ➔ `Ready` ➔ `Completed` / `Cancelled`).
- **📊 Comprehensive Management Portal:** Full administrative lifecycle control for meal catalogs, dynamic pricing, dietary descriptions, soft-deletions, and multi-day meal scheduling.
- **🚀 .NET Aspire Local Cloud Orchestration:** Instant single-command provisioning of PostgreSQL containers, Keycloak, database seeding utilities, backend APIs, and frontend clients with built-in OpenTelemetry tracing and metrics.

---

## 📸 Application Showcase

### 1. Student Portal — Daily Menu & Live Portions
> Students can select any weekday, view remaining portion counters in real time, place instant orders, and see visual sold-out states when items run out.

<p align="center">
  <img src="docs/images/canteen-menu.png" alt="Student Daily Menu View" width="100%" />
</p>

---

### 2. Student Portal — My Orders & Real-Time Tracking
> Orders placed by guest students are stored locally and tracked live with color-coded status badges as kitchen staff update progress.

<p align="center">
  <img src="docs/images/canteen-my-orders.png" alt="Student Order Tracking" width="100%" />
</p>

---

### 3. Kitchen Display System (Cook View)
> Real-time ticket management for kitchen staff. Cooks receive instant notifications of new incoming orders and advance their status from `Preparing` to `Ready` and `Delivered`.

<p align="center">
  <img src="docs/images/canteen-cook-orders.png" alt="Kitchen Display System" width="100%" />
</p>

---

### 4. Admin Portal — Meal Catalog Management
> Canteen managers can create new dishes, manage ingredient descriptions, set pricing, and toggle active availability (soft delete).

<p align="center">
  <img src="docs/images/admin-meals.png" alt="Admin Meals Management" width="100%" />
</p>

---

### 5. Admin Portal — Weekly Menu Scheduling
> Flexible scheduling interface allowing administrators to assign dishes to specific dates and allocate daily portion capacities.

<p align="center">
  <img src="docs/images/admin-menu-planning.png" alt="Admin Menu Planning" width="100%" />
</p>

---

## 🏗️ Architecture & Project Structure

The solution follows a modular, microservice-ready structure orchestrated by .NET Aspire:

```text
UTB.Minute (Solution)
│
├── 🚀 Orchestration & Infrastructure
│   ├── UTB.Minute.AppHost             # Aspire Host: boots PostgreSQL, Keycloak, WebApi, & Web Clients
│   ├── UTB.Minute.AppHost.ServiceDefaults # Common telemetry, health checks, & resilience policies
│   └── UTB.Minute.DbManager           # Auxiliary service for automated schema creation & sample seeding
│
├── ⚙️ Backend Services
│   ├── UTB.Minute.WebApi              # Minimal APIs, JWT auth, SSE notifications, State Machine
│   ├── UTB.Minute.Db                  # EF Core 10 DbContext, PostgreSQL mappings, Concurrency annotations
│   └── UTB.Minute.Contracts           # Public DTOs, Enums, & contracts (strictly isolated from EF)
│
├── 💻 Frontend Clients (Blazor WebAssembly)
│   ├── UTB.Minute.CanteenClient       # Public student ordering + authenticated Cook ticket terminal
│   └── UTB.Minute.AdminClient         # Authenticated administrative portal for menu and meal management
│
└── 🧪 Quality Assurance
    └── UTB.Minute.WebApi.Tests        # Integration test harness using Aspire.Hosting.Testing & ephemeral DB
```

---

## 🧰 Tech Stack

| Domain | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | .NET 10 (C# 13) | Core runtime across backend and clients |
| **Orchestration** | .NET Aspire | Local environment orchestration, service discovery, OpenTelemetry |
| **Database** | PostgreSQL 17 | Relational persistence with JSONB and concurrency support |
| **ORM** | Entity Framework Core 10 | Code-first data modeling with `[ConcurrencyCheck]` |
| **API** | ASP.NET Core Minimal APIs | Lightweight, high-throughput RESTful endpoints & OpenAPI |
| **Real-Time** | Server-Sent Events (SSE) | Unidirectional server-to-client push via `System.Threading.Channels` |
| **Auth / IAM** | Keycloak 26.5 | OIDC identity provider, JWT token generation, role mapping |
| **Frontends** | Blazor WebAssembly | Single Page Applications running client-side in WebAssembly |
| **UI Framework** | Bootstrap 5 + Bootstrap Icons | Responsive, accessible modern user interface |
| **Client Storage** | Blazored.LocalStorage | Client-side session and order tracking for guest students |
| **Testing** | xUnit + `Aspire.Hosting.Testing` | Real PostgreSQL container integration tests |

---

## 🚀 Getting Started

### Prerequisites

1. **[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)** (v10.0.200 or newer)
2. **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (must be running for container orchestration)

### 1. Clone & Run the Application

Thanks to .NET Aspire, the entire ecosystem (database, auth provider, APIs, and clients) launches with a single command:

```bash
git clone https://github.com/Mofrus/OrderingSystemMenza.git
cd OrderingSystemMenza/UTB.Minute.AppHost/UTB.Minute.AppHost.AppHost
dotnet run
```

### 2. Access the Aspire Dashboard

When launched, your browser will open the **.NET Aspire Dashboard** (`https://localhost:17049`), providing live health metrics, endpoints, container logs, and distributed traces.

| Application / Service | Default Port | Description |
| :--- | :--- | :--- |
| **Aspire Dashboard** | `https://localhost:17049` | Orchestration control panel & observability |
| **Canteen Client** | `http://localhost:5246` | Student menu & Cook kitchen queue |
| **Admin Client** | `http://localhost:5219` | Canteen management & scheduling |
| **Backend Web API** | `http://localhost:5555` | Core REST API & SSE notification stream |
| **Keycloak IAM** | `http://localhost:8080` | Identity and access management |
| **DbManager** | `http://localhost:5270` | Database schema initialization & seeding |

---

### 3. Database Seeding

The application automatically checks and seeds initial meals and weekly schedules on first startup. You can also re-seed or reset sample data at any time:

- **Via Aspire Dashboard:** Click the **Reset & Seed DB** action button next to `utb-minute-dbmanager`.
- **Via CLI:**
  ```bash
  curl -X POST http://localhost:5270/db/reset-seed
  ```

---

### 4. Demo Credentials

Keycloak comes pre-configured with the following test credentials:

| Role | Username | Password | Access / Portal |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | `admin` | Full access to Admin Client (`http://localhost:5219`) |
| **Cook** | `cook` | `cook` | Kitchen Display System in Canteen Client (`http://localhost:5246/active-orders`) |
| **Student** | `student` | `student` | Student portal (or browse anonymously as Guest) |

---

## 🔌 API Endpoints Summary

### Meals (`/meals`)
- `GET /meals` — Retrieve all active dishes *(Public/Auth)*
- `GET /meals/all` — Retrieve all dishes including deactivated *(Admin)*
- `POST /meals` — Create a new dish *(Admin)*
- `PUT /meals/{id}` — Update meal details *(Admin)*
- `DELETE /meals/{id}` — Soft delete / deactivate meal *(Admin)*

### Menu Scheduling (`/menu-items`)
- `GET /menu-items` — Retrieve scheduled menu items *(Anonymous)*
- `POST /menu-items` — Schedule a meal for a date with initial portions *(Admin)*
- `PUT /menu-items/{id}` — Update schedule or portion capacity *(Admin)*
- `DELETE /menu-items/{id}` — Remove a scheduled menu item *(Admin)*

### Orders (`/orders`)
- `GET /orders` — Fetch active kitchen orders *(Cook/Admin)* or specific orders by ID query *(Guest/Student)*
- `POST /orders` — Place a new meal order *(Decrements portions with concurrency check)*
- `PATCH /orders/{id}/status` — Advance order status *(Cook: Preparing ➔ Ready ➔ Completed / Cancelled)*

### Notifications (`/notifications`)
- `GET /notifications/stream` — Real-time Server-Sent Events (SSE) feed for instant UI sync

---

## 🧪 Running Integration Tests

The test suite validates EF Core concurrency handling, state machine rules, and API endpoints against a real ephemeral PostgreSQL instance managed by Aspire:

```bash
dotnet test UTB.Minute.WebApi.Tests
```

All 15 integration tests run automatically in isolated test environments.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
