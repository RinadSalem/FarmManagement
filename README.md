# 🌾 Farm Management System (ASP.NET Core MVC)

![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-blue?logo=dotnet)
![Entity Framework Core](https://img.shields.io/badge/EF%20Core-ORM-6f42c1)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success)

A full-stack **ASP.NET Core MVC** web application that digitizes farm-tourism operations: a public-facing site where visitors can browse farm cabins and organic products, and a secure **admin dashboard** where staff manage cabins, products, and guest bookings end-to-end.

---



## 📌 Overview

Farm Management System is built around a classic three-layer MVC architecture (**Models – Views – Controllers**) backed by **Entity Framework Core** and **SQL Server**. It serves two distinct audiences from a single codebase:

- **Visitors** get a friendly, responsive site to explore what the farm offers — cabins to book, organic products for sale, farm activities, and contact information.
- **Administrators** get a back-office dashboard to keep that public content accurate and to manage the full booking lifecycle, from a new reservation to a confirmed or cancelled stay.

The project is a solid reference implementation of CRUD operations, relational data modeling, and file-upload handling in ASP.NET Core MVC.

---

## ✨ Features

### 🌍 Public Website
- **Home** (`MainController.Index`) — farm homepage with an image carousel (Swiper.js) and highlights
- **Cabins** (`MainController.Cabins`) — browse all cabins pulled live from the database (name, image, price/night, capacity)
- **Products** (`ProductsController.Index`) — organic products catalog (name, description, price, image)
- **Activities** (`ActivitiesController.Index`) — farm activities / experiences page
- **Contact** (`ContactController.Index`) — farm contact and location information
- Fully responsive UI built with Bootstrap

### 🔐 Admin Dashboard (`AdminController`)
- Login form that checks a username/password pair against the `Users` table
- **Dashboard** (`Index`) — combined overview of all products, cabins, and bookings via `AdminViewModel`
- **Products** — `CreateProduct`, `EditProduct`, `DetailsProduct`, `DeleteProduct`, with image upload
- **Cabins** — `CreateCabin`, `EditCabin`, `DetailsCabin`, `DeleteCabin`, with image upload, price/night and capacity fields
- **Bookings** — `CreateBooking`, `EditBooking`, `DetailsBooking`, `DeleteBooking`, with the related cabin loaded via `Include(b => b.Cabin)`
- Uploaded images are saved to `wwwroot/images` with a generated GUID filename and referenced by relative path

### 🛡️ Data Integrity & Business Rules
Enforced at the database level via `script.sql` and mirrored in the EF Core model configuration:
- Booking `Status` defaults to **Pending** and is restricted to **Pending / Confirmed / Cancelled**
- `CheckOutDate` must always be later than `CheckInDate`
- Cabin `PricePerNight` and Product `Price` cannot be negative
- Cabin `Capacity` must be greater than zero
- `Username` values in the `Users` table are unique
- Bookings are linked to Cabins via a foreign key (`CabinId → Cabins.Id`, `FK_Bookings_Cabins`)

---

## 🖼 Screenshots

| Page | Preview |
|---|---|
| **Homepage** | ![Homepage](FarmManagement/screenshots/home.png) |
| **Cabins Page** | ![Cabins](FarmManagement/screenshots/cabins.png) |
| **Products Page** | ![Products](FarmManagement/screenshots/products.png) |
| **Admin Dashboard** | ![Admin Dashboard](FarmManagement/screenshots/admin-dashboard.png) |

---

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | ASP.NET Core MVC (.NET 6), C#, Entity Framework Core (Database-First) |
| **Database** | Microsoft SQL Server |
| **Frontend** | Razor Views, HTML5, CSS3, Bootstrap, JavaScript, Swiper.js |
| **Tooling** | Visual Studio 2022, SQL Server Management Studio (SSMS) |

---

## 🗄 Database Schema

The database (`FarmBookingDB`) is fully defined and seeded by `script.sql`, and consists of four tables:

**Cabins**
| Column | Type | Notes |
|---|---|---|
| Id | int (PK) | Identity |
| Name | nvarchar(100) | |
| Description | nvarchar(max) | |
| ImageUrl | nvarchar(255) | |
| PricePerNight | decimal(10,2) | Must be ≥ 0 |
| Capacity | int | Must be > 0 |
| IsAvailable | bit | Default: 1 |

**Products**
| Column | Type | Notes |
|---|---|---|
| Id | int (PK) | Identity |
| Name | nvarchar(100) | |
| Description | nvarchar(max) | |
| ImageUrl | nvarchar(255) | |
| Price | decimal(10,2) | Must be ≥ 0 |

**Bookings**
| Column | Type | Notes |
|---|---|---|
| Id | int (PK) | Identity |
| CabinId | int (FK → Cabins.Id) | `FK_Bookings_Cabins` |
| CustomerName | nvarchar(100) | |
| PhoneNumber | nvarchar(20) | |
| CheckInDate | datetime | |
| CheckOutDate | datetime | Must be after CheckInDate |
| Status | nvarchar(50) | Default: `Pending`; one of `Pending`, `Confirmed`, `Cancelled` |

**Users**
| Column | Type | Notes |
|---|---|---|
| Id | int | Value-generated on add (no primary key defined) |
| Username | nvarchar(100) | Unique (`IX_Users`) |
| PasswordHash | nvarchar(255) | |
| Role | nvarchar(50) | Default: `Admin` |

---



## ⚙️ Getting Started

### Prerequisites
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or later, with the **ASP.NET and web development** workload
- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- Microsoft SQL Server (Express, Developer, or LocalDB)
- SQL Server Management Studio (optional, for running the SQL script visually)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/RinadSalem/Farm-Management-System-ASP.NET-Core-MVC-.git
   ```

2. **Open the solution**
   Open `FarmManagement.sln` in Visual Studio 2022.

3. **Restore dependencies**
   Visual Studio restores NuGet packages automatically on build, or run:
   ```bash
   dotnet restore
   ```

4. **Create the database**
   Run `script.sql` against your SQL Server instance (via SSMS or Visual Studio's SQL Server Object Explorer). This creates the `FarmBookingDB` database along with its tables, constraints, and seed data.

5. **Set your connection string**
   The connection string is currently hardcoded inside `OnConfiguring()` in `FarmManagement/Models/FarmBookingDBContext.cs` (and duplicated in `FarmManagement/Data/FarmBookingDBContext.cs`):
   ```csharp
   optionsBuilder.UseSqlServer("Server=.;Database=FarmBookingDB;Trusted_Connection=True;TrustServerCertificate=True;");
   ```
   Update the `Server=` value in **both files** (or remove one — see [Known Limitations](#-known-limitations--notes)) to match your local SQL Server instance name.

6. **Run the project**
   Press `Ctrl + F5` in Visual Studio. The public site loads by default; the admin login is available at the `Admin/Login` route.

---

## 🔐 Default Admin Access

`script.sql` seeds one administrator account so you can log in and explore the dashboard immediately after setup. Open `script.sql` to view the seeded credentials, and **change them right after your first login** — passwords are currently compared as plain text (see [Known Limitations](#-known-limitations--notes)).

---

## ⚠️ Known Limitations & Notes

A transparent look at the current implementation, useful for anyone extending the project:

- **Admin routes aren't gated by `[Authorize]`.** `AdminController.Login` checks the submitted credentials, but nothing currently stops a visitor from navigating straight to an admin URL (e.g. `/Admin/Index`) without logging in first. Adding cookie-based authentication with `[Authorize]` attributes is the top priority for hardening this project.
- **Passwords aren't hashed.** Despite the `PasswordHash` column name, login compares the submitted password to the stored value as plain text. Real hashing (e.g. via ASP.NET Core Identity or `BCrypt`) should replace this before any real deployment.
- **The connection string is hardcoded** in `FarmBookingDBContext.cs` rather than read from `appsettings.json`, which makes it easy to accidentally commit real credentials.
- **Two identical `FarmBookingDBContext` classes exist** — one under `Models/` (namespace `FarmManagement.Models`) and one under `Data/` (namespace `FarmManagement.Data`) — likely left over from re-scaffolding. Only one should be kept to avoid ambiguity about which context controllers are actually using.

---

## 🚧 Roadmap / Future Improvements

- [ ] Enforce `[Authorize]` on all `AdminController` actions + cookie authentication
- [ ] Hash passwords properly (ASP.NET Core Identity or BCrypt)
- [ ] Customer registration & self-service login/booking
- [ ] Online booking with payment integration
- [ ] Email/SMS notifications for booking status changes
- [ ] Search, filtering, and pagination for cabins and products
- [ ] Role-based access for multiple admins/staff members




---
## 👩‍💻 My Role & Contributions

While this project was a collaborative team effort, my primary responsibility was building the entire **Admin Dashboard (Backend & Frontend)** from scratch. My key contributions include:

* **Full CRUD Lifecycle:** Developed end-to-end management for Cabins, Products, and Bookings using ASP.NET Core MVC and Razor Views.
* **Relational Data & Eager Loading:** Leveraged EF Core (`.Include`) to fetch linked data efficiently across tables.
* **Unified Dashboard Architecture:** Designed the `AdminViewModel` to aggregate multi-table statistics into a single comprehensive view.
* **File Upload Handling:** Implemented the secure image upload pipeline using unique GUIDs for assets tracking.
  
