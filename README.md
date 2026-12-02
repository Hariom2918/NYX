# 🌙 NYX — Event Ticketing Platform

**A modern event ticketing application featuring online payments, cryptographically signed QR tickets, automated ticket delivery, and QR-based entry verification.**

\<p align="center">   \<strong>Experience the night. Secure your spot. Enter with NYX.\</strong> \</p>

## 🌐 Live Demo

**Website:** [https://nyx-livid-pi.vercel.app/](https://nyx-livid-pi.vercel.app/)

**Repository:** [https://github.com/Hariom2918/NYX](https://github.com/Hariom2918/NYX)

---

## 📌 Overview

NYX is a modern event ticketing platform built around **NYX After Dark**, an exclusive music and art event experience.

The application demonstrates the complete digital ticketing workflow, from browsing an event and selecting ticket categories to making online payments, receiving QR-coded tickets, and verifying entry at the event venue.

The platform combines a responsive event landing page with payment processing, database integration, cryptographically signed QR codes, and a browser-based entry scanner.

## ✨ Key Features

### 🎟️ Event Discovery & Ticket Booking

- Modern and responsive event landing page.
- Event information, schedule, venue, and experience highlights.
- Multiple ticket categories: General Admission, VIP, and VVIP.
- Dynamic ticket selection and quantity management.
- Availability information based on ticket inventory.

### 💳 Online Payment Integration

- Razorpay payment gateway integration.
- Secure server-side order creation.
- Payment status updates through Razorpay webhooks.
- Booking confirmation interface.

### 🔐 QR-Based Digital Tickets

- Unique QR tokens generated for individual tickets.
- HMAC-SHA256 signatures for QR token verification.
- Random nonce generation to make ticket tokens unique.
- QR codes rendered as PNG images.
- Ticket information displayed on the confirmation page.

### 📧 Automated Ticket Notifications

- Email ticket delivery using Resend.
- QR code attachments in confirmation emails.
- WhatsApp ticket delivery using WhatsApp Cloud API.
- Optional notification integrations configured through environment variables.

### 📷 Event Entry Scanner

- Browser-based QR scanner using HTML5 QR Code.
- PIN-protected scanner access.
- Real-time QR verification.
- Automatic ticket status updates after successful scanning.
- Duplicate ticket detection.
- Scan activity logging.

## 🔄 Application Workflow

```text
       EVENT LANDING PAGE
               |
               v
       SELECT TICKET TYPE
       (General / VIP / VVIP)
               |
               v
        ENTER BUYER DETAILS
               |
               v
        RAZORPAY CHECKOUT
               |
               v
       PAYMENT WEBHOOK
               |
               v
      GENERATE UNIQUE QR
       + CREATE TICKETS
               |
         +-----+------+
         |            |
         v            v
      EMAIL        WHATSAPP
     DELIVERY      DELIVERY
         |            |
         +-----+------+
               |
               v
       EVENT ENTRY SCANNER
               |
               v
       VERIFY QR SIGNATURE
               |
               v
       CHECK TICKET STATUS
               |
          +----+----+
          |         |
          v         v
        VALID    INVALID /
          |      DUPLICATE
          v
       CHECK-IN
       COMPLETED
```

## 🛠️ Technology Stack

| Technology         | Purpose                          |
| ------------------ | -------------------------------- |
| Next.js 15         | Full-stack application framework |
| React 19           | User interface                   |
| TypeScript         | Type-safe development            |
| Tailwind CSS       | Responsive styling               |
| Framer Motion      | UI animations                    |
| Supabase           | PostgreSQL database              |
| Razorpay           | Online payment processing        |
| HMAC-SHA256        | QR token authentication          |
| HTML5 QR Code      | Browser-based QR scanning        |
| Resend             | Email notifications              |
| WhatsApp Cloud API | WhatsApp notifications           |
| Vercel Analytics   | Application analytics            |

## 🔐 Security Implementation

Security is an important part of the NYX ticketing workflow.

**1. QR Signature Verification**

Each QR token contains a ticket identifier, a randomly generated nonce, and an HMAC-SHA256 signature.

This allows the backend to detect modified or forged QR tokens.

**2. Payment Webhook Verification**

The Razorpay webhook uses HMAC-SHA256 signature verification before processing payment-captured events.

**3. Duplicate Check-in Prevention**

Tickets are transitioned from `issued` to `checked_in`. The scanner updates only tickets that are still in the issued state, helping prevent repeated entry.

**4. Environment-Based Configuration**

Sensitive integration credentials are configured through environment variables rather than being included in frontend code.

## 🗄️ Database Design

NYX uses Supabase PostgreSQL with the following primary tables:

| Table          | Responsibility                            |
| -------------- | ----------------------------------------- |
| `events`       | Event information                         |
| `ticket_types` | Ticket categories, pricing, and inventory |
| `orders`       | Buyer information and payment status      |
| `order_items`  | Selected tickets and quantities           |
| `tickets`      | Individual issued tickets and QR tokens   |
| `scan_logs`    | Entry verification activity               |

## 📂 Project Structure

```text
NYX/
│
├── app/
│   ├── page.tsx
│   ├── tickets/
│   ├── checkout/
│   ├── confirmation/
│   ├── scanner/
│   └── api/
│       ├── orders/
│       ├── scan/
│       ├── scanner/
│       └── webhooks/
│
├── components/
│   ├── landing-sections.tsx
│   ├── ticket-selection.tsx
│   ├── buyer-form.tsx
│   └── ui/
│
├── lib/
│   ├── qr.ts
│   ├── razorpay.ts
│   ├── notifications.ts
│   ├── email.ts
│   ├── whatsapp.ts
│   └── supabase/
│
├── public/
│
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql
│
├── .env.example
├── package.json
├── next.config.js
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Supabase account and project
- Razorpay account (test credentials for development)
- Optional Resend and WhatsApp Cloud API credentials

### 1. Clone the Repository

```bash
git clone https://github.com/Hariom2918/NYX.git
cd NYX
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create your local environment file:

```bash
cp .env.example .env.local
```

Configure the following variables:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Razorpay
NEXT_PUBLIC_RAZORPAY_KEY_ID=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

# QR Security
QR_HMAC_SECRET=

# Email
RESEND_API_KEY=
EMAIL_FROM=

# WhatsApp
WHATSAPP_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=

# Entry Scanner
SCANNER_PIN=
```

Generate a random QR signing secret:

```bash
openssl rand -hex 32
```

Use a strong, unique scanner PIN.

**Never commit `.env.local` or expose Supabase service-role keys, Razorpay secrets, or QR signing secrets.**

### 4. Set Up the Database

1. Create a Supabase project.
2. Open the Supabase SQL Editor.
3. Execute the SQL migration:

```text
supabase/migrations/001_initial_schema.sql
```

4. Verify that the tables and sample event data have been created.
5. Configure the Supabase credentials in `.env.local`.

### 5. Start the Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### 6. Access the Entry Scanner

Navigate to:

```text
http://localhost:3000/scanner
```

Enter the configured scanner PIN and allow camera access to scan tickets.

### 7. Build for Deployment

```bash
npm run build
npm start
```

The application can be deployed using Vercel with the required environment variables configured in the deployment settings.

Configure the Razorpay webhook to point to:

```text
https://YOUR_DOMAIN/api/webhooks/razorpay
```

Subscribe to the `payment.captured` event.

## 🧪 Testing the Application

A suggested end-to-end demonstration:

1. Open the NYX event landing page.
2. Navigate to the ticket selection page.
3. Select a ticket category.
4. Enter buyer information.
5. Complete a payment using Razorpay test credentials.
6. Verify ticket generation after the payment webhook is processed.
7. Check the confirmation page for generated QR tickets.
8. Open the entry scanner and scan a valid ticket.
9. Scan the same ticket again to observe duplicate detection.

## 🚧 Future Enhancements

- Dedicated event organizer dashboard.
- Multi-event management.
- Advanced ticket inventory management.
- Atomic ticket reservation and stock updates.
- Refund and cancellation workflows.
- Advanced analytics and sales reporting.
- Role-based access control for event staff.
- PDF ticket generation.
- Automated booking receipts and invoices.
- Improved fraud detection and audit monitoring.

## ⚠️ Project Status & Security Notes

NYX is a development and demonstration project. The current implementation should not be treated as production-ready payment infrastructure.

Before processing real payments, server-side ticket price and inventory validation, atomic inventory management, webhook reliability, and scanner authorization should be strengthened.

All external integrations require valid credentials and appropriate provider configuration.

## 👨‍💻 Author

**Hari Om Gupta**

B.Tech — Computer Science and Engineering

GitHub: [@Hariom2918](https://github.com/Hariom2918)

---

\<p align="center">
&#x20; \<strong>NYX — Experience Beyond the Ordinary.\</strong>
\</p>

⭐ If you find this project interesting, consider giving the repository a star!
