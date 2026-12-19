# Cinevo — Movie Ticket Booking Platform

**Live Demo:** [cinevo-ticket-booking-platform.vercel.app](https://cinevo-ticket-booking-platform.vercel.app/)

Cinevo is a full-stack cinema booking web platform featuring server-side movie search and pagination, showtime scheduling, an interactive seat reservation grid, user authentication, and admin management.

---

## Screenshots

![Cinevo Home & Movie Catalogue](./assets/screenshots/home-catalogue.png)

---

## Overview & Problem Statement

Cinema booking platforms must coordinate movie discovery, venue/screen schedules, and concurrent seat selection without double-booking or inconsistent pricing. Cinevo models this end-to-end with a RESTful Express 5 backend, PostgreSQL schema managed via Drizzle ORM migrations, Zod input validation, and an interactive React 19 client.

---

## Architecture Overview

```mermaid
flowchart LR
  Client["React 19 + Vite 8 + Tailwind 4"] -->|"REST JSON + JWT"| API["Express 5 API (:5000)"]
  API -->|"Zod Validation & Auth"| Modules["Controllers & Services (Movies, Cinemas, Screens, Showtimes, Bookings)"]
  Modules -->|"Drizzle ORM (node-postgres)"| PG[("PostgreSQL 17 (Docker Compose)")]
```

---

## Technology Stack

- **Backend**: Node.js (ES Modules), Express 5 (`5.3.0`), Drizzle ORM, `pg` (node-postgres), Zod, JWT (`jsonwebtoken`), Helmet, Node Test Runner (`node --test`).
- **Frontend**: React 19, Vite 8, Tailwind CSS 4, ESLint 10, Vanilla CSS design tokens.
- **Database & Infrastructure**: PostgreSQL 17 via Docker & Docker Compose, Drizzle Kit for schema migrations.

---

## Prerequisites

- **Node.js**: v20.0.0 or higher (required for native `node --test` runner and ESM support).
- **npm**: v10.0.0 or higher.
- **Docker & Docker Compose**: Docker Desktop or Docker Engine with Compose V2.

---

## Project Structure

```text
cinevo/
├── docker-compose.yml       # PostgreSQL 17 container configuration
├── .env.example             # Root environment template for Docker Compose
├── backend/
│   ├── .env.example         # Backend environment template
│   ├── drizzle/             # Drizzle Kit migration files
│   ├── drizzle.config.js    # Drizzle ORM migration configuration
│   ├── package.json         # Backend scripts and dependencies
│   ├── scripts/
│   │   ├── seed-movies.js   # 16-movie catalogue seeder
│   │   └── seed-all.js      # Complete platform seeder (users, venues, screens, seats, showtimes)
│   ├── src/
│   │   ├── app.js           # Express app & domain router mounts
│   │   ├── server.js        # Server bootstrap & DB health verification
│   │   ├── core/            # System-wide infrastructure (config, db, middleware, utils)
│   │   └── modules/         # Domain Feature Modules (Vertical Slices)
│   │       ├── auth/        # Authentication, JWT, and user management
│   │       ├── movies/      # Movie catalogue & search
│   │       ├── cinemas/     # Venues & cinema locations
│   │       ├── screens/     # Screens & seat layout generator
│   │       ├── showtimes/   # Screenings & concurrency overlap locking
│   │       └── bookings/    # Concurrency-safe reservations & cancellations
│   └── tests/               # Backend unit and concurrency test suites
└── frontend/
    ├── package.json         # Frontend scripts and dependencies
    ├── src/
    │   ├── App.jsx          # Clean root shell with AuthProvider and AppRouter
    │   ├── App.css          # Design tokens and responsive styles
    │   ├── index.css        # Tailwind CSS 4 theme tokens
    │   ├── core/            # Foundational router, configs, and formatters
    │   ├── shared/          # Reusable UI primitives (Navbar, Footer, Modal, Toast)
    │   └── modules/         # Feature Modules (Vertical Slices)
    │       ├── auth/        # Auth context, localStorage persistence, forms & guards
    │       ├── movies/      # Movie catalogue, hero carousel, filters, cards
    │       ├── showtimes/   # Date tabs, cinema groups, showtime pills
    │       ├── booking/     # Interactive 220-seat matrix & ticket pass receipt
    │       ├── user-bookings/ # Reservation history & cancellation
    │       └── admin/       # Management portal for movies, venues, screens, schedules
    └── tests/               # Frontend unit test suites
```

---

## Setup & Getting Started

### 1. Clone & Install Dependencies

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Return to root directory
cd ..
```

### 2. Environment Configuration

Create the environment files from the provided templates:

#### Root Environment (Docker Compose)
Copy `.env.example` to `.env` in the project root:
```bash
cp .env.example .env
```
Set a secure PostgreSQL password:
```env
POSTGRES_PASSWORD=your_secure_postgres_password_here
```

#### Backend Environment
Copy `backend/.env.example` to `backend/.env`:
```bash
cp backend/.env.example backend/.env
```
Configure backend settings:
```env
PORT=5000
DATABASE_URL=postgresql://cinevo_user:<POSTGRES_PASSWORD>@localhost:5432/cinevo
JWT_SECRET=your_jwt_secret_key_minimum_32_characters_long
JWT_EXPIRES_IN=1d
```

| Variable | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `PORT` | No | `5000` | Port for Express HTTP server |
| `DATABASE_URL` | **Yes** | — | PostgreSQL connection string. Replace `<POSTGRES_PASSWORD>` with the password configured in root `.env`. If your password contains reserved URL characters (e.g. `@`, `:`, `/`, `?`, `#`, `%`), percent-encode them to ensure valid connection string parsing. |
| `JWT_SECRET` | **Yes** | — | Secret string for signing auth tokens (minimum 32 chars) |
| `JWT_EXPIRES_IN` | No | `1d` | Token expiration duration (e.g. `1d`, `7d`, `2h`) |

*Note: The frontend currently connects to `http://localhost:5000/api` directly via `frontend/src/lib/api.js` and does not require an additional `.env` file.*

---

### 3. Start Database Services

Start the PostgreSQL 17 container:
```bash
docker compose up -d
```
Verify the container is healthy:
```bash
docker compose ps
```

---

### 4. Apply Database Migrations

Run Drizzle schema migrations to initialize tables, enum types, and check constraints:
```bash
cd backend
npm run db:migrate
```

---

### 5. Seed Complete Platform (Movies, Venues, Screens, Showtimes, & Users)

Populate the database with a full development dataset including 16 movies, 2 luxury cinemas, 4 screens with seat matrices, upcoming screenings (today & tomorrow), an admin user, and a test member:
```bash
cd backend
npm run db:seed:all
```

**Default Test Credentials:**
- **Concierge Admin**: `admin@cinevo.luxury` / `Admin@12345`
- **Club Member**: `member@cinevo.luxury` / `Member@12345`

*(Alternatively, run `npm run db:seed` to seed movies only).*

---

### 6. Start Development Servers

Open two separate terminals to run the backend and frontend:

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# Starts backend server at http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
# Starts Vite dev server at http://localhost:5173
```

Navigate to `http://localhost:5173` in your browser.

---

## Running Automated Tests & Code Quality

### Backend Unit Tests
Executes unit tests for SQL wildcard escaping, PostgreSQL integer boundary validation, JWT configuration, and login error handling:
```bash
cd backend
npm run test:unit
```

### Frontend Unit Tests
Executes frontend unit tests for query string construction, API error handling, and pagination boundary transitions:
```bash
cd frontend
npm test
```

### Frontend Linting
Runs ESLint across frontend JavaScript and JSX files:
```bash
cd frontend
npm run lint
```

### Frontend Production Build
Validates bundling and asset production:
```bash
cd frontend
npm run build
```

*Note on Concurrency Tests: `npm run test:concurrency` in `backend/` tests race conditions on showtime bookings. It executes multiple parallel booking attempts against the configured database and should only be run against disposable test databases.*

---

## Key Features

1. **Movie Catalogue**:
   - Server-side title search with LIKE/ILIKE wildcard escaping (`%`, `_`, `\`).
   - Server-side pagination with bounded limits (`limit <= 50`).
   - Client-side debounced search input (300ms) with instant filter clearing.
   - Dynamic language filter dropdown populated from active catalogue records.
   - Poster fallbacks for movies with missing or failed poster URLs.
2. **Movie Details & Showtimes**:
   - Deep-linking via hash routes (`#movie/:id`).
   - Duration formatting (`2h 25m`), formatted release dates, and full descriptions.
   - Showtimes list with cinema name, screen, date/time, and ticket price in INR (`₹250.00`).
   - Dedicated empty state when a movie has no scheduled screenings.
3. **Interactive Seat Selection Grid**:
   - Visual 220-seat layout with screen orientation banner and availability legend.
   - Real-time pricing calculation based on selected seat count ($N \times \text{ticketPrice}$).
   - Strict booking cap: Enforces a maximum limit of 12 seats (`MAX_BOOKING_SEATS = 12`) with automatic button disabling when the limit is reached.
4. **Authentication & Booking Guard**:
   - Unauthenticated users cannot dispatch booking requests; the primary button prompts *"Continue to Booking"*.
   - Inline authentication form allows logging in or registering without losing selected seats.

---

## Known Limitations

- **Booking Creation Verification**: During the Phase 3 read-only verification audits, runtime booking submission was intentionally omitted to prevent modifying test accounts or writing unverified records to the development database.
- **Frontend API Base URL**: `frontend/src/lib/api.js` points to `http://localhost:5000/api`. In containerized or reverse-proxy production deployments, this should be made configurable via Vite environment variables (`import.meta.env.VITE_API_URL`).

---

## Author

**Nimit Jain** — Full-Stack AI Engineer | Software Developer  
[Portfolio](https://nimitjain-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nimit-jain11/) · [GitHub](https://github.com/jnimit11)
