# 🌍 Natours — Full-Stack Tour Booking Platform

Natours is a complete, production-style tour booking web application. The **backend** is a secure, feature-rich REST API built with **Node.js**, **Express**, **MongoDB**, and **Mongoose**, and the **frontend** is a modern, fully responsive client built with **Next.js 16**, **React 19**, **Redux Toolkit (RTK Query)**, and **Tailwind CSS v4**.

It supports Google OAuth alongside traditional email/password authentication, Stripe-powered bookings, an interactive Mapbox route map for every tour, a favorites & reviews system, an admin dashboard, and automated transactional emails — all wired together end-to-end.

---

## 📁 Repository Structure

This is a monorepo containing both halves of the application:

```text
natours/
├── backend/     # Node.js / Express / MongoDB REST API
└── frontend/    # Next.js / Tailwind CSS client
```

Each folder is self-contained with its own `package.json`, environment variables, and README section below.

---

## 🔑 Default Admin Credentials

After seeding the database, a default **admin** account is available for testing:

| Field    | Value              |
| :------- | :----------------- |
| Email    | `admin@natours.io` |
| Password | `test1234`         |


## 🧱 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express, MongoDB, Mongoose, Passport.js (Google OAuth), JWT, Multer, Sharp, Cloudinary, Nodemailer, Stripe, Mapbox |
| **Frontend** | Next.js 16 (App Router), React 19, Redux Toolkit / RTK Query, Tailwind CSS v4, Mapbox GL JS, Stripe.js |
| **Auth** | Access & Refresh JWTs in HTTP-only cookies, Google OAuth 2.0, silent token refresh |
| **Deployment** | Backend on Render · Frontend on Vercel |

---

## 🏗️ How the Pieces Fit Together

```
Browser
  │
  ├─ Next.js Frontend (Vercel)
  │     │
  │     ├─ /api/* requests are rewritten server-side to the backend,
  │     │  keeping the browser same-origin so HTTP-only cookies work
  │     │  without CORS friction
  │     │
  │     └─ RTK Query apiSlice handles caching, tag invalidation,
  │        and silent access-token refresh via a Mutex-guarded
  │        baseQuery
  │
  └─ Express Backend (Render)
        │
        ├─ JWT access/refresh cookies + Google OAuth (Passport.js)
        ├─ MongoDB via Mongoose (Tours, Users, Reviews, Bookings, Favorites)
        ├─ Stripe Checkout Sessions + webhooks
        ├─ Mapbox-ready geodata per tour
        └─ Cloudinary image storage via Multer + Sharp
```

---

## ✨ Key Features

### 🔐 Authentication & Authorization
- Double-token JWT auth — short-lived **Access Tokens** (15 min) and long-lived **Refresh Tokens** (30 days) in HTTP-only cookies.
- **Google OAuth** login/signup via Passport.js, with a secure token-exchange flow so cookies land correctly across the frontend/backend domains.
- Automatic **silent token refresh** on the frontend — a centralized RTK Query `baseQuery` with a `Mutex` lock refreshes expired access tokens transparently, with no user-facing interruption.
- Email confirmation on signup, and a secure forgot/reset password flow.
- **Role-based access control** (`user`, `guide`, `lead-guide`, `admin`) enforced on every protected endpoint on the backend, reflected in the UI (e.g. the admin sidebar only appears for admins).

### 🗺️ Tours & Maps
- Advanced querying: filtering, sorting, field limiting, and pagination out of the box.
- Geospatial API — find tours within a radius, or compute distances from a given point.
- Full tour detail page with an interactive **Mapbox GL JS** route map showing every stop.
- Aggregation-pipeline stats: monthly schedules, pricing, and difficulty/rating breakdowns.

### 💳 Bookings & Payments
- **Stripe Checkout Sessions** generated per tour/date, with webhooks confirming bookings automatically once payment succeeds.
- A personal **"My Tours"** page showing everything the user has booked and paid for.

### 💬 Reviews & Ratings
- Reviews are restricted to users who actually booked and completed the tour.
- Average ratings recalculate automatically on create/update/delete.
- Dedicated **"My Reviews"** page with edit/delete controls.

### ❤️ Favorites
- One-click toggle to save/unsave any tour, backed by a properly indexed MongoDB collection (unique compound index on user + tour, not a simple array).
- A dedicated **"My Favorites"** page.

