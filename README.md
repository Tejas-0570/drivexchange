# DriveXchange

**An online marketplace for buying and selling cars, with secure payments.**

DriveXchange connects car sellers and buyers on one trusted platform. Sellers publish listings, an admin approves them, and buyers search, purchase and pay online through Razorpay. Payment results are confirmed by a gateway webhook, so transaction records stay correct even if the buyer closes the browser.

> Internship project, December 2026. Built module by module, with API design and database design finished before coding.

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Database design](#database-design)
- [API overview](#api-overview)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Screenshots](#screenshots)
- [Project status and roadmap](#project-status-and-roadmap)
- [Documentation](#documentation)
- [Author](#author)

---

## Features

**Implemented**

- Registration and login with JWT authentication
- Role-based access control: `BUYER`, `SELLER`, `ADMIN`
- Profile management (`/users/me`)
- Car listing CRUD with owner-only edit and delete
- Search and filter with pagination and sorting
- Admin approval workflow: new listings stay `PENDING` until approved
- Transactions with a price snapshot taken at purchase time
- Razorpay checkout (test mode) with webhook-based payment confirmation
- Ratings and reviews, only for completed transactions and once per transaction
- Admin APIs: pending listings, approve, list users
- Versioned REST API (`/api/v1`), one response envelope and global exception handling

**Planned**

- PDF invoice generation and download
- Real-time notifications (WebSocket, email, SMS)
- Installment payments

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot, Spring Data JPA / Hibernate, Spring Security, Bean Validation |
| Auth | JWT, BCrypt |
| Database | PostgreSQL |
| Frontend | React |
| Payments | Razorpay (test mode) |
| API docs | springdoc-openapi (Swagger UI) |
| Build and VCS | Maven, Git, GitHub |

## Architecture

```
React  ->  JWT filter  ->  Controller  ->  Service  ->  Repository  ->  PostgreSQL
                                              |
                                              +--> Razorpay (create order)
Razorpay  --webhook-->  /api/v1/payments/webhook
```

Diagrams are in [`docs/diagrams`](docs/diagrams): architecture, use case, system flow, authentication flow, payment flow and ERD.

## Database design

Main tables: `users`, `cars`, `car_images`, `transactions`, `payments`, `reviews`.

Key decisions:

- The transaction stores its own **agreed amount**, so later price edits do not change history.
- One transaction can have **many payments** (retries).
- **One review per transaction** (unique constraint).
- Money is stored as `DECIMAL`; enums are stored as strings.

See [`docs/diagrams/erd.png`](docs/diagrams/erd.png).

## API overview

Base path: `/api/v1`. Protected endpoints need `Authorization: Bearer <token>`.

| Module | Method | Endpoint | Access |
|---|---|---|---|
| Auth | POST | `/auth/register` | Public |
| Auth | POST | `/auth/login` | Public |
| Users | GET, PUT | `/users/me` | Authenticated |
| Cars | POST | `/cars` | Seller |
| Cars | GET | `/cars` (filters, `page`, `size`, `sort`) | Authenticated |
| Cars | GET | `/cars/{id}` | Authenticated |
| Cars | PUT, DELETE | `/cars/{id}` | Seller (owner) |
| Transactions | POST | `/transactions` | Buyer |
| Transactions | GET | `/transactions/{id}` | Buyer / Seller |
| Payments | POST | `/payments/checkout` | Buyer |
| Payments | POST | `/payments/webhook` | Razorpay (signed) |
| Reviews | POST | `/reviews` | Buyer |
| Reviews | GET | `/cars/{id}/reviews` | Authenticated |
| Admin | GET | `/admin/listings/pending` | Admin |
| Admin | PATCH | `/admin/listings/{id}/approve` | Admin |
| Admin | GET | `/admin/users` | Admin |
| Invoices | GET | `/invoices/{transactionId}` | Planned |
| Notifications | GET | `/notifications` | Planned |

## Getting started

### Prerequisites

- JDK 17 (or 11+), Maven
- PostgreSQL
- Node.js (LTS) and npm
- Razorpay test-mode Key ID and Key Secret

### Backend

```bash
git clone https://github.com/Tejas-0570/drivexchange
cd drivexchange/backend

# 1. Create the database
#    CREATE DATABASE drivexchange;

# 2. Set configuration (environment variables or application-dev.yml):
#    DB URL, DB username, DB password, JWT secret, Razorpay key id and secret

# 3. Run
./mvnw spring-boot:run
```

### Frontend

```bash
cd drivexchange/frontend
npm install
npm start        # or: npm run dev
```

Set the backend URL (`http://localhost:8080/api/v1`) and the Razorpay key id in the frontend environment file.

### Testing the webhook locally

Razorpay must reach your backend. Expose it with a tunnel such as ngrok and register `https://<public-url>/api/v1/payments/webhook` in the Razorpay dashboard (test mode).

> Never commit secrets (database password, JWT secret, Razorpay keys). Use environment variables.

## Project structure

Adjust this to match your repository.

```
DriveXchange/
  backend/            Spring Boot application
  frontend/           React application
  docs/
    DriveXchange_Project_Report.docx
    DriveXchange_Presentation.pptx
    diagrams/         architecture, ERD, use case, flows
  README.md
```

## Screenshots

Add your screenshots to `docs/screenshots/` and update the paths.

| Screen | Image |
|---|---|
| Login | `![Login](docs/screenshots/login.png)` |
| Home and search | `![Home](docs/screenshots/home.png)` |
| Car details | `![Car details](docs/screenshots/car-details.png)` |
| Razorpay checkout | `![Checkout](docs/screenshots/checkout.png)` |
| Seller dashboard | `![Seller](docs/screenshots/seller.png)` |
| Admin dashboard | `![Admin](docs/screenshots/admin.png)` |

## Project status and roadmap

- [x] Authentication and user management
- [x] Car listings with search and pagination
- [x] Transactions
- [x] Razorpay payments with webhook
- [x] Admin module
- [x] Ratings and reviews
- [ ] PDF invoices
- [ ] Real-time notifications
- [ ] Installment payments
- [ ] Automated tests and CI
- [ ] Docker and deployment

## Documentation

- Full project report: [`docs/DriveXchange_Project_Report.docx`](docs/DriveXchange_Project_Report.docx)
- Presentation: [`docs/DriveXchange_Presentation.pptx`](docs/DriveXchange_Presentation.pptx)
- Diagrams: [`docs/diagrams`](docs/diagrams)

## Author

**Tejas Ravindra Waydande** - [tejaswaydande00@gmail.com / https://www.linkedin.com/in/tejas-waydande]

Mentor: Vaibhav Barde
