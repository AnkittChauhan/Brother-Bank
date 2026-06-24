# 🏦 Brother Bank — Loan Management System

A full-stack loan management web application built for **Brother Bank** that allows users to apply for loans online and enables administrators to review, approve/reject, and manage all loan applications from a centralized dashboard.

> **ऋण प्रबंधन प्रणाली** — Bilingual (English + Hindi) interface for accessibility.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Screenshots & UI](#screenshots--ui)

---

## Overview

Brother Bank is a loan management system designed to digitize the loan application and approval process. Users sign in via Clerk authentication, fill out a detailed loan application form (with document and signature uploads), and submit it for admin review. Admins can then view all applications, approve or reject them, and edit financial details like interest and repayment amounts — all in real time.

**Live URL:** [https://brother-bank-sage.vercel.app](https://brother-bank-sage.vercel.app)

---

## Features

### 👤 User-Facing
- **Clerk Authentication** — Secure sign-in/sign-up via Clerk (Google, email, etc.)
- **Loan Application Form** — Multi-section form with personal details, loan amount, interest, document upload, and signature upload
- **Bilingual Terms & Conditions** — Toggle between English and Hindi
- **File Validation** — Client-side validation for file type (JPEG, PNG, WebP) and size (max 7 MB)
- **Due Amount Calculator** — Real-time calculation of due amount (Principal + Interest)
- **My Loans** — View all approved loans with financial breakdown (loan amount, interest, amount repaid, due amount)
- **Document Viewer** — In-app modal to view uploaded signature and document images
- **Success Confirmation** — Post-submission success screen with bilingual message

### 🛡️ Admin-Facing
- **Role-Based Access** — Admin panel is visible only to users with `role: "admin"` in Clerk's `publicMetadata`
- **Admin Dashboard** — View all loan applications with stats (total, pending, approved, rejected, total disbursed amount)
- **Filter by Status** — Filter applications by All / Pending / Approved / Rejected
- **Approve / Reject** — One-click approve or reject for pending applications
- **Edit Financials** — Inline editing of interest and amount repaid; due amount recalculates automatically
- **View Documents** — View uploaded signatures and document photos in a lightbox modal
- **Refresh Data** — Manual refresh button to re-fetch latest data

### ⚙️ Technical
- **Cloudinary Integration** — All uploaded images (documents & signatures) are stored on Cloudinary CDN
- **Multer Middleware** — In-memory file upload handling with type and size validation
- **MongoDB Atlas** — Cloud-hosted NoSQL database for loan records
- **Auto Due Calculation** — Mongoose `pre('validate')` hook auto-calculates `dueAmount = givingMoney + interest - amountRepaid`
- **CORS Configured** — Whitelisted origins for local dev and production
- **Error Handling** — Centralized Multer error handler and Mongoose validation error formatting
- **Toast Notifications** — Sonner-powered toast messages for all actions (success, error, warning)

---

## Tech Stack

### Frontend (Client)
| Technology | Purpose |
|---|---|
| **React 19** | UI library |
| **TypeScript** | Type safety |
| **Vite 7** | Build tool & dev server |
| **Tailwind CSS 4** | Utility-first styling |
| **shadcn/ui** (Radix Nova) | UI component library |
| **Clerk React** | Authentication |
| **React Router DOM 7** | Client-side routing |
| **Axios** | HTTP client |
| **Lucide React** | Icon library |
| **Sonner** | Toast notifications |

### Backend (Server)
| Technology | Purpose |
|---|---|
| **Node.js** | Runtime |
| **Express 4** | Web framework |
| **MongoDB + Mongoose 8** | Database & ODM |
| **Clerk Express** | Auth middleware |
| **Cloudinary** | Image storage (CDN) |
| **Multer** | Multipart file upload handling |
| **Streamifier** | Buffer-to-stream conversion for Cloudinary uploads |
| **dotenv** | Environment variable management |

---

## Project Structure

```
Brother-Bank/
├── Client/                          # Frontend (React + Vite + TypeScript)
│   ├── public/                      # Static assets
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/                  # shadcn/ui components (Button, Sonner, etc.)
│   │   │   ├── AdminDashboard.tsx   # Admin dashboard with loan management
│   │   │   ├── AdminPanel.tsx       # Admin entry card on login page
│   │   │   ├── LoanApplicationForm.tsx  # Multi-section loan form
│   │   │   ├── LoginPage.tsx        # Landing / auth page
│   │   │   ├── MyLoans.tsx          # User's approved loans view
│   │   │   └── Navbar.tsx           # Top navigation bar
│   │   ├── lib/
│   │   │   ├── imageUrl.ts          # Cloudinary / legacy image URL resolver
│   │   │   └── utils.ts            # Utility functions (cn helper)
│   │   ├── App.tsx                  # Routes & layout
│   │   ├── main.tsx                 # Entry point (ClerkProvider)
│   │   └── index.css                # Global styles
│   ├── components.json             # shadcn/ui configuration
│   ├── vercel.json                 # Vercel deployment config
│   ├── vite.config.ts              # Vite configuration
│   ├── tsconfig.json               # TypeScript config
│   └── package.json
│
├── Server/                          # Backend (Node.js + Express)
│   ├── config/
│   │   └── cloudinary.js           # Cloudinary SDK configuration
│   ├── controllers/
│   │   └── loanController.js       # Loan CRUD logic
│   ├── middleware/
│   │   ├── auth.js                 # Clerk middleware (initClerk, protect)
│   │   └── upload.js               # Multer config (memory storage, file filter)
│   ├── models/
│   │   └── Loan.js                 # Mongoose loan schema
│   ├── routes/
│   │   └── loans.js                # Express routes for /api/loans
│   ├── utils/
│   │   └── uploadToCloudinary.js   # Buffer → Cloudinary upload helper
│   ├── scripts/                    # Migration/backfill scripts
│   ├── server.js                   # Express app entry point
│   └── package.json
│
└── README.md
```

---

## How It Works

### 1. Authentication Flow
```
User visits app → Clerk SignIn modal → JWT issued → ClerkProvider wraps app
                                                    ↓
                                          Routes protected via <SignedIn> / <SignedOut>
```
- The app uses **Clerk** for authentication. The `ClerkProvider` wraps the entire app in `main.tsx`.
- Routes like `/apply`, `/admin`, and `/my-loans` are protected — unauthenticated users are redirected to sign in.
- Admin access is determined by `user.publicMetadata.role === "admin"` set in the Clerk dashboard.

### 2. Loan Application Flow
```
User fills form → Validates inputs → Uploads files (signature + document)
       ↓
POST /api/loans (multipart/form-data)
       ↓
Multer parses files (memory storage) → Files uploaded to Cloudinary (parallel)
       ↓
Cloudinary returns secure_url → Loan document saved in MongoDB
       ↓
dueAmount auto-calculated via pre('validate') hook: givingMoney + interest - amountRepaid
       ↓
Success response → User sees confirmation screen
```

**Form Fields:**
| Field | Type | Required | Description |
|---|---|---|---|
| `name` | String | ✅ | Full name of applicant |
| `fatherName` | String | ✅ | Father's name |
| `motherName` | String | ✅ | Mother's name |
| `dob` | Date | ✅ | Date of birth |
| `givingMoney` | Number | ✅ | Loan principal amount (₹) |
| `interest` | Number | ✅ | Interest amount (₹) |
| `signature` | File (Image) | ✅ | Signature image upload |
| `documentPhoto` | File (Image) | ✅ | Identity document photo |
| `termsAccepted` | Boolean | ✅ | Must be `true` |

### 3. Admin Workflow
```
Admin signs in → publicMetadata.role === "admin" → Admin Panel card shown
       ↓
Clicks "Enter Admin Dashboard" → localStorage flag set → /admin route
       ↓
GET /api/loans → Fetches all applications → Dashboard renders with stats
       ↓
Admin can:
  ├── Filter by status (All / Pending / Approved / Rejected)
  ├── Approve / Reject pending applications → PATCH /api/loans/:id/status
  ├── Edit financials (interest, amountRepaid) → PATCH /api/loans/:id/financials
  └── View uploaded documents & signatures in modal
```

### 4. My Loans (User View)
```
User clicks "My Loans" → GET /api/loans/my?userId=<clerkUserId>
       ↓
Only approved loans displayed → Shows financial breakdown per loan
       ↓
User can view their uploaded signature and document photos
```

### 5. File Upload Pipeline
```
Client selects file → Client-side validation (type + size ≤ 7MB)
       ↓
Sent as multipart/form-data → Multer (memory storage) → Buffer in memory
       ↓
uploadBufferToCloudinary() → streamifier converts buffer to readable stream
       ↓
Cloudinary upload_stream() → Returns secure_url → Stored in MongoDB
```

---

## API Endpoints

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/health` | Health check | ❌ |
| `POST` | `/loans` | Submit a new loan application (multipart) | ✅ Clerk |
| `GET` | `/loans` | Get all loan applications (admin) | ✅ Clerk |
| `GET` | `/loans/my?userId=<id>` | Get current user's loans | ✅ Clerk |
| `PATCH` | `/loans/:id/status` | Update loan status (`approved` / `rejected`) | ✅ Clerk |
| `PATCH` | `/loans/:id/financials` | Update interest and amountRepaid | ✅ Clerk |

### Request / Response Examples

#### `POST /api/loans` — Submit Loan Application
```
Content-Type: multipart/form-data

Fields: name, fatherName, motherName, dob, givingMoney, interest,
        termsAccepted, email, clerkUserId
Files:  documentPhoto (image), signature (image)
```

**Response (201):**
```json
{
  "success": true,
  "message": "Loan application submitted successfully",
  "loan": { ... },
  "uploadedImages": {
    "documentPhoto": "https://res.cloudinary.com/...",
    "signature": "https://res.cloudinary.com/..."
  }
}
```

#### `PATCH /api/loans/:id/status` — Approve/Reject
```json
{ "status": "approved" }
```

#### `PATCH /api/loans/:id/financials` — Update Financials
```json
{ "interest": 5000, "amountRepaid": 2000 }
```
> `dueAmount` is auto-recalculated: `givingMoney + interest - amountRepaid`

---

## Database Schema

### Loan Model (`Loan.js`)

| Field | Type | Required | Default | Validation |
|---|---|---|---|---|
| `name` | String | ✅ | — | Trimmed |
| `fatherName` | String | ✅ | — | Trimmed |
| `motherName` | String | ✅ | — | Trimmed |
| `dob` | Date | ✅ | — | — |
| `signature` | String | ✅ | — | Cloudinary URL |
| `givingMoney` | Number | ✅ | — | min: 1 |
| `interest` | Number | ✅ | — | min: 0 |
| `dueAmount` | Number | ✅ | Auto | min: 0, auto-calculated |
| `amountRepaid` | Number | ❌ | `0` | min: 0 |
| `documentPhoto` | String | ✅ | — | Cloudinary URL |
| `termsAccepted` | Boolean | ✅ | — | Must be `true` |
| `status` | String | ❌ | `pending` | Enum: `pending`, `approved`, `rejected` |
| `email` | String | ❌ | — | Trimmed |
| `clerkUserId` | String | ❌ | — | Clerk user ID |
| `createdAt` | Date | Auto | — | Mongoose timestamps |
| `updatedAt` | Date | Auto | — | Mongoose timestamps |

**Pre-validate Hook:**
```javascript
dueAmount = givingMoney + interest - amountRepaid
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18 or above)
- **npm** or **yarn**
- **MongoDB Atlas** account (or local MongoDB instance)
- **Clerk** account (for authentication)
- **Cloudinary** account (for image storage)

### 1. Clone the Repository
```bash
git clone https://github.com/AnkittChauhan/Brother-Bank.git
cd Brother-Bank
```

### 2. Setup the Server
```bash
cd Server
npm install
```

Create a `.env` file in the `Server/` directory:
```env
MONGODB_URI=your_mongodb_connection_string
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
PORT=5000
```

Start the server:
```bash
npm run dev
```
The server will run on `http://localhost:5000`.

### 3. Setup the Client
```bash
cd Client
npm install
```

Create a `.env` file in the `Client/` directory:
```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_URL=http://localhost:5000
```

Start the client:
```bash
npm run dev
```
The client will run on `http://localhost:5173`.

### 4. Configure Clerk Admin Role
To set up an admin user:
1. Go to the [Clerk Dashboard](https://dashboard.clerk.com/)
2. Navigate to **Users** → select the user you want to make admin
3. Scroll to **Public Metadata** and set:
   ```json
   { "role": "admin" }
   ```
4. Save — the user will now see the Admin Panel on the login page.

---

## Environment Variables

### Server (`Server/.env`)
| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `CLERK_PUBLISHABLE_KEY` | Clerk publishable API key |
| `CLERK_SECRET_KEY` | Clerk secret API key |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `PORT` | Server port (default: 5000) |

### Client (`Client/.env`)
| Variable | Description |
|---|---|
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key (must start with `pk_`) |
| `VITE_API_URL` | Backend API base URL |

> ⚠️ **Important:** Never commit `.env` files. Both directories have `.gitignore` entries to exclude them.

---

## Deployment

### Frontend — Vercel
The client is configured for Vercel deployment with `vercel.json`:
- Build command: `npm run build` (runs `tsc -b && vite build`)
- Output directory: `dist`
- SPA rewrites: All routes redirect to `index.html`

### Backend — Render / Railway / Any Node.js Host
Deploy the `Server/` directory with:
- **Build command:** `npm install`
- **Start command:** `npm start` (runs `node server.js`)
- Set all environment variables in the hosting platform's dashboard

### CORS Configuration
The server is configured to accept requests from:
- `http://localhost:5173` (local dev)
- `http://localhost:3000` (alternate local)
- `https://brother-bank-sage.vercel.app` (production)

Update the `cors` origin array in `server.js` if your deployment URL differs.

---

## Screenshots & UI

<img width="1470" height="836" alt="Screenshot 2026-06-24 at 11 07 58 PM" src="https://github.com/user-attachments/assets/d64dd566-e9b8-4058-9fde-00f4f1659ebe" />
<img width="1470" height="839" alt="Screenshot 2026-06-24 at 11 08 07 PM" src="https://github.com/user-attachments/assets/11931abb-9cdc-4c83-8671-579e87fdd725" />
<img width="1470" height="837" alt="Screenshot 2026-06-24 at 11 08 19 PM" src="https://github.com/user-attachments/assets/440af8f3-a04c-43f7-8cce-528d09cfda2e" />


### Pages Overview

| Page | Route | Description |
|---|---|---|
| **Login / Home** | `/` | Sign-in prompt + action buttons (Apply, My Loans) + Admin Panel (if admin) |
| **Loan Application** | `/apply` | Multi-section form with file uploads and bilingual T&C |
| **Admin Dashboard** | `/admin` | Stats cards, filterable loan list, approve/reject, edit financials |
| **My Loans** | `/my-loans` | User's approved loans with financial breakdown |

### UI Highlights
- 🎨 **Modern Design** — Glassmorphic cards, gradient buttons, soft shadows
- 📱 **Responsive** — Mobile-first design with responsive grids
- 🌐 **Bilingual** — English & Hindi labels throughout the application
- 🔔 **Toast Notifications** — Sonner-powered feedback for all actions
- 🖼️ **Image Lightbox** — Click to view uploaded documents in a modal overlay
- ✨ **Micro-animations** — Hover effects, button transitions, loading spinners

---

## Scripts

### Client
| Script | Command | Description |
|---|---|---|
| `dev` | `npm run dev` | Start Vite dev server |
| `build` | `npm run build` | TypeScript check + Vite production build |
| `lint` | `npm run lint` | Run ESLint |
| `preview` | `npm run preview` | Preview production build locally |

### Server
| Script | Command | Description |
|---|---|---|
| `dev` | `npm run dev` | Start server with `--watch` (auto-restart on changes) |
| `start` | `npm start` | Start server (production) |
| `backfill:amountRepaid` | `npm run backfill:amountRepaid` | Backfill migration for amountRepaid field |

---

## License

This project is for educational and personal use.

---

<p align="center">
  Built with ❤️ by <strong>Ankit Chauhan</strong>
</p>
