<div align="center">

# 🎬 IMOVIES

### YOUR SEAT AWAITS.

**A cinematic 3D movie ticket booking platform**

Discover movies, explore theatres, choose your seats, and book your next cinema experience — all in one place.

[![Open Render Preview](https://img.shields.io/badge/OPEN_RENDER_PREVIEW-CE263D?style=for-the-badge&logo=render&logoColor=white)](https://movieweb-preview-rupesh.onrender.com)
[![GitHub Repository](https://img.shields.io/badge/SOURCE_CODE-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rupesh-3296/movieweb)

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-202020?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Developed by TechLoki**

[About](#-about-the-project) · [Features](#-features) · [Architecture](#-architecture) · [Deployment](#-deployment) · [Installation](#-local-installation)

</div>

---

## 🍿 About the Project

**IMovies** is a full-stack MERN movie ticket booking application that brings the cinema experience to the web. It combines a scroll-driven 3D homepage with a practical booking system, helping moviegoers discover films, compare available showtimes, select preferred seats, and access digital tickets.

The project also provides an **Admin Studio** for managing movies, theatres, screens, shows, reservations, snack orders, and ticket verification.

### The problem

Traditional ticket booking can involve queues, scattered show information, uncertain seat availability, and manual theatre administration.

### Our solution

IMovies makes the process easier through a centralized movie catalog, interactive seat reservations, transparent fare calculation, digital tickets, and role-protected theatre management.

> **Preview notice:** The hosted application is a demonstration. Payments are simulated, the database is temporary, and data may reset when the service restarts. No real money is charged.

## ✨ Features

| Feature | What IMovies offers |
| :--- | :--- |
| 🎥 **Cinematic 3D experience** | Animated film reel, floating movie poster tunnel, theatre auditorium, and 3D ticket reveal. |
| 🔎 **Movie discovery** | Search movies and filter by language, genre, format, and release status. |
| 🗓️ **Showtime selection** | Browse by city, theatre, date, screen, and available showtime. |
| 💺 **Interactive seat map** | Choose Recliner, Gold, or Silver seats, explore the seat-view preview, and see the fare. |
| ⏳ **Timed seat locking** | Hold selected seats temporarily and prevent conflicting reservations. |
| 💳 **Demo checkout** | Complete a simulated payment; Razorpay test-mode integration is also supported when configured. |
| 🎟️ **Digital tickets** | View a signed QR pass and download a PDF ticket after booking confirmation. |
| 📜 **Booking history** | View previous bookings and cancel eligible reservations. |
| 🍿 **Snack ordering** | Pre-order concessions for a booking and receive a pickup QR pass. |
| ⭐ **Reviews** | View and submit movie ratings and reviews. |
| 🔐 **Admin Studio** | Manage movies, theatres, screens, shows, bookings, concessions, and ticket check-in. |

### Booking journey

```mermaid
flowchart LR
    A["Discover movies"] --> B["Select a show"]
    B --> C["Choose seats"]
    C --> D["Timed seat hold"]
    D --> E["Demo checkout"]
    E --> F["QR / PDF ticket"]
    F --> G["Booking history"]
```

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 18, Vite 6, React Router, HTML, CSS, JavaScript |
| Immersive UI | Three.js, React Three Fiber, React Three Drei, GSAP, Lenis |
| Backend | Node.js, Express.js 4, REST API |
| Database | MongoDB, Mongoose 8 |
| Authentication | JWT, bcryptjs, role-based authorization |
| Payments | Demo payment mode, optional Razorpay test integration |
| Digital tickets | QRCode, PDFKit, HMAC signatures |
| Validation & security | Zod, Helmet, CORS, express-rate-limit |
| Optional integrations | Cloudinary for posters, Nodemailer / SMTP for email |
| Deployment | Render, GitHub |

## 🏗️ Architecture

```mermaid
flowchart TB
    U["Moviegoer / Administrator"] --> C["React + Vite frontend"]
    C <-->|"HTTPS / REST API"| A["Node.js + Express"]
    A --> S["Controllers and business services"]
    S <-->|"Mongoose"| D[("MongoDB")]
    S --> P["Demo payment / Razorpay test"]
    S --> Q["Signed QR and PDF tickets"]
    S --> O["Optional Cloudinary / SMTP"]
```

The frontend handles the interface and navigation. The API manages authentication, authorization, authoritative pricing, seat reservations, payment verification, and persistent data operations.

### Project structure

```text
movieweb/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/      # Reusable UI and 3D scenes
│   │   ├── context/         # Authentication and notifications
│   │   ├── pages/           # User and admin screens
│   │   ├── services/        # API integration
│   │   ├── styles/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
├── server/
│   ├── src/
│   │   ├── config/          # Environment and database
│   │   ├── controllers/     # Request handling
│   │   ├── middleware/      # Authentication and validation
│   │   ├── models/          # Database schemas
│   │   ├── routes/          # REST endpoints
│   │   ├── seed/            # Demo data
│   │   ├── services/        # Booking, pricing and payment logic
│   │   ├── utils/
│   │   ├── app.js
│   │   └── index.js
│   ├── tests/
│   └── package.json
└── README.md
```

## 🚀 Deployment

<div align="center">

[![Visit IMovies](https://img.shields.io/badge/🎟️_EXPERIENCE_IMOVIES-Visit_Preview-D8A343?style=for-the-badge)](https://movieweb-preview-rupesh.onrender.com)

</div>

| Deployment detail | Configuration |
| :--- | :--- |
| Preview website | [movieweb-preview-rupesh.onrender.com](https://movieweb-preview-rupesh.onrender.com) |
| Hosting platform | Render Web Service |
| Repository | [Rupesh-3296/movieweb](https://github.com/Rupesh-3296/movieweb) |
| Branch | `main` |
| Runtime | Node.js |
| Plan | Free |
| Frontend | Vite production build |
| Backend | Express API and same-origin static hosting |
| Database | Temporary in-memory MongoDB |
| Checkout | Demo payment mode |
| Health endpoint | [/api/health](https://movieweb-preview-rupesh.onrender.com/api/health) |

Render is configured to build the React frontend and serve the compiled `client/dist` directory alongside the Express API. The service listens on Render's supplied `PORT`. The repository is connected to automatic deployment from the `main` branch.

**Configured build command**

```bash
npm --prefix server ci --include=dev && npm --prefix client ci --include=dev && npm --prefix client run build
```

**Preview runtime**

The Render start command uses a Node.js bootstrap that initializes the database, seeds demonstration data, mounts the Express API at `/api`, and serves the client build with a React Router fallback. This bootstrap is configured in Render; the repository's normal `npm start` runs the backend API only.

> The free preview may take time to wake up after inactivity. If it does not load, check the application health endpoint and Render deployment logs.

### Production considerations

For a production deployment, configure a persistent MongoDB instance through `MONGODB_URI`, a strong private `JWT_SECRET` and `TICKET_SIGN_SECRET`, a matching `CLIENT_URL`, HTTPS cookies, and appropriate payment credentials. Disable the development-only in-memory database and demo checkout. Configure real deployment secrets in the hosting environment, not in GitHub. Complete security, load and user acceptance testing before accepting real payments.

## ⚙️ Local Installation

### Prerequisites

- Node.js 18+ and npm (a current LTS version is recommended).
- Git.
- MongoDB locally or an Atlas URI **if you want persistent data**. The in-memory mode below requires no separately configured database but may download a MongoDB binary on first startup.

### 1. Clone the repository

```bash
git clone https://github.com/Rupesh-3296/movieweb.git
cd movieweb
```

The repository is private, so GitHub access is required.

### 2. Install dependencies

From the repository root:

```bash
npm --prefix server install
npm --prefix client install
```

### 3. Configure the backend

Create a file named `server/.env`. For local demo mode, use the following configuration:

```dotenv
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:5173
USE_MEMORY_DB=true
DEMO_PAYMENT_MODE=true
COOKIE_SECURE=false
JWT_SECRET=replace_with_a_long_random_secret
```

Generate a suitable local development secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Replace the placeholder secret with that generated value. The development API automatically seeds sample data when using the in-memory database.

For persistent MongoDB instead, change `USE_MEMORY_DB=false` and set `MONGODB_URI` to your database's connection string. Then run `npm --prefix server run seed` against an empty development database if you want sample data; never seed a production database without reviewing the seed script.

**Optional variables:** `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, and SMTP settings. Keep these private. The frontend defaults to `/api`, and the Vite development proxy forwards requests to port 5000.

### 4. Start the backend

In the first terminal:

```bash
npm --prefix server run dev
```

### 5. Start the frontend

In another terminal:

```bash
npm --prefix client run dev
```

| Local service | URL |
| :--- | :--- |
| Website | [http://localhost:5173](http://localhost:5173) |
| Backend API | [http://localhost:5000/api/health](http://localhost:5000/api/health) |

Create an account through the registration page to try the booking flow. Use test accounts only. Do not enter real payment credentials in demo mode.

## 🧪 Testing & Security

The repository includes automated tests for booking and admin workflows. Run the backend suite in a development environment with an isolated test database:

```bash
npm --prefix server test
```

The implementation includes unique seat-lock constraints, expiry handling, server-calculated pricing, signed payment verification, role-based access controls, and signed ticket QR verification. Test scenarios include concurrent seat holds, invalid payment signatures, cancelled tickets, duplicate check-ins, and overlapping shows.

Actual production reliability and end-to-end acceptance must be validated through testing; the hosted preview is not a production service.

## 👥 Team TechLoki

| Member | Role |
| :--- | :--- |
| Teja | Team Leader |
| Rupesh | Team Member |
| Vishnu | Team Member |
| Vishnu Reddy | Team Member |
| Abjiram | Team Member |

---

<div align="center">

**Built by TechLoki · IMovies**

*From movie discovery to the best seat in the house.*

[🎬 Explore the project](https://github.com/Rupesh-3296/movieweb) · [🍿 Open the deployment preview](https://movieweb-preview-rupesh.onrender.com)

</div>