### 🖼️ Media & Notifications
- Multi-image upload and on-the-fly resizing/compression (Multer + Sharp), stored on Cloudinary.
- Transactional emails (confirmation, welcome, password reset) via Nodemailer, using Mailtrap in development and SendGrid in production.

### 🛠️ Admin Dashboard
A role-protected panel for `admin` users covering:
- **Manage Tours** — full CRUD, including start dates, waypoints, and image uploads.
- **Manage Bookings** — view, filter, and sort every booking in the system.
- **Manage Reviews** — moderate reviews across all tours.
- **Manage Users** — view all registered users and account stats.

### 🛡️ Security & Performance (Backend)
- `helmet` for secure HTTP headers, `express-rate-limit` to throttle abusive requests, `express-mongo-sanitize` and `xss-clean` against NoSQL injection and XSS, `hpp` against parameter pollution, and gzip compression.
- `app.set('trust proxy', 1)` configured correctly for accurate client IPs behind Render's proxy.

---

## 🚀 Getting Started

The backend must be running before the frontend, since authentication and all data fetching depend on it.

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/) (local instance or Atlas cluster)

### 1) Backend setup

```bash
cd backend
npm install
```

Create a `config.env` file in `backend/`:

```env
PORT=3000
NODE_ENV=development

# Database
DATABASE=mongodb+srv://<username>:<password>@cluster.mongodb.net/dbname?retryWrites=true
DATABASE_PASSWORD=your_mongodb_password

# JWT & Security (secrets should be 32+ characters)
ACCESS_TOKEN_SECRET_KEY=your_access_token_secret_key
REFRESH_TOKEN_SECRET_KEY=your_refresh_token_secret_key
EXCHANGE_TOKEN_SECRET=your_exchange_token_secret_key
ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=30d
JWT_COOKIE_EXPIRES_IN=30
PASSWORD_RESET_EXPIRES=10
EMAIL_CONFIRMATION_EXPIRES=10

# Development email (e.g. Mailtrap)
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=587
EMAIL_USERNAME=your_mailtrap_username
EMAIL_PASSWORD=your_mailtrap_password
EMAIL_FROM=your_email@example.com

# Production email (e.g. SendGrid)
SENDGRID_USERNAME=apikey
SENDGRID_PASSWORD=your_sendgrid_password

# Stripe
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

# Mapbox
MAPBOX_TOKEN=your_mapbox_token

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# URLs
FRONTEND_URL=http://localhost:3001
BACKEND_URL=http://localhost:3000

# Google OAuth
CLIENT_ID=your_google_client_id
CLIENT_SECRET=your_google_client_secret
```

Seed the database with sample tours and reviews (this clears existing collections first):

```bash
node dev-data/data/import-dev-data.js --import
```

Run it:

```bash
npm run dev     # development
npm run prod    # production
```

### 2) Frontend setup

```bash
cd frontend
npm install
```

Create a `.env.local` file in `frontend/`:

```env
# Backend API URL (server-side only, used for the Next.js proxy rewrite)
API_BASE_URL=http://localhost:3000

# Mapbox public token for the tour route map
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_public_token

# Stripe publishable key (fallback use only)
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=your_stripe_publishable_key
```

Run it:

```bash
npm run dev
```

Open **http://localhost:3001** — the frontend proxies `/api/*` requests straight through to the backend, so the browser stays same-origin and cookies work without CORS issues.

---

## 🔑 Default Admin Credentials

After seeding the backend database, a default **admin** account is available for testing:

| Field    | Value              |
| :------- | :----------------- |
| Email    | `admin@natours.io` |
| Password | `test1234`         |

> [!CAUTION]
> Development/testing credentials only. **Never use them in production.**

---

## 🔌 API Reference (Backend)

### Authentication & Users — `/api/v1/users`

