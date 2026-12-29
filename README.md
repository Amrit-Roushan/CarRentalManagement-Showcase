# 🚗 Car Rental Management System (CRMS)

<div align="center">

**A full-stack vehicle rental platform for customers and rental business operations.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Application-16a34a?style=for-the-badge&logo=render&logoColor=white)](https://carrentalmanagementwebpage.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Database](https://img.shields.io/badge/Production%20Database-Supabase%20PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Hosting](https://img.shields.io/badge/Hosting-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com/)

</div>

---

## Overview

The **Car Rental Management System (CRMS)** brings customer-facing rental services and day-to-day business operations into one web platform.

Customers can browse vehicles, register, book rentals, view their rental information and invoices, and submit return requests. Administrators can manage the fleet, customers, rentals, billing, employees, attendance, inquiries, and reports.

This repository is the **public project showcase**. The complete application implementation is maintained separately in a private source repository.

## Live application

**[Open the Car Rental Management System](https://carrentalmanagementwebpage.onrender.com/)**

The web application is deployed on Render. Availability may depend on the hosting service.

---

## Features

### Customer experience

- Browse available vehicles and view individual car details.
- Register, sign in, and manage an account.
- Book a vehicle and view booking confirmation.
- Review bookings, rentals, and invoices.
- Submit vehicle return requests.

### Administration

- Dashboard with fleet and rental overview.
- Add, edit, and manage vehicles and availability.
- Manage customer records and rental history.
- Create and manage rentals and vehicle returns.
- Review billing, outstanding dues, and invoices.
- Manage employees, assignments, attendance, and payroll.
- Review customer inquiries and return requests.
- Generate operational reports and export PDF/Excel files.

---

## Screenshots

A look at the customer-facing pages and administration interface.

<table>
  <tr>
    <td width="50%"><strong>Home page</strong><br/><img src="Screenshots/Home%20Page.png" alt="CRMS home page" width="100%"/></td>
    <td width="50%"><strong>Vehicle listing</strong><br/><img src="Screenshots/Car%20Listing.png" alt="Vehicle listing" width="100%"/></td>
  </tr>
  <tr>
    <td><strong>Vehicle details</strong><br/><img src="Screenshots/Car%20Details.png" alt="Vehicle details" width="100%"/></td>
    <td><strong>Booking</strong><br/><img src="Screenshots/Booking.png" alt="Booking page" width="100%"/></td>
  </tr>
  <tr>
    <td><strong>Booking summary</strong><br/><img src="Screenshots/Booking%20Summary.png" alt="Booking summary" width="100%"/></td>
    <td><strong>Customer dashboard</strong><br/><img src="Screenshots/Customer%20Dashboard.png" alt="Customer dashboard" width="100%"/></td>
  </tr>
  <tr>
    <td><strong>Driver details</strong><br/><img src="Screenshots/Driver%20Details.png" alt="Driver details" width="100%"/></td>
    <td><strong>Login page</strong><br/><img src="Screenshots/Login%20Pgae.png" alt="Login page" width="100%"/></td>
  </tr>
  <tr>
    <td colspan="2"><strong>Admin dashboard</strong><br/><img src="Screenshots/Admin%20Dashboard.png" alt="Admin dashboard" width="100%"/></td>
  </tr>
</table>

---

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Production database | Supabase PostgreSQL 17 |
| Database driver | Psycopg 3 with connection pooling |
| Frontend | HTML5, CSS3, JavaScript |
| Authentication | Flask sessions, Werkzeug password hashing |
| Reports | openpyxl, ReportLab |
| Production server | Gunicorn |
| Hosting | Render |
| Image storage | Supabase Storage (`car-images` bucket) |
| Configuration | Environment variables, python-dotenv |

---

## Current system architecture

The production web application uses Supabase PostgreSQL as its source of truth.

```text
Customer / Administrator Browser
               |
               v
        Flask Web Application
               |
               v
      Psycopg 3 Connection Pool
               |
               v
      Supabase PostgreSQL 17
               |
               +---- Supabase Storage
                     (car-images)
```

The Flask backend owns database access. Production database credentials and Supabase secret keys remain server-side and must never be embedded in a desktop client or public repository.

### Planned desktop integration

The companion Tkinter desktop application is being evolved into two isolated workspaces:

1. **Production Workspace** — employee and owner desktop clients will connect to the authenticated Flask HTTPS API. The website and desktop clients will share the same Supabase-backed production data.
2. **Private Workspace** — available only in the owner's desktop edition and connected to the owner's local MySQL database. It is not an employee feature and is not part of the hosted web application's database.

The desktop API integration and separate owner/employee builds are planned Stage 5 work; they should not be interpreted as already completed.

There is no bidirectional synchronization between the private local database and Supabase. Any future production-to-private backup/import will be explicit, owner-controlled, and validated before data is changed.

---

## Database and migration status

The Flask web application's production database was migrated from MySQL to **Supabase PostgreSQL 17**. The deployed Flask database layer uses Psycopg 3 and a PostgreSQL connection pool.

**Aiven is retired and is not part of the current application architecture.** The current Flask application does not require an Aiven connection string, host, or database credential. Historical Aiven exports, if retained in private archives, are historical backup artifacts only; they are not the active production database or the selected migration source.

The migration source selected for the Supabase cutover was the owner's local MySQL `car_rental_db`. The production target is Supabase PostgreSQL.

The owner's local MySQL database is intentionally retained for the planned owner-only Private Workspace. Its continued existence does not mean the Flask web application connects to MySQL.

---

## Deployment and configuration

The Flask application is hosted on **Render**, with Gunicorn as its WSGI server.

Health endpoint:

```text
/health
```

Current production start command:

```bash
gunicorn --bind 0.0.0.0:$PORT --workers 2 --threads 2 --timeout 60 "app:create_app()"
```

Configure secrets in the hosting provider's environment settings, never in source control.

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session and application secret |
| `DATABASE_URL` | Supabase PostgreSQL connection URI |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_STORAGE_BUCKET` | Storage bucket name (currently `car-images`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Storage credential; never expose to clients |

Do not commit real database URLs, passwords, Supabase secret/service-role keys, private certificates, or `.env` files.

---

## Repository contents

This public repository contains project information and interface screenshots. It does not contain the private application's complete backend, production database credentials, or deployment secrets.

- **Public showcase:** [CarRentalManagement-Showcase](https://github.com/Amrit-Roushan/CarRentalManagement-Showcase)
- **Application source:** [CarRentalManagementWebpage](https://github.com/Amrit-Roushan/CarRentalManagementWebpage) (private repository)
- **Live application:** [carrentalmanagementwebpage.onrender.com](https://carrentalmanagementwebpage.onrender.com/)

---

## Developer

**Amrit Roushan**

Built as a software project to develop practical skills in full-stack application development, database integration, authentication, and the design of customer and administrator workflows.

<div align="center">

**Explore the demo · Browse the screenshots · See the project in action**

[![GitHub](https://img.shields.io/badge/More%20Projects-Amrit--Roushan-181717?style=for-the-badge&logo=github)](https://github.com/Amrit-Roushan)

</div>
