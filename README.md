# NutriDigi

**NutriDigi** is a SaaS web application for professional nutrition services, online consultation booking, invoice generation, and M-Pesa payment processing.

The platform is designed as more than a brochure website. Its core purpose is to let clients discover nutrition services, book consultations, pay through M-Pesa STK Push, and receive confirmation after payment verification.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Core Features](#core-features)
- [MVP Scope](#mvp-scope)
- [User Journey](#user-journey)
- [Pages and Main Screens](#pages-and-main-screens)
- [Services and Pricing](#services-and-pricing)
- [Booking and Payment Workflow](#booking-and-payment-workflow)
- [Recommended Tech Stack](#recommended-tech-stack)
- [Architecture](#architecture)
- [Suggested Project Structure](#suggested-project-structure)
- [Environment Variables](#environment-variables)
- [Installation](#installation)
- [Running Locally](#running-locally)
- [Database Setup](#database-setup)
- [M-Pesa Daraja Setup](#m-pesa-daraja-setup)
- [Notifications](#notifications)
- [Suggested API Endpoints](#suggested-api-endpoints)
- [Suggested Database Models](#suggested-database-models)
- [Security Requirements](#security-requirements)
- [Testing](#testing)
- [Deployment](#deployment)
- [GitHub Push Checklist](#github-push-checklist)
- [Development Principles](#development-principles)
- [Roadmap](#roadmap)
- [License](#license)

---

## Project Overview

NutriDigi helps a clinical nutritionist offer digital consultation services through a structured web platform.

Clients can:

1. View available nutrition services.
2. Select a service.
3. Submit booking details.
4. Receive an invoice.
5. Pay using M-Pesa STK Push.
6. Get confirmation after successful payment.
7. Receive booking details through email and, where enabled, SMS.

The business goal is to provide a clean, trustworthy, client-facing nutrition platform with real booking and payment functionality.

---

## Core Features

### Public Website

- Homepage with NutriDigi tagline and clear calls to action.
- About page with the nutritionist profile, credentials, mission, vision, and values.
- Services page showing consultation packages, duration, cost, and booking buttons.
- How It Works section explaining service selection, booking, payment, and confirmation.
- Payments section explaining M-Pesa payment flow and fees.
- Contact form for client inquiries.
- Business phone or WhatsApp contact option.
- Optional map/location support for physical consultations.

### Booking

- Guest booking flow.
- Service selection.
- Client details collection:
  - Full name.
  - Phone number.
  - Email address.
  - Selected service.
  - Preferred date and time.
- Booking reference generation.
- Booking status tracking.

### Payments

- Invoice generation after booking submission.
- M-Pesa STK Push payment initiation.
- Safaricom Daraja API integration.
- Payment callback handling.
- Payment success and failure states.
- Retry payment support for failed transactions.
- Payment reference storage.

### Notifications

- Email confirmation to client after successful payment.
- Email notification to nutritionist/admin after a new confirmed booking.
- Optional SMS confirmation through an SMS gateway.

### Optional Admin Features

The MVP can run without an administrator account. The broader product scope supports future admin features such as:

- Admin authentication.
- Booking dashboard.
- Payment status overview.
- Calendar view.
- Export bookings to CSV or Excel.

---

## MVP Scope

The MVP should prioritize the following:

- Public landing page.
- Services listing.
- Booking form.
- Invoice/payment page.
- M-Pesa STK Push payment flow.
- Payment confirmation page.
- Contact form.
- Backend workflows for storing bookings and sending notifications.

The admin dashboard should be treated as a second-phase feature unless the current implementation already includes it.

---

## User Journey

Example client flow:

1. A client lands on NutriDigi.
2. The client reviews available services.
3. The client clicks **Book Now** on a service card.
4. The booking form opens with the selected service pre-filled.
5. The client enters name, phone number, email, and preferred date/time.
6. NutriDigi generates an invoice with service details and price.
7. The client clicks **Pay via M-Pesa**.
8. The client receives an STK Push on their phone.
9. The client enters their M-Pesa PIN.
10. Safaricom sends a Daraja callback to the backend.
11. NutriDigi verifies payment status.
12. On success, the booking is confirmed.
13. The client receives confirmation details.
14. The nutritionist receives a new booking notification.

---

## Pages and Main Screens

| Page / Screen | Purpose | Key Elements |
|---|---|---|
| Homepage | First impression and conversion | Hero, tagline, intro, CTA buttons |
| Services | Show available packages | Service cards, price, duration, Book Now buttons |
| Booking Form | Collect client booking details | Name, phone, email, service, preferred date/time |
| Invoice & Payment | Display invoice and trigger payment | Service, cost, booking reference, Pay via M-Pesa button |
| Payment Confirmation | Show final payment result | Success/failure message, booking details, retry option |
| How It Works | Explain process | Select service, book online, pay via M-Pesa, get confirmation |
| Payments | Explain payment method | M-Pesa-only instructions, fee transparency, STK Push explanation |
| About | Build trust | Profile, credentials, certifications, mission, values |
| Contact | Capture inquiries | Contact form, business phone, optional WhatsApp |

---

## Services and Pricing

Initial MVP service examples:

| Service | Price | Duration |
|---|---:|---|
| Initial Consultation | KES 1,700.00 | 60 minutes |
| Follow-up Session | KES 1,250.00 | 30 minutes |
| Meal Planning | KES 5,000.00 | Custom duration |

These values should be stored in the database or configuration layer rather than hard-coded directly into templates.

---

## Booking and Payment Workflow

### 1. Service Selection

The client clicks **Book Now** from the Services page.

Expected behavior:

- Redirect to booking form.
- Pre-fill selected service where applicable.
- Preserve selected service ID or slug in the request.

### 2. Booking Form Submission

The client submits:

- Full name.
- Phone number.
- Email address.
- Service selection.
- Preferred consultation date and time.

Expected backend behavior:

- Validate all fields.
- Normalize phone number into Safaricom-compatible format.
- Create a pending booking.
- Generate a unique booking reference.
- Generate invoice details.

### 3. M-Pesa STK Push

After invoice creation, the client clicks **Pay via M-Pesa**.

Expected backend behavior:

- Create a pending payment record.
- Request STK Push through Safaricom Daraja API.
- Store checkout request ID.
- Return payment initiation status to the frontend.

### 4. Daraja Callback

Safaricom posts payment result data to the configured callback URL.

Expected backend behavior:

- Validate callback payload.
- Match callback to the pending payment using checkout request ID or merchant request ID.
- Store raw callback payload securely for audit/debugging where appropriate.
- Mark payment as successful or failed.
- Confirm booking only after successful payment.
- Trigger client and admin notifications.

### 5. Confirmation

Successful payment should show:

- Confirmation message.
- Booking reference.
- Service name.
- Date and time.
- Payment reference.

Failed payment should show:

- Failure message.
- Safe retry option.
- No confirmed booking status until payment succeeds.

---

## Recommended Tech Stack

This README assumes a Laravel-first SaaS implementation using modern JavaScript.

| Layer | Recommended Technology |
|---|---|
| Backend | Laravel / PHP |
| Frontend | Vue.js or React.js |
| Frontend Language | JavaScript ES6+ or TypeScript |
| Styling | Tailwind CSS or Bootstrap 5 |
| Database | MySQL or PostgreSQL |
| API/Auth | Laravel Sanctum, Passport, REST, or GraphQL |
| Payments | Safaricom Daraja API |
| Notifications | Laravel Mail, queue workers, SMS gateway |
| Hosting | Vercel, Render, DigitalOcean, Heroku, or similar |

Avoid jQuery for this project. NutriDigi should use modern JavaScript and a component-based frontend architecture.

---

## Architecture

Recommended high-level architecture:

```text
Client Browser
    |
    |  Public pages / booking form / payment UI
    v
Frontend App
    |
    |  HTTPS API requests
    v
Laravel Backend API
    |
    |-- Booking service
    |-- Invoice service
    |-- Payment service
    |-- Daraja callback handler
    |-- Notification service
    |
    |  Database writes
    v
MySQL / PostgreSQL

External Services:
    - Safaricom Daraja API for M-Pesa STK Push and payment callbacks
    - Mail provider for client/admin email notifications
    - Optional SMS gateway for SMS confirmations
```

The payment callback route must be publicly reachable over HTTPS in production.

---

## Suggested Project Structure

A Laravel + modern frontend structure may look like this:

```text
nutridigi/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── BookingController.php
│   │   │   ├── PaymentController.php
│   │   │   ├── DarajaCallbackController.php
│   │   │   └── ContactController.php
│   │   ├── Requests/
│   │   └── Middleware/
│   ├── Models/
│   │   ├── Booking.php
│   │   ├── Service.php
│   │   ├── Payment.php
│   │   └── ContactMessage.php
│   ├── Services/
│   │   ├── BookingService.php
│   │   ├── InvoiceService.php
│   │   ├── DarajaService.php
│   │   └── NotificationService.php
│   └── Mail/
├── config/
│   ├── services.php
│   └── nutridigi.php
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── resources/
│   ├── js/
│   │   ├── Pages/
│   │   ├── Components/
│   │   └── app.ts
│   ├── css/
│   └── views/
├── routes/
│   ├── web.php
│   └── api.php
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env.example
├── .gitignore
├── composer.json
├── package.json
└── README.md
```

For a split frontend/backend repository, keep the same domain responsibilities but separate the frontend and backend into dedicated apps.

---

## Environment Variables

Create a local `.env` file from `.env.example`.

Never commit `.env` to GitHub.

```env
APP_NAME=Nutridigi
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nutridigi
DB_USERNAME=root
DB_PASSWORD=

CACHE_DRIVER=file
QUEUE_CONNECTION=database
SESSION_DRIVER=file

MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=no-reply@nutridigi.example
MAIL_FROM_NAME="Nutridigi"

ADMIN_NOTIFICATION_EMAIL=admin@nutridigi.example
BUSINESS_PHONE=+254700000000
WHATSAPP_PHONE=+254700000000

MPESA_ENV=sandbox
MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_STK_CALLBACK_URL=https://your-domain.com/api/payments/mpesa/callback
MPESA_ACCOUNT_REFERENCE=Nutridigi
MPESA_TRANSACTION_DESCRIPTION="Nutridigi consultation booking"

SMS_PROVIDER=
SMS_API_KEY=
SMS_SENDER_ID=Nutridigi
```

Production must use real provider values, HTTPS callback URLs, secure queue processing, and disabled debug mode.

---

## Installation

### Prerequisites

Recommended local tools:

- PHP 8.2 or newer.
- Composer.
- Node.js 20 LTS or newer.
- npm, pnpm, or yarn.
- MySQL or PostgreSQL.
- Git.
- Safaricom Daraja sandbox credentials.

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

### Create Environment File

```bash
cp .env.example .env
php artisan key:generate
```

### Configure Database

Update the database values in `.env`, then run:

```bash
php artisan migrate
```

Optionally seed base service data:

```bash
php artisan db:seed
```

---

## Running Locally

Start the backend:

```bash
php artisan serve
```

Start the frontend build/dev server:

```bash
npm run dev
```

Run queue workers for notifications and payment follow-up jobs:

```bash
php artisan queue:work
```

For local M-Pesa callback testing, expose the backend using a secure tunnel such as ngrok, Cloudflare Tunnel, or an equivalent HTTPS tunnel.

---

## Database Setup

Suggested setup flow:

```bash
php artisan migrate:fresh --seed
```

The seed data should include the initial services:

- Initial Consultation.
- Follow-up Session.
- Meal Planning.

Do not store payment credentials, mail credentials, or SMS API keys in the database unless encrypted and access-controlled.

---

## M-Pesa Daraja Setup

NutriDigi needs Daraja integration for STK Push and callback verification.

Recommended implementation steps:

1. Create a Safaricom Daraja developer account.
2. Create or select an app in the Daraja portal.
3. Copy sandbox consumer key and consumer secret.
4. Set the M-Pesa shortcode and passkey.
5. Configure the STK callback URL.
6. Confirm the callback URL is reachable over HTTPS.
7. Test STK Push using sandbox credentials.
8. Store checkout request IDs and callback responses.
9. Confirm bookings only after a successful callback result.

Important payment rules:

- Never trust frontend payment status alone.
- Never confirm a booking before backend callback verification.
- Always keep a pending state while waiting for Daraja response.
- Make the callback handler idempotent to avoid duplicate confirmations.
- Store enough transaction metadata for reconciliation and support.

---

## Notifications

NutriDigi should notify both the client and the nutritionist/admin.

### Client Confirmation

Send after successful payment:

- Booking reference.
- Service name.
- Consultation date and time.
- Payment reference.
- Support contact.

### Admin/Nutritionist Notification

Send after successful payment:

- Client name.
- Client phone.
- Client email.
- Service booked.
- Preferred date and time.
- Payment reference.

SMS should be optional because the scope lists it as optional.

---

## Suggested API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/services` | List available services |
| POST | `/api/bookings` | Create pending booking |
| GET | `/api/bookings/{reference}` | Retrieve booking details |
| POST | `/api/payments/mpesa/stk-push` | Initiate M-Pesa STK Push |
| POST | `/api/payments/mpesa/callback` | Receive Daraja payment callback |
| GET | `/api/payments/{reference}/status` | Check payment status |
| POST | `/api/contact` | Submit contact form |

Optional admin endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/admin/bookings` | List bookings |
| GET | `/api/admin/bookings/export` | Export bookings to CSV/Excel |
| GET | `/api/admin/payments` | List payment records |

---

## Suggested Database Models

### `services`

| Field | Purpose |
|---|---|
| `id` | Primary key |
| `name` | Service name |
| `slug` | URL-safe identifier |
| `description` | Service description |
| `price` | Service cost in KES |
| `duration_minutes` | Duration where applicable |
| `is_active` | Controls visibility |

### `bookings`

| Field | Purpose |
|---|---|
| `id` | Primary key |
| `booking_reference` | Public booking reference |
| `service_id` | Selected service |
| `full_name` | Client full name |
| `phone` | Client phone number |
| `email` | Client email |
| `preferred_datetime` | Preferred appointment time |
| `status` | pending, confirmed, cancelled, failed |
| `confirmed_at` | Confirmation timestamp |

### `payments`

| Field | Purpose |
|---|---|
| `id` | Primary key |
| `booking_id` | Linked booking |
| `amount` | Amount paid |
| `currency` | KES |
| `provider` | mpesa |
| `status` | pending, successful, failed |
| `merchant_request_id` | Daraja merchant request ID |
| `checkout_request_id` | Daraja checkout request ID |
| `mpesa_receipt_number` | M-Pesa receipt/reference |
| `phone` | Paying phone number |
| `paid_at` | Payment timestamp |

### `payment_callbacks`

| Field | Purpose |
|---|---|
| `id` | Primary key |
| `payment_id` | Linked payment where matched |
| `provider` | mpesa |
| `payload` | Callback payload, stored securely |
| `result_code` | Daraja result code |
| `processed_at` | Processing timestamp |

### `contact_messages`

| Field | Purpose |
|---|---|
| `id` | Primary key |
| `full_name` | Sender name |
| `email` | Sender email |
| `phone` | Sender phone |
| `message` | Inquiry message |
| `status` | unread, read, responded |

---

## Security Requirements

Minimum security requirements:

- Use HTTPS in production.
- Do not commit `.env` files.
- Do not expose Daraja credentials to the frontend.
- Validate all booking, contact, and payment requests.
- Sanitize user-generated input before display.
- Rate-limit booking, payment, and contact endpoints.
- Make payment callback handling idempotent.
- Encrypt or protect sensitive payment callback data.
- Store only the payment metadata needed for reconciliation.
- Disable debug mode in production.
- Use secure session and cookie settings in production.
- Restrict admin routes if admin functionality is added.

---

## Testing

Recommended test coverage:

### Unit Tests

- Phone number normalization.
- Booking reference generation.
- Invoice amount calculation.
- Service pricing logic.
- Daraja response parsing.

### Feature Tests

- Client can submit a valid booking.
- Invalid booking data is rejected.
- Invoice is generated for pending booking.
- STK Push request creates pending payment.
- Successful callback confirms booking.
- Failed callback does not confirm booking.
- Duplicate callback does not duplicate confirmation.
- Confirmation email is queued after successful payment.
- Contact form submission stores message and notifies admin.

### Example Commands

```bash
php artisan test
```

```bash
npm run test
```

```bash
npm run lint
```

```bash
npm run build
```

Before merging or pushing major changes, confirm:

- All backend tests pass.
- Frontend build succeeds.
- Payment callback flow has been tested in sandbox.
- No credentials are present in committed files.

---

## Deployment

Recommended production deployment checklist:

1. Configure production `.env` variables.
2. Set `APP_ENV=production`.
3. Set `APP_DEBUG=false`.
4. Configure production database.
5. Run migrations.
6. Build frontend assets.
7. Configure queue workers.
8. Configure scheduler/cron where needed.
9. Configure mail provider.
10. Configure SMS provider if enabled.
11. Configure Daraja production credentials.
12. Confirm Daraja callback URL is public HTTPS.
13. Set up logging and monitoring.
14. Test booking and payment flow with a real controlled transaction.

Common Laravel production commands:

```bash
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
npm ci
npm run build
```

Queue worker example:

```bash
php artisan queue:work --tries=3 --timeout=90
```

---

## GitHub Push Checklist

Before pushing to GitHub:

- [ ] Confirm `.env` is ignored.
- [ ] Commit `.env.example`, not `.env`.
- [ ] Confirm Daraja keys are not committed.
- [ ] Confirm mail/SMS credentials are not committed.
- [ ] Confirm generated invoices, exports, logs, and database dumps are ignored.
- [ ] Run backend tests.
- [ ] Run frontend build.
- [ ] Review `git status` carefully.
- [ ] Commit clean source files only.

Useful commands:

```bash
git status
```

```bash
git add .
git commit -m "Initial NutriDigi SaaS app"
git branch -M main
git remote add origin https://github.com/<your-username>/nutridigi.git
git push -u origin main
```

When a secret was accidentally committed, rotating the exposed secret is safer than only deleting it from the latest commit.

---

## Development Principles

NutriDigi development should follow a disciplined engineering workflow:

1. Prove issues with clear evidence.
2. Identify the root cause before fixing.
3. Fix the actual cause rather than masking symptoms.
4. Test thoroughly after every meaningful change.
5. Demonstrate that the system behaves correctly after the fix.

This is especially important for payment, booking confirmation, and notification workflows because incorrect state handling can produce duplicate bookings, false confirmations, or lost payment records.

---

## Roadmap

Recommended phased roadmap:

### Phase 1: MVP

- Public pages.
- Services listing.
- Booking form.
- Invoice generation.
- M-Pesa STK Push integration.
- Daraja callback verification.
- Payment confirmation page.
- Client email confirmation.
- Admin/nutritionist email notification.

### Phase 2: Operational Tools

- Admin login.
- Booking dashboard.
- Payment dashboard.
- Calendar view.
- CSV/Excel export.
- SMS confirmations.

### Phase 3: SaaS Expansion

- Client accounts.
- Rescheduling flow.
- Nutrition plan delivery.
- Online consultation links.
- Multi-nutritionist support.
- Analytics dashboard.
- Automated reminders.

---

## License

This project is currently private/proprietary unless a license file is added.

For open-source release, add a `LICENSE` file and update this section accordingly.

---

## Repository Name Recommendation

Recommended GitHub repository name:

```text
nutridigi
```

Alternative names:

```text
nutridigi-saas
nutridigi-platform
nutridigi-booking-payments
```
