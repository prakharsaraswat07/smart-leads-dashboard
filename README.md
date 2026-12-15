# 🚀 Smart Leads Dashboard

A full-stack Lead Management System built collaboratively by a 4-member team using the MERN stack (MongoDB, Express, React, Node.js) and TypeScript.

---

## 👥 Team & Contributions

This project was designed, developed, and containerized jointly by four contributors, with each member owning a core layer of the application:

| Team Member | Role / Focus Area | Key Modules Owned |
|---|---|---|
| **Prakhar Saraswat** | Backend Architecture, Auth & Database | `config/db.ts`, `models/`, `authController.ts`, `middleware/auth.ts`, `seed.ts` |
| **Sujal Yadav** | Leads API, Security & Export | `leadController.ts`, `leadRoutes.ts`, `errorHandler.ts`, `utils/response.ts` |
| **Govind Mittal** | Frontend UI System & Lead Components | `components/ui/`, `components/leads/`, `Navbar.tsx`, `hooks/` |
| **Nikhil Niveriya** | State, API Integration, Docker & Deployment | `pages/`, `store/authStore.ts`, `services/`, `ProtectedRoute.tsx`, Docker & Vercel |

### Detailed Ownership

- **Prakhar Saraswat** — *Backend Architecture, Auth & Database*
  - Configured the Express + TypeScript server entry point (`backend/src/index.ts`) and MongoDB connection (`backend/src/config/db.ts`).
  - Designed `User` and `Lead` Mongoose schemas with compound indexes (`backend/src/models/`) and shared backend types (`backend/src/types/index.ts`).
  - Built JWT authentication, `bcryptjs` password hashing, and Role-Based Access Control (`Admin` / `Sales`) across `authController.ts`, `authRoutes.ts`, and `middleware/auth.ts`.
  - Created the database seed script (`backend/src/seed.ts`) to populate test accounts and 25 sample leads.

- **Sujal Yadav** — *Leads API, Security Middleware & CSV Export*
  - Developed full Lead CRUD endpoints (`leadController.ts`, `leadRoutes.ts`) with role-scoped visibility for `Admin` and `Sales` users.
  - Implemented combinable status/source filters, name/email search, latest/oldest sorting, and backend pagination (10 records per page with metadata).
  - Built the CSV export endpoint (`GET /api/leads/export/csv`) for downloading role-authorized lead records.
  - Added `express-validator` request validation, `express-rate-limit` rules, centralized error handling (`errorHandler.ts`), and response helpers (`utils/response.ts`).

- **Govind Mittal** — *Frontend UI System, Lead Components & UX*
  - Built the reusable Tailwind CSS UI component kit (`Badge`, `Button`, `Input`, `Modal`, `Select`, `Spinner`) and `Navbar`.
  - Developed interactive lead management components (`LeadTable`, `LeadForm`, `LeadFiltersBar`, `PaginationBar`).
  - Implemented custom React hooks (`useDebounce` for search input and `useDarkMode` for dark/light theme persistence).
  - Designed responsive layouts alongside consistent loading, empty, and error states.

