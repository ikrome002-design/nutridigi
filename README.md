# NutriDigi

**NutriDigi** is a SaaS web application for professional nutrition services, online consultation booking, invoice generation, and M-Pesa-powered payment confirmation.

The platform is designed for a clinical nutritionist or nutrition practice that wants a clean client-facing website where visitors can learn about services, book consultations, pay through M-Pesa, and receive automated confirmation through email and SMS.

> Tagline: **Personalized Nutrition for a Healthier You**

---

## Table of Contents

- [Overview](#overview)
- [Core Objectives](#core-objectives)
- [MVP Scope](#mvp-scope)
- [Key Features](#key-features)
- [User Journey](#user-journey)
- [Pages and Modules](#pages-and-modules)
- [Services and Pricing](#services-and-pricing)
- [Recommended Tech Stack](#recommended-tech-stack)
- [System Architecture](#system-architecture)
- [Booking and Payment Workflow](#booking-and-payment-workflow)
- [Suggested Database Schema](#suggested-database-schema)
- [Environment Variables](#environment-variables)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Security Considerations](#security-considerations)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [GitHub Deployment Notes](#github-deployment-notes)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

NutriDigi v1.0 is a functional MVP for digitizing nutrition consultation workflows. It combines a professional marketing website with operational booking and payment features.

The app focuses on four practical outcomes:

1. Present the nutritionist's brand, credentials, mission, values, and services.
2. Allow clients to select a service and book a preferred date and time.
3. Generate an invoice and collect payment using M-Pesa STK Push.
4. Confirm bookings automatically after successful payment.

The user-facing experience is intentionally simple:

```text
Browse services → Book consultation → Pay via M-Pesa → Receive confirmation
```

---

## Core Objectives

NutriDigi exists to make nutrition service delivery more accessible, professional, and reliable.

### Business Goals

- Increase trust in the nutritionist's services through a clean, professional online presence.
- Reduce manual booking coordination through a structured online booking workflow.
- Reduce payment friction by using M-Pesa STK Push.
- Give clients a transparent view of service costs, booking details, and payment status.
- Notify both the client and nutritionist after successful booking and payment.

### Product Goals

- Build a modern SaaS-style nutrition services platform.
- Prioritize usability, trust, clarity, and mobile responsiveness.
- Avoid outdated frontend patterns such as jQuery-heavy implementation.
- Use a maintainable backend and database structure suitable for future expansion.

---

## MVP Scope

### In Scope for v1.0

- Public marketing pages.
- Service listing and pricing display.
- Online booking form.
- Invoice generation after booking submission.
- M-Pesa STK Push payment flow.
- Payment success and failure handling.
- Email and SMS booking confirmations.
- Secure booking and payment record storage.
- Nutritionist notification after successful booking.

---

## Key Features

### 1. Public Website

NutriDigi includes public-facing pages that communicate credibility, services, pricing, and the booking process.

Main public sections:

- Homepage.
- About page.
- Services page.
- How It Works page.
- Payments page.
- Contact page.

### 2. Service Catalog

Clients can view available nutrition services with clear pricing and duration information.

Each service card should include:

- Service title.
- Description.
- Duration.
- Cost in Kenyan Shillings.
- **Book Now** call-to-action.

### 3. Online Booking

The booking form collects the essential details required to reserve a consultation and initiate payment.

Required fields:

- Full name.
- Phone number.
- Email address.
- Selected service.
- Preferred consultation date and time.

The phone number should match the client's M-Pesa line wherever possible.

### 4. Invoice Generation

After submitting the booking form, the system generates an invoice page containing:

- Service name.
- Duration.
- Cost.
- Booking reference number.
- Payment button.

### 5. M-Pesa STK Push Payment

NutriDigi uses M-Pesa STK Push to request payment directly on the client's phone.

Expected payment flow:

1. Client submits booking form.
2. System creates a pending booking.
3. System generates an invoice.
4. Client clicks **Pay via M-Pesa**.
5. Backend triggers Safaricom Daraja STK Push.
6. Client enters M-Pesa PIN on phone.
7. Safaricom sends callback response.
8. System updates booking payment status.
9. System confirms or rejects the booking based on payment result.

### 6. Payment Confirmation

The confirmation page handles both success and failure states.

Success state:

- Displays booking confirmed message.
- Shows service, date/time, amount paid, and transaction reference.
- Informs the client that email and SMS confirmation will be sent.

Failure state:

- Displays payment failed message.
- Allows the client to retry payment.

### 7. Email and SMS Notifications

After successful payment, the system should send:

- Confirmation email to the client.
- Confirmation SMS to the client.
- Booking notification email to the nutritionist.

Example SMS template:

```text
Your booking with NutriDigi is confirmed for [Date, Time]. Ref: [TransactionID].
```

### 8. Contact and WhatsApp Access

The contact page should provide:

- Contact form.
- Business phone number.
- WhatsApp-enabled contact option.
- Optional physical location map if the business has a physical office.

---

## User Journey

```mermaid
flowchart TD
    A[Visitor lands on Homepage] --> B[Views Services]
    B --> C[Selects Service]
    C --> D[Completes Booking Form]
    D --> E[Invoice Generated]
    E --> F[Clicks Pay via M-Pesa]
    F --> G[STK Push Sent]
    G --> H{Payment Successful?}
    H -->|Yes| I[Booking Confirmed]
    H -->|No| J[Payment Failed]
    I --> K[Client Receives Email and SMS]
    I --> L[Nutritionist Receives Booking Notification]
    J --> M[Client Can Retry Payment]
```

---

## Pages and Modules

### Public Pages

| Page | Purpose | Key Elements |
|---|---|---|
| Homepage | Introduce NutriDigi and drive conversion | Hero section, tagline, nutritionist intro, CTA buttons |
| About | Build trust and credibility | Nutritionist profile, credentials, mission, values |
| Services | Display available services | Service cards, pricing, duration, Book Now buttons |
| How It Works | Explain the booking process | 4-step timeline: choose service, book, pay, confirm |
| Payments | Explain M-Pesa payment flow | STK Push guide, transparent fees, payment FAQ |
| Booking | Capture consultation details | Client details, service selection, date/time picker |
| Invoice | Show payment request details | Service, cost, booking reference, Pay via M-Pesa button |
| Confirmation | Display payment result | Success/failure state, booking summary, retry option |
| Contact | Allow direct communication | Contact form, phone, WhatsApp, optional map |

---

## Services and Pricing

| Service | Duration | Price |
|---|---:|---:|
| Initial Consultation | 60 minutes | KES 1,700 |
| Follow-up Session | 30 minutes | KES 1,250 |
| Meal Planning | Custom duration | KES 5,000 |

---

## Recommended Tech Stack

The recommended implementation stack is modern JavaScript/TypeScript on the frontend and Laravel on the backend.

| Layer | Recommended Technology |
|---|---|
| Backend | Laravel / PHP |
| Frontend Framework | Vue.js or React.js |
| Frontend Language | JavaScript ES6+ with TypeScript preferred |
| Styling | Tailwind CSS or Bootstrap 5 |
| Database | MySQL or PostgreSQL |
| Authentication | Laravel Sanctum or Laravel Passport |
| API Style | REST or GraphQL |
| Payments | Safaricom Daraja API / M-Pesa STK Push |
| Notifications | Email service + SMS gateway |

### Frontend Guidance

Use modern JavaScript and preferably TypeScript for maintainability and scalability.

Avoid jQuery for this project because it is not ideal for component-based SaaS architecture and can make long-term maintenance harder.

---

## System Architecture

A practical v1.0 architecture can be structured as follows:

```text
Client Browser
    ↓
Frontend App / Blade Views / Vue / React
    ↓
Laravel Web Routes + API Routes
    ↓
Controllers / Services
    ↓
Database Layer
    ↓
MySQL or PostgreSQL
```

Payment and notification integrations:

```text
Laravel Backend
    ├── Safaricom Daraja API
    │       ├── STK Push Request
    │       └── Payment Callback
    ├── Email Provider
    │       ├── Client Confirmation Email
    │       └── Nutritionist Notification Email
    └── SMS Gateway
            └── Client Confirmation SMS
```

Suggested backend service classes:

```text
app/Services/BookingService.php
app/Services/InvoiceService.php
app/Services/MpesaService.php
app/Services/NotificationService.php
```

---

## Booking and Payment Workflow

### Booking Creation

1. Client selects a service.
2. Client completes booking form.
3. Backend validates booking data.
4. Backend stores the booking with `pending_payment` status.
5. Backend generates a booking reference.
6. Client is redirected to the invoice page.

### Invoice Payment

1. Invoice page displays service, amount, and booking reference.
2. Client clicks **Pay via M-Pesa**.
3. Backend validates payment request.
4. Backend initiates Daraja STK Push.
5. Booking remains pending until callback is received.

### Payment Callback

1. Safaricom sends callback to the configured callback URL.
2. Backend verifies callback payload.
3. Backend stores M-Pesa transaction reference.
4. Booking status changes to `confirmed` after successful payment.
5. Booking status changes to `payment_failed` after failed payment.
6. Notifications are sent only after confirmed payment.

---

## Suggested Database Schema

The exact schema can evolve during implementation, but the following tables are suitable for the MVP.

### `services`

| Column | Type | Notes |
|---|---|---|
| id | bigint | Primary key |
| name | string | Service name |
| slug | string | URL-friendly identifier |
| description | text | Service details |
| duration_minutes | integer nullable | Nullable for custom duration services |
| price_kes | integer | Price in Kenyan Shillings |
| is_active | boolean | Controls visibility |
| created_at | timestamp | Laravel timestamp |
| updated_at | timestamp | Laravel timestamp |

### `bookings`

| Column | Type | Notes |
|---|---|---|
| id | bigint | Primary key |
| booking_reference | string | Unique booking reference |
| service_id | foreignId | Linked service |
| full_name | string | Client name |
| phone_number | string | M-Pesa phone number |
| email | string | Client email |
| preferred_datetime | datetime | Requested consultation time |
| status | string | `pending_payment`, `confirmed`, `payment_failed`, `cancelled` |
| amount_kes | integer | Amount to be paid |
| created_at | timestamp | Laravel timestamp |
| updated_at | timestamp | Laravel timestamp |

### `payments`

| Column | Type | Notes |
|---|---|---|
| id | bigint | Primary key |
| booking_id | foreignId | Linked booking |
| provider | string | Example: `mpesa` |
| checkout_request_id | string nullable | Daraja checkout request ID |
| merchant_request_id | string nullable | Daraja merchant request ID |
| mpesa_receipt_number | string nullable | M-Pesa receipt/reference |
| phone_number | string | Paying phone number |
| amount_kes | integer | Paid amount |
| status | string | `pending`, `successful`, `failed` |
| raw_callback_payload | json nullable | Full callback payload for audit/debugging |
| paid_at | timestamp nullable | Payment completion time |
| created_at | timestamp | Laravel timestamp |
| updated_at | timestamp | Laravel timestamp |

### `contact_messages`

| Column | Type | Notes |
|---|---|---|
| id | bigint | Primary key |
| full_name | string | Sender name |
| email | string | Sender email |
| phone_number | string nullable | Optional phone number |
| message | text | Contact message |
| status | string | `new`, `read`, `resolved` |
| created_at | timestamp | Laravel timestamp |
| updated_at | timestamp | Laravel timestamp |

---

## Environment Variables

Create a `.env` file based on `.env.example` and configure the following values.

```env
APP_NAME=Nutridigi
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nutridigi
DB_USERNAME=root
DB_PASSWORD=

# Mail
MAIL_MAILER=smtp
MAIL_HOST=
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=no-reply@nutridigi.com
MAIL_FROM_NAME="Nutridigi"

# M-Pesa Daraja
MPESA_ENV=sandbox
MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_CALLBACK_URL="${APP_URL}/api/mpesa/callback"
MPESA_TRANSACTION_TYPE=CustomerPayBillOnline

# SMS Gateway
SMS_PROVIDER=
SMS_API_KEY=
SMS_SENDER_ID=Nutridigi

# Nutritionist Notification
NUTRITIONIST_EMAIL=
NUTRITIONIST_PHONE=
```

Never commit real production secrets to GitHub.

---

## Installation and Setup

These steps assume a Laravel-based implementation with a modern JavaScript frontend.

### Prerequisites

- PHP 8.2+
- Composer
- Node.js 18+
- npm or pnpm
- MySQL or PostgreSQL
- Safaricom Daraja sandbox or production credentials
- SMS gateway credentials
- SMTP/email credentials

### Clone the Repository

```bash
git clone https://github.com/<your-username>/nutridigi.git
cd nutridigi
```

### Install Backend Dependencies

```bash
composer install
```

### Install Frontend Dependencies

```bash
npm install
```

### Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Update database, M-Pesa, email, and SMS values in `.env`.

### Run Database Migrations

```bash
php artisan migrate
```

### Seed Initial Services

Create seeders for the default NutriDigi services, then run:

```bash
php artisan db:seed
```

Suggested seeded services:

- Initial Consultation — KES 1,700 — 60 minutes.
- Follow-up Session — KES 1,250 — 30 minutes.
- Meal Planning — KES 5,000 — custom duration.

---

## Running the Application

### Start Laravel Server

```bash
php artisan serve
```

### Start Frontend Dev Server

```bash
npm run dev
```

The local app will typically run at:

```text
http://localhost:8000
```

---

## Testing

The project should follow a strict evidence-based development workflow:

1. Prove the problem.
2. Perform root cause analysis.
3. Fix with precision.
4. Test thoroughly.
5. Demonstrate resolution.

### Suggested Test Coverage

#### Booking Tests

- Client can submit a valid booking.
- Booking reference is generated.
- Booking is stored with `pending_payment` status.
- Invalid booking data is rejected.

#### Payment Tests

- STK Push request is generated with the correct amount and phone number.
- Payment callback updates payment status correctly.
- Successful payment confirms booking.
- Failed payment marks booking as failed and allows retry.

#### Notification Tests

- Client email is sent after successful payment.
- Client SMS is sent after successful payment.
- Nutritionist notification email is sent after successful payment.
- Notifications are not sent before payment confirmation.

#### Security Tests

- Payment callback route validates payload integrity.
- Contact form includes validation and spam protection.

### Run Laravel Tests

```bash
php artisan test
```

### Run Frontend Build

```bash
npm run build
```

---

## Security Considerations

- Store all secrets in environment variables.
- Do not commit `.env` files.
- Validate and sanitize all form inputs.
- Use HTTPS in production.
- Verify payment callbacks before confirming bookings.
- Store raw payment callback payloads for auditing, but avoid exposing them publicly.
- Rate-limit booking, contact, and payment initiation endpoints.
- Use CSRF protection for web forms.
- Log payment errors without leaking client-sensitive data.

---

## Project Structure

A clean Laravel-based structure can look like this:

```text
nutridigi/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── BookingController.php
│   │   │   ├── ContactController.php
│   │   │   ├── MpesaController.php
│   │   │   └── ServiceController.php
│   │   └── Requests/
│   ├── Models/
│   │   ├── Booking.php
│   │   ├── ContactMessage.php
│   │   ├── Payment.php
│   │   └── Service.php
│   ├── Notifications/
│   └── Services/
│       ├── BookingService.php
│       ├── InvoiceService.php
│       ├── MpesaService.php
│       └── NotificationService.php
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── js/
│   ├── css/
│   └── views/
├── routes/
│   ├── web.php
│   └── api.php
├── tests/
├── .env.example
├── composer.json
├── package.json
└── README.md
```

---

## Roadmap

### v1.0 MVP

- Public website pages.
- Service catalog.
- Booking form.
- Invoice page.
- M-Pesa STK Push integration.
- Payment confirmation page.
- Email and SMS notifications.
- Secure booking/payment persistence.

### Phase 1.1

- Client accounts.
- Rescheduling and cancellation workflows.
- Automated reminders before consultations.
- Nutrition resource library.
- Online consultation links.
- Client-facing booking history.

---

## GitHub Deployment Notes

Before pushing to GitHub:

1. Confirm `.env` is listed in `.gitignore`.
2. Keep `.env.example` committed with placeholder values only.
3. Remove debug logs and temporary test files.
4. Run tests.
5. Run production build.
6. Confirm the README reflects the actual implemented stack.

### Initialize Git

```bash
git init
git add .
git commit -m "Initial NutriDigi SaaS MVP"
```

### Connect Remote Repository

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/nutridigi.git
git push -u origin main
```

---

## Contributing

This project should maintain a precise, test-backed engineering workflow.

Before submitting changes:

- Confirm the issue is real and reproducible.
- Identify the root cause.
- Apply the smallest correct fix.
- Run the relevant backend and frontend tests.
- Document proof that the change works.

---

## License

This project is currently unlicensed. Add a license before public distribution.

Recommended options:

- **MIT License** for permissive open-source distribution.
- **Proprietary License** if NutriDigi is intended to remain private/commercial.

---

## Author

**Nutridigi**

Professional nutrition services, digital booking, and M-Pesa-powered payment confirmation.
