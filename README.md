# Nutridigi

**Nutridigi** is a SaaS web platform for digital nutrition, wellness consultancy, appointment booking, nutrition planning, payments, and administrative operations. The platform is designed to help users discover nutrition services, book consultations with doctors or nutrition professionals, pay securely through M-Pesa, receive automated confirmations, access personalized nutrition plans, and interact with educational wellness resources.

The product direction is a professional, trustworthy, and user-friendly nutrition technology platform with strong operational support for bookings, payments, notifications, content, and reporting.

---

## Table of Contents

- [Overview](#overview)
- [Core Value Proposition](#core-value-proposition)
- [Main Features](#main-features)
- [User Roles](#user-roles)
- [Application Modules](#application-modules)
- [Recommended Technology Stack](#recommended-technology-stack)
- [System Architecture](#system-architecture)
- [Key User Flows](#key-user-flows)
- [M-Pesa Payment Flow](#m-pesa-payment-flow)
- [Notification Flow](#notification-flow)
- [Authentication & Account Recovery](#authentication--account-recovery)
- [Suggested Database Model](#suggested-database-model)
- [Environment Variables](#environment-variables)
- [Local Development Setup](#local-development-setup)
- [Testing Strategy](#testing-strategy)
- [Security Considerations](#security-considerations)
- [Coding Principles](#coding-principles)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Roadmap](#roadmap)
- [GitHub Push Checklist](#github-push-checklist)
- [License](#license)

---

## Overview

Nutridigi combines nutrition consultancy, digital wellness coaching, booking management, M-Pesa payment processing, nutrition plan generation, content publishing, and administration into one SaaS platform.

The MVP focuses on:

- Public marketing pages for trust-building and conversion.
- Doctor or nutritionist selection.
- Consultancy booking with calendar-based availability.
- M-Pesa payment confirmation.
- Manual payment fallback through M-Pesa transaction reference validation.
- Booking confirmation through WhatsApp, with SMS fallback.
- Nutrition plan questionnaires and personalized plan delivery.
- Blog and resource publishing.
- Admin operations for bookings, users, payments, content, and reports.
- Passwordless administrator login and phone-based account recovery.

---

## Core Value Proposition

Nutridigi helps users move from **nutrition interest** to **booked professional support** with minimal friction.

It is built around four business-critical outcomes:

1. **Lead conversion**  
   Visitors can quickly understand Nutridigi, view services, and book consultations.

2. **Paid appointment booking**  
   Users can select a doctor or nutrition professional, choose a time slot, and pay using M-Pesa.

3. **Reliable confirmation**  
   Bookings and payment receipts are sent through WhatsApp first, with SMS fallback.

4. **Operational control**  
   Staff can manage users, bookings, payments, content, and reporting from an admin panel.

---

## Main Features

### Public Website

- Landing page with hero section, platform summary, logo, calls to action, featured tips, testimonials, and quick booking access.
- About page with mission, vision, values, team information, certifications, and partnerships.
- Services page covering nutrition plans, digital wellness coaching, corporate wellness, and consultancy.
- Pricing packages such as Basic, Standard, and Premium.
- Contact page with contact form, WhatsApp button, email support, phone support, and optional office location.
- FAQ page with searchable and collapsible questions covering bookings, payments, nutrition, and plans.

### Consultancy Booking

- Doctor or nutritionist listing with profile, clinic, working hours, consultation charges, and availability.
- Doctor-specific appointment booking.
- Booking form capturing name, email, phone number, selected doctor, and service type.
- Time slot picker that only displays available hours for the selected doctor.
- Auto-generated booking number after successful payment.
- Booking confirmation containing doctor details, booked time, booking number, and invoice breakdown.
- Reschedule and cancel options using the booking number.
- Refund-policy handling for cancelled appointments.

### Payments

- M-Pesa payment option.
- STK Push or Paybill/Till payment display.
- Safaricom Daraja API payment confirmation.
- Manual fallback validation using M-Pesa transaction reference code.
- Fallback transaction reference window limited to 2 hours.
- Payment reconciliation in the admin panel.

### Notifications

- WhatsApp-first notification delivery.
- SMS fallback when WhatsApp is unavailable or delivery fails.
- Delivery confirmation logs for auditability.
- Notifications for booking confirmation, rescheduling, cancellation, and payment receipt.

### Nutrition Plans

- Interactive questionnaire collecting age, weight, goals, allergies, and lifestyle details.
- AI-generated or dietician-generated meal plans.
- Downloadable PDF plans or in-app plan viewing.
- Subscription option for ongoing nutrition plans.

### Blog & Resources

- Nutrition and wellness articles.
- Tips, guides, video tutorials, and webinars.
- Categories and search filters.
- Social sharing via WhatsApp, X, and Facebook.

### Admin Panel

- User management.
- Doctor and nutritionist management.
- Booking management.
- Payment reconciliation.
- Reschedule and cancellation management.
- Blog and resource content management.
- Reports and analytics covering sessions booked, revenue, and user growth.

---

## User Roles

### Guest User

A visitor who can browse marketing pages, read blog content, view services, access FAQs, and start a booking flow.

### Client / Patient

A user who can submit booking details, pay for consultancy, receive confirmation, reschedule or cancel a booking, complete nutrition questionnaires, and access nutrition plans.

### Doctor / Nutritionist

A service provider who has a profile, clinic or branch information, working hours, fees, and availability slots.

### Administrator

A staff user who manages platform operations, users, doctors, bookings, payments, reports, and content.

### Support / Operations Staff

A staff role for assisting with manual account recovery, booking issues, failed payment confirmations, and customer support.

---

## Application Modules

### 1. Landing / Home

Purpose: Create the first impression, explain the platform, and drive users toward booking or membership.

Recommended components:

- Hero section.
- Nutridigi overview.
- CTA buttons: `Book a Consultation`, `Join Now`, `Learn More`.
- Featured blog or nutrition tips.
- Testimonials carousel.
- Quick booking CTA.

### 2. About Us

Purpose: Build credibility and trust.

Recommended components:

- Mission.
- Vision.
- Values.
- Platform story.
- Team profiles.
- Certifications.
- Partnerships.

### 3. Services

Purpose: Clearly explain what Nutridigi offers.

Recommended service categories:

- Nutrition Plans.
- Digital Wellness Coaching.
- Corporate Wellness.
- Consultancy.

Recommended pricing tiers:

- Basic.
- Standard.
- Premium.

### 4. Consultancy Booking

Purpose: Allow users to select a doctor or nutrition professional, choose an available slot, pay, and receive confirmation.

Recommended components:

- Doctor list.
- Doctor profile cards.
- Clinic or branch details.
- Working hours.
- Consultation fees.
- Calendar/time slot picker.
- Booking form.
- M-Pesa payment section.
- Booking confirmation page.
- Reschedule/cancel form.

### 5. Nutrition Plans

Purpose: Provide personalized nutrition and wellness planning.

Recommended components:

- Questionnaire.
- Goal selection.
- Allergy and lifestyle inputs.
- Plan generation workflow.
- PDF download.
- In-app plan viewer.
- Subscription CTA.

### 6. Blog / Resources

Purpose: Educate users and support SEO.

Recommended components:

- Article index.
- Article detail page.
- Category filter.
- Search.
- Video/webinar embeds.
- Social sharing.

### 7. Admin Panel

Purpose: Manage platform operations.

Recommended components:

- Dashboard metrics.
- User table.
- Doctor table.
- Booking table.
- Payment reconciliation screen.
- Content management interface.
- Reports and analytics.

### 8. Contact

Purpose: Make support and inquiries easy.

Recommended components:

- Contact form.
- Direct WhatsApp button.
- Email support.
- Phone support.
- Office location.

### 9. FAQ

Purpose: Reduce repetitive customer support questions.

Recommended components:

- Collapsible Q&A.
- Search input.
- FAQ categories: bookings, payments, nutrition, plans.

### 10. Login / Admin Access

Purpose: Allow administrators to access the dashboard securely without relying on passwords.

Recommended components:

- Passwordless email link login.
- Phone-based account recovery.
- SMS OTP verification.
- Primary login email update.
- Manual recovery support route.

---

## Recommended Technology Stack

The recommended stack for Nutridigi is a modern Laravel-based SaaS architecture.

| Layer | Recommended Technology |
| --- | --- |
| Backend | Laravel / PHP |
| Frontend | Vue.js or React.js |
| Frontend Language | JavaScript ES6+ with TypeScript preferred |
| Styling | Tailwind CSS or Bootstrap 5 |
| Database | MySQL or PostgreSQL |
| Authentication | Laravel Sanctum or Laravel Passport |
| API Style | REST or GraphQL |
| Payments | Safaricom Daraja API / M-Pesa |
| Notifications | WhatsApp Business API and SMS Gateway |
| PDF Generation | Server-side PDF generation for nutrition plans and invoices |
| Hosting | VPS, managed Laravel hosting, or cloud platform |

### Frontend Direction

Use modern JavaScript, preferably TypeScript, for maintainability and scalability.

Avoid jQuery for this project because it is not suitable for a modern component-based SaaS app and creates long-term maintainability problems.

---

## System Architecture

A practical Nutridigi MVP architecture can be structured as follows:

```text
Client Browser
     |
     | HTTPS
     v
Frontend App: Vue.js / React.js / Blade + Inertia
     |
     | API Requests
     v
Laravel Backend API
     |
     |-- Authentication Service
     |-- Booking Service
     |-- Doctor Availability Service
     |-- Payment Service
     |-- Notification Service
     |-- Nutrition Plan Service
     |-- Content Management Service
     |-- Reporting Service
     |
     v
Database: MySQL / PostgreSQL
     |
     |-- Users
     |-- Doctors
     |-- Services
     |-- Bookings
     |-- Payments
     |-- Nutrition Questionnaires
     |-- Nutrition Plans
     |-- Blog Posts
     |-- Notification Logs
     |-- Audit Logs

External Services
     |
     |-- Safaricom Daraja API
     |-- WhatsApp Business API
     |-- SMS Gateway
     |-- Email Provider
```

---

## Key User Flows

### Booking Flow

```text
User opens Nutridigi
  -> views services
  -> selects consultancy booking
  -> selects doctor/nutritionist
  -> views available slots
  -> submits booking form
  -> initiates M-Pesa payment
  -> payment is confirmed
  -> booking number is generated
  -> confirmation is sent through WhatsApp or SMS
```

### Reschedule Flow

```text
User opens booking page
  -> enters booking number
  -> system validates booking and payment status
  -> user selects a new available slot with the same doctor
  -> booking is updated
  -> updated confirmation is sent through WhatsApp or SMS
```

### Cancellation Flow

```text
User opens booking page
  -> enters booking number
  -> system validates booking
  -> user requests cancellation
  -> refund policy is checked
  -> booking status is updated
  -> cancellation confirmation is sent through WhatsApp or SMS
```

### Nutrition Plan Flow

```text
User opens Nutrition Plans page
  -> completes questionnaire
  -> system stores health, goal, allergy, and lifestyle data
  -> AI or dietician generates plan
  -> user views plan in-app or downloads PDF
  -> user can subscribe for ongoing plans
```

---

## M-Pesa Payment Flow

Nutridigi should support both automatic and fallback payment confirmation.

### Automatic Confirmation

```text
User selects Pay with M-Pesa
  -> system initiates STK Push or displays Paybill/Till details
  -> user completes payment
  -> Daraja API confirms transaction
  -> payment record is marked as paid
  -> booking number is generated
  -> confirmation is sent to user
```

### Manual Fallback Confirmation

```text
Automatic confirmation fails
  -> user enters M-Pesa transaction reference code
  -> system checks that submission is within 2 hours
  -> system validates transaction reference
  -> payment is reconciled
  -> booking is confirmed
```

### Payment Record Requirements

Each payment record should store:

- Payment ID.
- Booking ID.
- User ID or guest contact details.
- Doctor fee.
- Nutridigi fee.
- Citrus Labs fee.
- Total amount.
- M-Pesa phone number.
- M-Pesa checkout request ID.
- M-Pesa receipt number.
- Transaction reference code.
- Payment status.
- Payment channel.
- Confirmation method: automatic or manual.
- Timestamp.

---

## Notification Flow

Nutridigi uses a WhatsApp-first communication flow with SMS fallback.

```text
Notification event is triggered
  -> system checks WhatsApp availability
  -> WhatsApp message is sent
  -> delivery status is logged
  -> if WhatsApp fails, SMS is sent
  -> SMS delivery status is logged
```

Notification types:

- Booking confirmation.
- Reschedule confirmation.
- Cancellation confirmation.
- Payment receipt.
- Account recovery OTP.
- Admin login link.

Every notification should be logged for audit, support, and troubleshooting.

---

## Authentication & Account Recovery

### Admin Passwordless Login

Administrators should authenticate through secure email links.

```text
Admin opens login page
  -> enters email address
  -> receives secure login link
  -> clicks link
  -> accesses dashboard
```

No password is required for the standard administrator login flow.

### Phone-Based Account Recovery

```text
Admin clicks Recover Account
  -> enters registered phone number
  -> receives SMS OTP
  -> enters OTP
  -> verifies identity
  -> sets new primary login email
```

### Manual Recovery

When both email and phone number are unavailable, the user should contact the Curis Platform Team or the designated support team for manual recovery.

---

## Suggested Database Model

The exact schema can evolve during development, but the MVP should include these core entities.

### users

Stores platform users, clients, administrators, and staff.

Suggested fields:

- `id`
- `name`
- `email`
- `phone`
- `role`
- `primary_login_email`
- `email_verified_at`
- `phone_verified_at`
- `created_at`
- `updated_at`

### doctors

Stores doctors, nutritionists, and consultants.

Suggested fields:

- `id`
- `name`
- `title`
- `bio`
- `clinic_name`
- `branch`
- `phone`
- `email`
- `consultation_fee`
- `profile_photo`
- `status`
- `created_at`
- `updated_at`

### doctor_schedules

Stores standard working hours and availability rules.

Suggested fields:

- `id`
- `doctor_id`
- `day_of_week`
- `start_time`
- `end_time`
- `slot_duration_minutes`
- `is_available`

### services

Stores bookable services and packages.

Suggested fields:

- `id`
- `name`
- `description`
- `category`
- `price`
- `duration_minutes`
- `is_active`

### bookings

Stores appointment bookings.

Suggested fields:

- `id`
- `booking_number`
- `user_id`
- `doctor_id`
- `service_id`
- `name`
- `email`
- `phone`
- `scheduled_at`
- `status`
- `payment_status`
- `cancelled_at`
- `rescheduled_from_booking_id`
- `created_at`
- `updated_at`

### payments

Stores M-Pesa payment records.

Suggested fields:

- `id`
- `booking_id`
- `amount`
- `doctor_fee`
- `nutridigi_fee`
- `citrus_labs_fee`
- `mpesa_phone`
- `checkout_request_id`
- `merchant_request_id`
- `mpesa_receipt_number`
- `transaction_reference_code`
- `status`
- `confirmation_method`
- `confirmed_at`
- `created_at`
- `updated_at`

### notification_logs

Stores WhatsApp, SMS, and email delivery attempts.

Suggested fields:

- `id`
- `recipient`
- `channel`
- `message_type`
- `payload`
- `status`
- `provider_response`
- `sent_at`
- `delivered_at`
- `failed_at`

### nutrition_questionnaires

Stores nutrition intake data.

Suggested fields:

- `id`
- `user_id`
- `age`
- `weight`
- `goals`
- `allergies`
- `lifestyle`
- `medical_notes`
- `created_at`
- `updated_at`

### nutrition_plans

Stores generated or dietician-authored plans.

Suggested fields:

- `id`
- `user_id`
- `questionnaire_id`
- `title`
- `content`
- `pdf_path`
- `status`
- `created_by`
- `created_at`
- `updated_at`

### posts

Stores blog and resource content.

Suggested fields:

- `id`
- `title`
- `slug`
- `excerpt`
- `content`
- `category_id`
- `author_id`
- `status`
- `published_at`
- `created_at`
- `updated_at`

### audit_logs

Stores sensitive admin and operational actions.

Suggested fields:

- `id`
- `actor_id`
- `action`
- `entity_type`
- `entity_id`
- `metadata`
- `ip_address`
- `user_agent`
- `created_at`

---

## Environment Variables

Create a `.env` file from `.env.example` and configure the values required by your local environment and third-party providers.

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

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database

MAIL_MAILER=smtp
MAIL_HOST=
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=no-reply@nutridigi.com
MAIL_FROM_NAME="Nutridigi"

MPESA_ENV=sandbox
MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_CALLBACK_URL=
MPESA_CONFIRMATION_URL=
MPESA_VALIDATION_URL=

WHATSAPP_BUSINESS_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_VERIFY_TOKEN=

SMS_PROVIDER=
SMS_API_KEY=
SMS_SENDER_ID=NUTRIDIGI

FRONTEND_URL=http://localhost:5173
```

Do not commit real `.env` values to GitHub.

---

## Local Development Setup

The commands below assume a Laravel backend with a modern frontend build pipeline.

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/nutridigi.git
cd nutridigi
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install JavaScript Dependencies

```bash
npm install
```

### 4. Create Environment File

```bash
cp .env.example .env
```

Update database, mail, M-Pesa, WhatsApp, and SMS values in `.env`.

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Run Migrations

```bash
php artisan migrate
```

### 7. Seed Initial Data

```bash
php artisan db:seed
```

Recommended seed data:

- Admin user.
- Sample doctors or nutritionists.
- Sample services.
- Sample FAQ entries.
- Sample blog categories.

### 8. Start Development Servers

```bash
php artisan serve
npm run dev
```

Application URLs commonly used in local development:

```text
Backend:  http://localhost:8000
Frontend: http://localhost:5173
```

---

## Testing Strategy

Nutridigi should not ship payment, booking, or recovery changes without tests.

### Recommended Test Coverage

- Booking creation.
- Doctor availability filtering.
- Prevention of double-booked time slots.
- M-Pesa payment callback handling.
- Manual transaction reference validation.
- Two-hour fallback validation window.
- WhatsApp-to-SMS fallback behavior.
- Booking number generation.
- Booking reschedule logic.
- Booking cancellation logic.
- Admin passwordless login.
- Phone-based account recovery.
- SMS OTP validation.
- Nutrition questionnaire submission.
- PDF generation.
- Admin authorization and role permissions.

### Laravel Test Commands

```bash
php artisan test
```

Frontend test command depends on the selected framework and tooling. Common examples:

```bash
npm run test
npm run lint
npm run typecheck
```

---

## Security Considerations

Nutridigi handles personal data, health-related information, payments, and authentication flows. Security must be treated as a core product requirement.

Recommended controls:

- Use HTTPS in all environments beyond local development.
- Do not store real API keys in Git.
- Validate all booking, payment, and account recovery inputs.
- Rate-limit login links, OTP requests, payment validation attempts, and contact forms.
- Expire passwordless login links quickly.
- Expire OTP codes quickly.
- Hash or encrypt sensitive tokens.
- Log payment callbacks and notification delivery statuses.
- Use role-based access control for admin operations.
- Protect admin routes with middleware.
- Validate M-Pesa callback signatures or provider authenticity where supported.
- Prevent double booking at the database transaction level.
- Keep audit logs for payment reconciliation, manual booking edits, cancellations, and admin account recovery.
- Minimize stored health data and only collect what is necessary for nutrition planning.

---

## Coding Principles

Development should follow a strict engineering discipline:

1. **Prove the problem**  
   Do not guess. Confirm the defect, missing behavior, or requirement gap with evidence.

2. **Perform root cause analysis**  
   Identify the actual source of the issue before changing code.

3. **Fix with precision**  
   Solve the root cause directly instead of patching symptoms.

4. **Test thoroughly**  
   Run relevant tests after each fix or feature change.

5. **Demonstrate resolution**  
   Show proof that the system now behaves correctly.

---

## Suggested Repository Structure

A Laravel + Vue/React implementation can use this structure:

```text
nutridigi/
├── app/
│   ├── Actions/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Models/
│   ├── Notifications/
│   ├── Policies/
│   └── Services/
│       ├── Booking/
│       ├── Mpesa/
│       ├── Notifications/
│       └── Nutrition/
├── bootstrap/
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── types/
│   └── views/
├── routes/
│   ├── api.php
│   ├── web.php
│   └── auth.php
├── storage/
├── tests/
│   ├── Feature/
│   └── Unit/
├── .env.example
├── composer.json
├── package.json
└── README.md
```

---

## Suggested API Endpoints

Exact route names can change during implementation, but the MVP should expose endpoints similar to these.

### Public

```text
GET    /api/services
GET    /api/doctors
GET    /api/doctors/{doctor}/availability
GET    /api/posts
GET    /api/posts/{slug}
GET    /api/faqs
POST   /api/contact
```

### Bookings

```text
POST   /api/bookings
GET    /api/bookings/{bookingNumber}
POST   /api/bookings/{bookingNumber}/reschedule
POST   /api/bookings/{bookingNumber}/cancel
```

### Payments

```text
POST   /api/payments/mpesa/stk-push
POST   /api/payments/mpesa/callback
POST   /api/payments/mpesa/manual-confirmation
```

### Nutrition Plans

```text
POST   /api/nutrition/questionnaires
GET    /api/nutrition/plans
GET    /api/nutrition/plans/{plan}
GET    /api/nutrition/plans/{plan}/download
```

### Admin

```text
POST   /api/admin/login-link
POST   /api/admin/recover-account
POST   /api/admin/verify-otp
GET    /api/admin/dashboard
GET    /api/admin/users
GET    /api/admin/bookings
GET    /api/admin/payments
GET    /api/admin/reports
```

---

## Roadmap

### MVP

- Landing page.
- About page.
- Services page.
- Consultancy booking page.
- Doctor selection.
- Doctor availability calendar.
- M-Pesa payment initiation and confirmation.
- Manual M-Pesa transaction reference fallback.
- Booking confirmation by WhatsApp or SMS.
- Reschedule and cancellation flow.
- Nutrition questionnaire.
- Basic nutrition plan output.
- Blog/resource pages.
- Contact page.
- FAQ page.
- Admin passwordless login.
- Admin dashboard.
- Booking, user, payment, and content management.

### Post-MVP

- Advanced subscription billing.
- Corporate wellness dashboards.
- Doctor self-service portal.
- Client accounts and booking history.
- AI-assisted meal plan recommendations.
- Dietician review workflow.
- More advanced reports and analytics.
- Multi-branch support.
- Automated refund processing.
- Mobile app or PWA.

---

## GitHub Push Checklist

Before pushing to GitHub:

- [ ] Confirm `.env` is listed in `.gitignore`.
- [ ] Commit `.env.example` with safe placeholder values only.
- [ ] Remove real API keys, tokens, credentials, and secrets.
- [ ] Add this README as `README.md` at the repository root.
- [ ] Run backend tests.
- [ ] Run frontend linting and type checks.
- [ ] Confirm migrations run from a clean database.
- [ ] Confirm seeders do not contain sensitive production data.
- [ ] Confirm project name, repository URL, and license are correct.
- [ ] Push to GitHub.

### Initial Git Commands

```bash
git init
git add .
git commit -m "Initial Nutridigi SaaS project setup"
git branch -M main
git remote add origin https://github.com/<your-username>/nutridigi.git
git push -u origin main
```

---

## License

No license has been specified yet.

Before publishing publicly, choose a license that matches the intended business model. For a private SaaS product, keeping the repository private and using proprietary licensing is usually the safest default.

---

## Project Status

Nutridigi is currently documented as a SaaS web app specification covering product pages, booking workflows, M-Pesa payments, notification flows, nutrition plans, admin operations, technical stack recommendations, and engineering principles.

Implementation details such as exact framework choice, package versions, deployment target, and production credentials should be finalized inside the repository before launch.