- **Nikhil Niveriya** — *Frontend State, API Integration, Docker & Deployment*
  - Built `LoginPage`, `RegisterPage`, `DashboardPage`, React Router setup (`App.tsx`), and `ProtectedRoute` access guards.
  - Implemented Zustand global auth state (`store/authStore.ts`), frontend TypeScript types (`frontend/src/types/index.ts`), and `react-hot-toast` notifications.
  - Created the Axios client and service layer (`api.ts`, `authService.ts`, `leadService.ts`) for backend integration.
  - Configured multi-container orchestration and deployment (`docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `vercel.json` configs, and `.env.example` templates).

---

## 📁 Project Structure

```
smart-leads/
├── backend/          # Express + TypeScript API
│   ├── src/
│   │   ├── config/       # Database connection
│   │   ├── controllers/  # Route handlers (auth, leads)
│   │   ├── middleware/   # JWT auth, rate limiting, error handler
│   │   ├── models/       # Mongoose schemas (with indexes)
│   │   ├── routes/       # API route definitions + validation
│   │   ├── types/        # Shared TypeScript types/interfaces
│   │   ├── utils/        # Response helpers
│   │   └── index.ts      # Server entry point
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/         # React + TypeScript + Tailwind
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/     # ProtectedRoute
│   │   │   ├── layout/   # Navbar
│   │   │   ├── leads/    # LeadTable, LeadForm, LeadFiltersBar, PaginationBar
│   │   │   └── ui/       # Badge, Button, Input, Modal, Select, Spinner
│   │   ├── hooks/        # useDebounce, useDarkMode
│   │   ├── pages/        # LoginPage, RegisterPage, DashboardPage
│   │   ├── services/     # API call functions (api.ts, authService, leadService)
│   │   ├── store/        # Zustand global state (authStore)
│   │   └── types/        # Shared TypeScript types
│   └── package.json
│
└── docker-compose.yml
```

---

## ⚙️ Local Setup (Without Docker)

### Prerequisites
- Node.js v18+
- MongoDB running locally

### 1. Backend Setup
```bash
cd backend
npm install

# Create .env file
cp .env.example .env
```

Edit `.env` with your values:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/smart-leads
JWT_SECRET=your_strong_random_secret_here
JWT_EXPIRES_IN=7d
NODE_ENV=development
CLIENT_URL=http://localhost:3000
```

Generate a strong JWT secret:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Start the backend:
```bash
npm run dev
```

### 2. Frontend Setup
```bash
cd frontend
npm install

# (Optional) For production deployment
cp .env.example .env
# Set VITE_API_URL=https://your-backend-url.com/api
```

```bash
npm run dev
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

---

## 🌱 Seed Data (For Testing)

To populate the database with sample data:

```bash
cd backend
npm run seed
```

This creates:
- 👑 Admin account: `admin@smartleads.com` / `admin123`
- 👤 Sales account: `sales@smartleads.com` / `sales123`
- 📋 25 sample leads (various status/source combinations)

> **Note:** Seed will clear all existing users and leads before inserting fresh data.

---

## 🐳 Docker Setup

1. Create `backend/.env` from `backend/.env.example` and fill in your `JWT_SECRET`.
2. Run:

```bash
docker-compose up --build
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- MongoDB: localhost:27017

```bash
# Stop containers
docker-compose down

# Stop and delete all data volumes
docker-compose down -v
```

---

## 🔐 Roles & Permissions

| Action              | Admin | Sales         |
|---------------------|-------|---------------|
| View all leads      | ✅    | ❌ (own only) |
| Create lead         | ✅    | ✅            |
| Edit any lead       | ✅    | ❌ (own only) |
| Delete any lead     | ✅    | ❌ (own only) |
| Export CSV          | ✅    | ✅ (own only) |

> **Note:** New registrations default to `Sales` role. Admin accounts are created via seed script or directly in MongoDB — this is an intentional security decision (Principle of Least Privilege).

---

## 📡 API Documentation

**Base URL:** `http://localhost:5000/api`

All protected routes require:
```
Authorization: Bearer <token>
```

---

### Auth Routes

#### `POST /api/auth/register`
Register a new user (defaults to `sales` role).

**Request Body:**
```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Registration successful!",
  "data": {
    "token": "eyJhbGci...",
    "user": {
      "id": "...",
      "name": "Rahul Sharma",
      "email": "rahul@example.com",
      "role": "sales"
    }
  }
}
```

---

#### `POST /api/auth/login`

**Request Body:**
```json
{
  "email": "rahul@example.com",
  "password": "password123"
}
```

Response: same shape as register.

---

#### `GET /api/auth/me` 🔒
Returns currently logged-in user (no password field).

---

### Lead Routes (All Protected 🔒)

#### `GET /api/leads`
Get all leads with filters, search, sort, pagination.

| Param    | Type   | Example          | Description                  |
|----------|--------|------------------|------------------------------|
| `status` | string | `New`            | Filter by status             |
| `source` | string | `Website`        | Filter by source             |
| `search` | string | `rahul`          | Search by name or email      |
| `sort`   | string | `latest/oldest`  | Sort order                   |
| `page`   | number | `1`              | Page number                  |

> Limit is fixed at **10 records per page** as per requirement.

**Example:** `GET /api/leads?status=Qualified&source=Instagram&search=rahul&sort=latest&page=1`

**Response:**
```json
{
  "success": true,
  "message": "Leads fetched successfully.",
  "data": [...],
  "pagination": {
    "total": 25,
    "page": 1,
    "limit": 10,
    "totalPages": 3
  }
}
```

---

#### `POST /api/leads` 🔒
Create a new lead.

**Request Body:**
```json
{
  "name": "Priya Singh",
  "email": "priya@example.com",
  "source": "Instagram",
  "status": "New"
}
```

Valid `status`: `New | Contacted | Qualified | Lost`
Valid `source`: `Website | Instagram | Referral`

---

#### `GET /api/leads/:id` 🔒
Get a single lead by ID.

---

#### `PUT /api/leads/:id` 🔒
Update a lead. All fields optional.

**Request Body:**
```json
{
  "status": "Qualified"
}
```

---

#### `DELETE /api/leads/:id` 🔒
Delete a lead.

---

#### `GET /api/leads/export/csv` 🔒
Download all leads as a CSV file.

---

## 🛡️ Security Features

- **JWT Authentication** with 7-day expiry
- **bcrypt** password hashing (salt rounds: 10)
- **Rate Limiting**: 20 auth requests / 15 min, 200 API requests / 15 min per IP
- **CORS** restricted to `CLIENT_URL` env variable
- **Role-based access control** enforced on every route
- **Input validation** via `express-validator` on all routes
- **No secrets** in source code — all via `.env`
- **Principle of Least Privilege** — users get minimum required access

---

## 🛠️ Tech Stack

### Backend
- **Node.js** + **Express** + **TypeScript**
- **MongoDB** + **Mongoose** (with compound indexes for performance)
- **JWT** + **bcryptjs**
- **express-validator** + **express-rate-limit**

### Frontend
- **React 18** + **TypeScript** + **Tailwind CSS**
- **React Router v6** + **Zustand** + **Axios**
- **react-hot-toast** + **Vite**

---

## ✅ Features Checklist

- [x] JWT Authentication (Register / Login / Protected Routes)
- [x] Role-Based Access Control (Admin / Sales)
- [x] Full CRUD for Leads
- [x] Advanced Filtering (Status + Source + Search — all combinable)
- [x] Debounced Search
- [x] Sort (Latest / Oldest)
- [x] Backend Pagination (skip/limit, fixed 10/page, metadata in response)
- [x] CSV Export
- [x] Dark Mode (Bonus)
- [x] Responsive Design
- [x] Loading / Empty / Error States
- [x] Form Validation (frontend + backend)
- [x] Docker Setup
- [x] Rate Limiting
- [x] MongoDB Indexes for query performance
- [x] Seed Script for test data