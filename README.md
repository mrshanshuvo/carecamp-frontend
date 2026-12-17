# CareCamp — Frontend

React 19 + Vite single-page application for the **CareCamp** Medical Camp Management System (MCMS), providing public camp discovery, Firebase authentication, role-based Organizer and Participant dashboards, and Stripe payment checkout.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Application Routes](#application-routes)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)

## Key Features

- **Camp Discovery & Public Pages**: Browse available medical camps, view camp details, read success stories, FAQs, blogs, and submit inquiries via EmailJS (`ContactUs`).
- **Authentication & Role-Based Routing**: Firebase Authentication paired with backend role resolution (`useUserRole`), `PrivateRoute`, `OrganizerRoute`, `ParticipantRoute`, and `PublicOnly` route guards.
- **Organizer Dashboard**: Create and manage medical camps (`AddCamp`, `ManageCamps`, `CampFormModal`), review participant registrations (`ManageRegistrations`), and inspect analytics charts (`OrganizerAnalytics`).
- **Participant Dashboard**: Manage registered camps, complete camp fee payments via Stripe Elements (`PaymentDialog`), submit camp feedback (`FeedbackModal`), view payment history, and track personal analytics.
- **Media Uploads & Notifications**: Image uploads via ImgBB (`VITE_IMGBB_API_KEY`), in-app notifications, and light/dark theme switching (`ThemeProvider`).

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Framework & Build** | React 19, Vite 7, React Router 7 |
| **Styling & UI** | Tailwind CSS 4, Material UI (`@mui/material`), Radix UI, Lucide React, Recharts |
| **Data & Forms** | TanStack React Query, Axios, React Hook Form |
| **Auth & Payments** | Firebase Auth (`firebase`), Stripe Elements (`@stripe/react-stripe-js`) |
| **Integrations** | ImgBB (image hosting), EmailJS (`@emailjs/browser`) |
| **Code Quality** | ESLint 9, Prettier, Husky, `lint-staged` |
| **Hosting** | Firebase Hosting (`firebase.json`, `.firebaserc`) |

## Application Routes

Defined in `src/routes/router.jsx`:

- **Public (`RootLayout`)**: `/`, `/available-camps`, `/success-stories`, `/about`, `/blog`, `/faqs`, `/docs`, `/pPolicy`, `/privacy`, `/terms`, `/contact`, `/camp-details/:campId`, `/feedback`
- **Auth (`PublicOnly` + `AuthLayout`)**: `/login`, `/register`
- **Organizer Dashboard (`/dashboard`, `OrganizerRoute`)**: `/dashboard/organizer-profile`, `/dashboard/organizer-analytics`, `/dashboard/add-camp`, `/dashboard/manage-camps`, `/dashboard/manage-registrations`, `/dashboard/manage-registered-camps`
- **Participant Dashboard (`/dashboard`, `ParticipantRoute`)**: `/dashboard/analytics`, `/dashboard/participant-profile`, `/dashboard/profile`, `/dashboard/registered-camps`, `/dashboard/payment-history`

## Prerequisites

- **Node.js** `20+`
- Running instance of [`carecamp-backend`](https://github.com/mrshanshuvo/carecamp-backend)

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/carecamp-frontend.git
cd carecamp-frontend
npm install
```

Create a `.env` file in the project root with the environment variables listed below, then start the development server:

```bash
npm run dev
```

## Environment Variables

(No `.env.example` file is currently committed; the following `VITE_*` variables are read in `src/`.)

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | Backend API base URL (defaults to `http://localhost:5000`) |
| `VITE_FIREBASE_API_KEY` | Firebase Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Firebase app ID |
| `VITE_STRIPE_PK` | Stripe publishable key |
| `VITE_IMGBB_API_KEY` | ImgBB API key for image uploads |
| `VITE_EMAILJS_SERVICE_ID` | EmailJS service ID for contact form |
| `VITE_EMAILJS_TEMPLATE_ID` | EmailJS template ID |
| `VITE_EMAILJS_PUBLIC_KEY` | EmailJS public key |

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `vite` | Start Vite development server |
| `build` | `vite build` | Build production bundle to `dist/` |
| `preview` | `vite preview` | Preview production build locally |
| `lint` | `eslint .` | Run ESLint |
| `lint:fix` | `eslint . --fix` | Auto-fix ESLint issues |
| `format` | `prettier --write .` | Format files with Prettier |
| `format:check` | `prettier --check .` | Check Prettier formatting |

## Deployment

Configured for Firebase Hosting (`firebase.json` serves `dist/` with SPA rewrites to `/index.html`). GitHub Actions (`.github/workflows/ci.yml`) runs `npm run build` on pushes and pull requests.
