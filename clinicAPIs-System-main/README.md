<div align="center">

# 🏥 Clinic APIs System

**A layered ASP.NET Core backend for managing a clinic's patients, staff, appointments, records & finances.**

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)](#)
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](#)
[![EF Core](https://img.shields.io/badge/EF_Core-9.0-512BD4?style=for-the-badge&logo=nuget&logoColor=white)](#)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](#)
[![Swagger](https://img.shields.io/badge/Docs-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](#)
[![xUnit](https://img.shields.io/badge/Tests-xUnit%20%2B%20Moq-6c3fd1?style=for-the-badge)](#)

![Status](https://img.shields.io/badge/status-in%20development-yellow?style=flat-square)
![License](https://img.shields.io/badge/license-unlicensed-lightgrey?style=flat-square)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Roles & Capabilities](#-roles--capabilities)
- [Getting Started](#-getting-started)
- [Authentication](#-authentication)
- [Main API Modules](#-main-api-modules)
- [Designs & Diagrams](#-designs--diagrams)
- [Project Structure](#-project-structure)
- [Known Limitations](#-known-limitations)

---

## 📋 Overview

This system manages the day-to-day workflow of a clinic across multiple roles: **patients** book and track their own appointments and medical history, **doctors** and **nurses** manage clinical data, **receptionists** handle registration and scheduling, **accountants** manage payments, and **managers/admins** control users and access. Each role sees only the data and actions relevant to it, enforced through JWT-based authentication and role-based authorization.

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| 🚀 Framework | ASP.NET Core 9 (Web API) |
| 🗄️ Database | SQL Server + Entity Framework Core 9 |
| 🔐 Auth | ASP.NET Core Identity + JWT Bearer tokens |
| 🔁 Mapping | AutoMapper |
| 📘 API Docs | Swagger / OpenAPI |
| ✅ Testing | xUnit + Moq |

## 🏗️ Architecture

The project follows a layered architecture with a clear separation of concerns:

```
Controllers  →  Services (business logic)  →  Repositories (data access)  →  EF Core / SQL Server
```

- **Controllers** — thin, handle HTTP concerns and authorization only.
- **Services** — contain business rules (e.g. appointment conflict checks, validation, logging).
- **Repositories** — encapsulate all EF Core / database access behind interfaces.
- **DTOs** — every endpoint sends/receives DTOs, never EF entities directly.
- **AutoMapper** — maps between entities and DTOs.

User roles follow an inheritance hierarchy: `ApplicationUser` → `Employee` → `Graduated` → `MedicalStaff` (Doctor, Nurse) / `NonMedicalStaff` (Accountant, Manager, Receptionist), plus `Patient` and `Cleaner` as direct users.

## 👥 Roles & Capabilities

| Role | Can do |
|---|---|
| 🧑‍🦱 **Patient** | Sign up/log in, view available doctors, book/reschedule/cancel appointments, view own medical records & prescriptions |
| 👨‍⚕️ **Doctor** | View daily appointments, view patients' medical records & exam results, record diagnoses, create prescriptions |
| 👩‍⚕️ **Nurse** | View assigned appointments, record vital signs & examination results, update medical records |
| 💁 **Receptionist** | Register patients, book/reschedule/cancel appointments, check patient arrival |
| 💰 **Accountant** | Create/view financial operations, calculate monthly income, manage salaries |
| 🧑‍💼 **Manager** | Manage users (create/delete doctors, accountants, employees), access most system data |
| 🛡️ **Admin** | Full system access, including user and role management |
| 🧹 **Cleaner** | View/manage cleaning schedules |

## 🚀 Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB is fine for local development)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd clinicAPIs-System
   ```

2. **Configure your settings**

   Edit `appsettings.Development.json` and set your own values:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=ClinicDB;Integrated Security=True;TrustServerCertificate=True;"
     },
     "JWT": {
       "Key": "REPLACE_WITH_YOUR_OWN_SECRET_KEY",
       "Issuer": "ClinicAPI",
       "Audience": "ClinicAPIUsers",
       "ExpireMinutes": 60
     }
   }
   ```
   > ⚠️ Never commit a real `JWT:Key` or production connection string — use `dotnet user-secrets` or environment variables instead.

3. **Apply database migrations**
   ```bash
   cd ClinicAPIs_NewVersion
   dotnet ef database update
   ```

4. **Run the API**
   ```bash
   dotnet run
   ```
   On first run, the app seeds default roles and an initial admin account (see `Data/Seeder`).

5. **Explore the API**

   With the app running in Development, open Swagger UI at:
   ```
   https://localhost:<port>/swagger
   ```

### Running Tests

```bash
cd Testing
dotnet test
```

## 🔐 Authentication

All endpoints except `POST /api/Login` require a JWT bearer token:

```
Authorization: Bearer <token>
```

Obtain a token by logging in:

```http
POST /api/Login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

The token encodes the user's ID and role(s), which are then checked by `[Authorize(Roles = "...")]` on each protected endpoint.

## 📡 Main API Modules

| Controller | Responsibility |
|---|---|
| `AuthController` | Login / token issuance |
| `UserController` | Shared user operations |
| `PatientController` | Patient profile management |
| `AdminController` / `ManagerController` | User & staff administration |
| `DoctorController` / `NurseController` | Medical staff profiles |
| `AccountantController` / `ReceptionistController` / `CleanerController` | Non-medical staff profiles |
| `AppointmentController` | Booking, updating, cancelling appointments |
| `MedicalRecordController` | Patient medical history |
| `ExaminationResultController` | Recording exam results |
| `VitalSignsController` | Recording vital signs |
| `PrescriptionController` | Doctor prescriptions |
| `PaymentOperationController` / `FinancialReportController` | Billing and financial reporting |

Full request/response schemas are available via Swagger once the app is running.

## 🎨 Designs & Diagrams

All design work (UML class diagrams, sequence diagrams, use case & CRC cards) lives under `ClinicAPIs_NewVersion/Docs/Diagram/`. Expand each section below to preview.

<details>
<summary><strong>🧩 High-Level Design — Use Case, CRC Cards & Class Diagrams</strong></summary>
<br>

**Use Case Diagram**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/use_case_diagram.svg" alt="Use Case Diagram" width="700">

**CRC Cards**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/crc_cards_system%20(2).svg" alt="CRC Cards" width="700">

**Models — Class Diagram**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/Models%20UML%20class%20diagram.svg" alt="Models UML Class Diagram" width="700">

**DTOs — Class Diagram**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/DTO%20UML%20Class%20diagramsvg.svg" alt="DTO UML Class Diagram" width="700">

**IRepository — Class Diagram**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/IRepository_UML_Class_diagram_updated.svg" alt="IRepository UML Class Diagram" width="700">

**IService — Class Diagram**
<img src="ClinicAPIs_NewVersion/Docs/Diagram/IService%20UML%20class%20diagram.jpeg" alt="IService UML Class Diagram" width="700">

</details>

<details>
<summary><strong>🔄 Feature Sequence Diagrams</strong></summary>
<br>

| Feature | Diagram |
|---|---|
| Appointment | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/Appointment%20UML%20subsequence.jpeg" width="380"> |
| Medical Record | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/MedicalRecord%20UML%20subsequence.jpeg" width="380"> |
| Prescription | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/Presription%20UML%20subsequence.jpeg" width="380"> |
| Examination Result | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/Examination%20result%20UML%20subsequence.jpeg" width="380"> |
| Vital Signs | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/Vital%20signs%20UML%20subsequence.jpeg" width="380"> |
| Payment Operation | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/PaymentOperation%20.jpeg" width="380"> |
| Financial Report | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/Financial%20Report.jpeg" width="380"> |

</details>

<details>
<summary><strong>🧑‍🤝‍🧑 Per-Role Service Sequence Diagrams</strong></summary>
<br>

| Role | Diagram |
|---|---|
| Patient | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Patient%20service%20lifeline%20UML%20subsequence%20diagram%20.svg" width="380"> |
| Doctor | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Doctor_service_sequence_diagram.svg" width="380"> |
| Nurse | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Nurse_service_sequence_diagram.svg" width="380"> |
| Receptionist | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Receptionist_service_sequence_diagram.svg" width="380"> |
| Accountant | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Accountant_service_sequence_diagram.svg" width="380"> |
| Manager | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Manager_service_sequence_diagram.svg" width="380"> |
| Admin | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Admin_service_sequence_diagram.svg" width="380"> |
| Cleaner | <img src="ClinicAPIs_NewVersion/Docs/Diagram/Subsequence%20UML%20Diagram/User/Cleaner_service_sequence_diagram.svg" width="380"> |

</details>

> 💡 These render automatically on GitHub since the images already live in the repo under `Docs/Diagram/`. No extra setup needed — just push and they'll show up.

## 📂 Project Structure

```
ClinicAPIs_NewVersion/
├── Controllers/        # API endpoints, grouped by role/module
├── Services/            # Business logic
├── Repositories/        # EF Core data access
├── IServices/ IRepositories/   # Interfaces for the above
├── Models/               # EF Core entities
├── DTOs/                  # Request/response contracts
├── Mapping/               # AutoMapper profiles
├── Data/                   # DbContext, EF configurations, seeders
├── Exceptions/             # Global exception handling
├── Migrations/             # EF Core migrations
└── Docs/                    # Requirements, UML & sequence diagrams
Testing/
└── ServiceTesting/         # xUnit + Moq unit tests for the service layer
```

## ⚠️ Known Limitations

- Error responses currently return the raw exception message to the client in all environments; this should be restricted to Development only before any production use.
- Some endpoints (e.g. viewing a user's own appointments) decode the JWT manually in the service layer rather than reading claims already validated by the `[Authorize]` middleware.
- No pagination yet on list endpoints (e.g. `GET /api/Appointment`), which will matter as data grows.

---

<div align="center">

Made with 🩺 by a CS student building their first real backend project.

</div>
