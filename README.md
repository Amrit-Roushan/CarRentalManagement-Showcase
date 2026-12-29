# 🚗 Car Rental Management System

<div align="center">

**A Flask + PostgreSQL platform for managing the vehicle-rental journey — from browsing and booking to returns, billing, and administration.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Application-16a34a?style=for-the-badge&logo=render&logoColor=white)](https://carrentalmanagementwebpage.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Database](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

</div>

---

## Overview

The **Car Rental Management System (CRMS)** is a web application designed to bring customer-facing rental services and day-to-day rental operations into one platform.

Customers can explore vehicles, make bookings, review their rental information, and submit return requests. Administrators can manage the fleet, customers, rentals, billing, employees, attendance, and operational reports.

This repository is the **public project showcase**. The application implementation is maintained separately in a private repository.

## Live application

**[Open the Car Rental Management System](https://carrentalmanagementwebpage.onrender.com/)**

The web application is deployed on **Render**. Availability may depend on the hosting service.

---

## Features

### Customer experience

- Browse available vehicles and view individual car details
- Register, sign in, and manage an account
- Book a vehicle and view booking confirmation
- Review bookings, rentals, and invoices from the customer area
- Submit a vehicle return request

### Administration

- Dashboard with fleet and rental overview
- Add, edit, remove, and update vehicle availability
- Manage customer records and customer history
- Create and manage rentals, including vehicle returns
- Review billing information, outstanding dues, and invoices
- Manage employees, assignments, and attendance
- View payroll information
- Review customer messages and return requests
- Generate reports and export them as Excel or PDF files

---

## Screenshots

A look at the customer-facing pages and administration interface.

<table>
  <tr>
    <td width="50%">
      <strong>Home page</strong><br/>
      <img src="Screenshots/Home%20Page.png" alt="Car Rental Management System home page" width="100%"/>
    </td>
    <td width="50%">
      <strong>Vehicle listing</strong><br/>
      <img src="Screenshots/Car%20Listing.png" alt="Available vehicle listing" width="100%"/>
    </td>
  </tr>
  <tr>
    <td>
      <strong>Vehicle details</strong><br/>
      <img src="Screenshots/Car%20Details.png" alt="Vehicle details page" width="100%"/>
    </td>
    <td>
      <strong>Booking</strong><br/>
      <img src="Screenshots/Booking.png" alt="Vehicle booking page" width="100%"/>
    </td>
  </tr>
  <tr>
    <td>
      <strong>Booking summary</strong><br/>
      <img src="Screenshots/Booking%20Summary.png" alt="Booking summary" width="100%"/>
    </td>
    <td>
      <strong>Customer dashboard</strong><br/>
      <img src="Screenshots/Customer%20Dashboard.png" alt="Customer dashboard" width="100%"/>
    </td>
  </tr>
  <tr>
    <td>
      <strong>Driver details</strong><br/>
      <img src="Screenshots/Driver%20Details.png" alt="Driver details during the rental flow" width="100%"/>
    </td>
    <td>
      <strong>Sign-in page</strong><br/>
      <img src="Screenshots/Login%20Pgae.png" alt="Login page" width="100%"/>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <strong>Admin dashboard</strong><br/>
      <img src="Screenshots/Admin%20Dashboard.png" alt="Administrator dashboard" width="100%"/>
    </td>
  </tr>
</table>

---

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python, Flask |
| Production database | Supabase PostgreSQL 17 |
| PostgreSQL driver | Psycopg 3 with connection pooling |
| Frontend | HTML5, CSS3, JavaScript |
| Authentication | Flask sessions, Werkzeug password hashing |
| Reports | openpyxl, ReportLab |
| Production server | Gunicorn |
| Hosting | Render |
| Image storage | Supabase Storage (`car-images` bucket) |
| Configuration | Environment variables, python-dotenv |

---

## Application structure

The web application is organized around Flask blueprints and a shared PostgreSQL database layer.

| Module | Responsibility |
|---|---|
| Public | Home, about, services, contact, and public pages |
| Authentication | Registration, login, logout, and account activation |
| Cars | Vehicle browsing and fleet administration |
| Customers | Customer dashboard, profile, bookings, and rental history |
| Rentals | Booking workflow, rental management, and returns |
| Billing | Bills, due tracking, and invoices |
| Administration | Employees, attendance, payroll, messages, and return requests |
| Reports | Operational reports and PDF/Excel exports |
| Database | Psycopg connection pool and PostgreSQL operations |

---

## Database architecture

### Production database — Supabase PostgreSQL

The Flask web application uses **Supabase PostgreSQL 17** as its production database.

- Supabase project: `car-rental-db`
- Region: South Asia (Mumbai)
- Database engine: PostgreSQL 17
- Flask database driver: Psycopg 3 with connection pooling
- Production hosting: Render

The website's production data is stored in Supabase PostgreSQL. Database connection strings and credentials are supplied through server-side environment variables. They are not stored in this public showcase repository.

### Desktop application integration — planned

The Tkinter desktop application is being developed with two separate workspaces:

1. **Production Workspace:** Desktop clients will communicate with the Flask backend through an authenticated HTTPS REST API. This will allow authorized employees and the website to work with shared Supabase production data.
2. **Private Workspace:** The owner's desktop application will retain a separate, owner-only local MySQL database for private records. Employee builds will exclude this workspace.

The desktop API integration and workspace separation are planned development work; they should not be interpreted as already completed functionality.

### Aiven — retired from the active architecture

**Current status (December 29, 2026):** Aiven has been retired from the active application architecture. Supabase PostgreSQL is the production database. Local MySQL is retained only for the owner's planned Private Workspace.

Aiven is **not part of the current production architecture**. The Flask application has been migrated to Supabase PostgreSQL. No active Aiven database connection or Aiven credentials are required by the current application.

Historical Aiven exports or backup files may exist in older archives. They are retained only as historical records and are not the current production database or the selected source of the completed migration.

The completed migration used the owner's local MySQL `car_rental_db` as the selected source and Supabase PostgreSQL as the production target.

The owner's local MySQL database is retained separately for the planned Private Workspace. It is not the Flask production database.

---

## Deployment and configuration

The hosted application uses **Gunicorn** as its WSGI server and is deployed on **Render**. A health-check endpoint is available at:

`/health`

The Flask backend reads configuration from server-side environment variables:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session and application secret |
| `DATABASE_URL` | Supabase PostgreSQL connection URI |
| `SUPABASE_URL` | Supabase project URL for server-side Storage integration |
| `SUPABASE_STORAGE_BUCKET` | Storage bucket name (currently `car-images`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Optional server-side Storage credential; secret and never exposed to clients |

**Security note:** Set secrets in the hosting provider's environment settings. Never commit real credentials, database URLs, Supabase secret keys, or private certificates.

---

## Repository contents

This public repository is intended to present the project and its interface screenshots. It does not contain the private application's complete backend, templates, or deployment secrets.

- **Public showcase:** [CarRentalManagement-Showcase](https://github.com/Amrit-Roushan/CarRentalManagement-Showcase)
- **Application source:** [CarRentalManagementWebpage](https://github.com/Amrit-Roushan/CarRentalManagementWebpage) (private repository)
- **Live application:** [carrentalmanagementwebpage.onrender.com](https://carrentalmanagementwebpage.onrender.com/)

---

## Developer

**Amrit Roushan**

Built as a software project to practice full-stack application development, database integration, and the design of customer and administrator workflows.

---

<div align="center">

**Explore the demo · Browse the screenshots · See the project in action**

[![GitHub](https://img.shields.io/badge/More%20Projects-Amrit--Roushan-181717?style=for-the-badge&logo=github)](https://github.com/Amrit-Roushan)

</div>