| Endpoint | Method | Description | Access |
| :--- | :--- | :--- | :--- |
| `/signup` | `POST` | Register a new user | Public |
| `/login` | `POST` | Log in and receive tokens | Public |
| `/logout` | `POST` | Clear session cookies | Public |
| `/refreshToken` | `POST` | Issue a new access token | Public |
| `/forgotPassword` | `POST` | Send a password reset token | Public |
| `/resetPassword/:resetToken` | `PATCH` | Reset password with a valid token | Public |
| `/confirmEmail/:confirmationToken` | `GET` | Confirm email & activate account | Public |
| `/auth/google` | `GET` | Start Google OAuth flow | Public |
| `/auth/google/callback` | `GET` | Google OAuth callback | Public |
| `/auth/exchange` | `POST` | Exchange a short-lived code for cookies | Public |
| `/me` | `GET` | Get the authenticated user's profile | Authenticated |
| `/updateMe` | `PATCH` | Update profile (incl. photo) | Authenticated |
| `/updateMyPassword` | `PATCH` | Change password | Authenticated |
| `/deleteMe` | `DELETE` | Deactivate account | Authenticated |
| `/stats` | `GET` | User statistics | Admin |
| `/` | `GET` | List all users | Admin |
| `/:id` | `GET / PATCH / DELETE` | CRUD for a specific user | Admin |

### Tours — `/api/v1/tours`

| Endpoint | Method | Description | Access |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | List tours (filter / sort / paginate) | Public |
| `/slug/:slug` | `GET` | Get a tour by slug | Public |
| `/top-5-cheap` | `GET` | Top 5 cheapest, highest-rated tours | Public |
| `/stats` | `GET` | Tour statistics | Public |
| `/tour-difficulty-stats` | `GET` | Stats grouped by difficulty | Public |
| `/tour-within/:distance/center/:latlng/unit/:unit` | `GET` | Tours within a radius | Public |
| `/distances/:latlng/unit/:unit` | `GET` | Distance to all tours from a point | Public |
| `/monthly-plan/:year` | `GET` | Monthly plan for a year | Admin, Lead-Guide, Guide |
| `/` | `POST` | Create a tour (with images) | Admin, Lead-Guide |
| `/:id` | `GET` | Get a tour by ID | Public |
| `/:id` | `PATCH` | Update a tour (with images) | Admin, Lead-Guide |
| `/:id` | `DELETE` | Delete a tour | Admin, Lead-Guide |
| `/:id` | `POST` | Add a new start date | Admin, Lead-Guide |

### Reviews — `/api/v1/reviews` (also nested under `/tours/:tourId/reviews`)

| Endpoint | Method | Description | Access |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | List all reviews | Authenticated |
| `/my-reviews` | `GET` | Reviews by the current user | Authenticated |
| `/stats` | `GET` | Review analytics | Admin |
| `/` | `POST` | Create a review (must have completed the tour) | User |
| `/:id` | `GET` | Get a review by ID | Authenticated |
| `/:id` | `PATCH` | Update a review | User, Admin |
| `/:id` | `DELETE` | Delete a review | User, Admin |

### Bookings — `/api/v1/bookings` (also nested under `/users/:userId/bookings`, `/tours/:tourId/bookings`)

| Endpoint | Method | Description | Access |
| :--- | :--- | :--- | :--- |
| `/checkout-session/:tourId/:dateId` | `GET` | Create a Stripe Checkout Session | Authenticated |
| `/my-tours` | `GET` | Tours booked by the current user | Authenticated |
| `/booking-stats` | `GET` | Booking & revenue analytics | Admin |
| `/` | `GET` | List all bookings | Admin |
| `/:id` | `GET / PATCH / DELETE` | CRUD for a specific booking | Admin |

### Favorites — `/api/v1/favorites`

| Endpoint | Method | Description | Access |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | List the user's favorite tours | Authenticated |
| `/:tourId` | `POST` | Toggle favorite status | Authenticated |

---

## 🖥️ Frontend Architecture Notes

- **State management**: a single RTK Query `apiSlice` with feature endpoints injected per domain (`authSlice`, `tourSlice`, `userSlice`, `bookingSlice`, `reviewSlice`, `favoriteSlice`) — each handling its own caching and tag-based cache invalidation.
- **Proxying**: `next.config.mjs` rewrites all `/api/:path*` requests to `API_BASE_URL`, so the browser always stays same-origin with the backend — no CORS configuration needed for cookies to work.
- **Route guards**: `AuthGate` hydrates auth state globally on load, `GuestGuard` keeps logged-in users off the login/signup pages, and `useAuthGuard` enforces role-based access inside admin/user-only pages.

---

## 📜 License

- **Backend**: ISC License
- **Frontend**: MIT License
