# DX App Backend

Express.js backend for the DX app platform, built to power authentication, user management, wallet transactions, referrals, push notifications, and admin operations.

## Overview

This service provides the backend API for a digital finance / wallet application. It integrates with:

- Supabase for database storage and auth-related data access
- JWT-based authentication for protected endpoints
- Resend for email OTP delivery
- Twilio for SMS/voice client integration
- Expo push notifications for mobile app notifications
- Express-rate-limit for abuse protection

## Tech Stack

- Node.js
- Express.js
- Supabase JS SDK
- PostgreSQL via Supabase
- JWT
- bcryptjs
- Redis-like in-memory stores for OTP/session handling (runtime memory only)
- Resend
- Twilio
- Expo Server SDK

## Features

- User registration with OTP verification
- Login and protected user routes
- Password reset with email OTP
- Transaction password support
- Wallet-related transaction APIs:
  - deposit
  - exchange
  - withdraw
  - balance checks
- Referral code validation and referral tracking
- Notification APIs
- Admin routes for user and transaction management
- QR config and app config endpoints
- Export endpoints for admin data

## Project Structure

- `server.js` — app bootstrap and route mounting
- `routes/` — API route definitions
- `middleware/` — authentication middleware
- `helpers.js` — helper functions and business logic utilities
- `supabase.js` — Supabase client initialization
- `encryption.js` — AES encryption for sensitive fields
- `pushService.js` — Expo push notification sender
- `twilioClient.js` — Twilio client wrapper
- `app.json` — deployment config metadata

## Prerequisites

Before running the project, make sure you have:

- Node.js 18 or newer
- npm or yarn
- A Supabase project
- A Resend account and API key
- A Twilio account (if using SMS features)
- An Expo push token flow for mobile app notifications
- A JWT secret for token signing

## Installation

1. Clone the project
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root and add the required environment variables.

## Environment Variables

Add the following variables to your `.env` file:

```env
PORT=3000
JWT_SECRET=your_jwt_secret
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
RESEND_API_KEY=your_resend_api_key
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
ENCRYPTION_KEY=your_32_byte_hex_key
ADMIN_USER_ID=admin_user_id
```

Notes:

- `ENCRYPTION_KEY` should be a 64-character hex string for AES-256 encryption.
- `SUPABASE_SERVICE_KEY` is used because the app interacts with protected database operations directly.
- `JWT_SECRET` must be strong and kept secure.
- `ADMIN_USER_ID` is used for admin notifications and internal routing logic.

## Running the Server

Start the app with:

```bash
npm start
```

The app will run on:

- http://localhost:3000

## Available API Routes

### Public Routes

- `GET /`
- `GET /config`
- `GET /market-data`
- `POST /send-otp`
- `POST /verify-and-register`
- `POST /login`
- `POST /send-otp-reset`
- `POST /verify-otp-reset`
- `POST /reset-password`
- `POST /set-transaction-password`
- `POST /send-otp-existing`
- `POST /check-transaction-password`

### Authenticated User Routes

- `GET /user/:user_id`
- `GET /user-profile/:user_id`
- `GET /balances/:user_id`
- `GET /bonus/:user_id`
- `POST /save-push-token`
- `GET /orders/:user_id`
- `POST /bank-card`
- `GET /bank-cards/:user_id`
- `GET /bank-card-by-id/:card_id`
- `DELETE /bank-card/:card_id`
- `GET /bank-card/:user_id`
- `GET /notifications/:user_id`
- `POST /notifications/read-all/:user_id`
- `POST /notifications/read/:notif_id`
- `POST /deposit`
- `POST /exchange`
- `POST /verify-transaction`
- `POST /withdraw`
- `GET /withdrawals/:user_id`
- `POST /withdraw-bonus`
- `GET /team/:user_id`
- `GET /check-referral/:user_id`
- `POST /validate-referral-code`
- `POST /apply-referral`
- `GET /referral-info/:code`

### Admin Routes

Base path: `/admin`

- `POST /admin/login`
- `GET /admin/admin-password`
- `POST /admin/admin-password`
- `GET /admin/users`
- `GET /admin/user/:user_id`
- `POST /admin/update-status`
- `POST /admin/save-transaction-id`
- `GET /admin/app-config`
- `POST /admin/app-config`
- `POST /admin/upload-qr`
- `GET /admin/export/exchanges`
- `GET /admin/export/withdrawals`

## Security Notes

- Sensitive values like passwords and wallet data are encrypted before storage.
- JWT tokens are required for protected endpoints.
- Rate limiting is applied to OTP and login endpoints to reduce abuse.
- The app uses CORS configuration for trusted frontend origins.

## Deployment

This project is ready to be deployed to services like Railway, Render, Heroku, or a VPS. Ensure that:

- `PORT` is set by the hosting platform
- environment variables are configured in the deployment dashboard
- Supabase and other external services are accessible from the deployed runtime

## License

This project is licensed under the ISC License.

## Maintainer

The project is intended as a backend API for the DX application ecosystem. Update this section with your actual maintainer or team name if needed.
