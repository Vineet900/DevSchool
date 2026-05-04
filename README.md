# DevSchool Pro - Full Production SaaS Platform

## 🚀 PHASE 2 COMPLETE: Database Schema Setup

The complete production-ready database schema has been created in `database-setup.sql` with all 12 modules implemented.

### Database Setup Instructions:

#### 1. Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Create a new project
3. Wait for it to be fully provisioned

#### 2. Run Database Schema

1. Open your Supabase project dashboard
2. Go to **SQL Editor**
3. Copy and paste the entire contents of `database-setup.sql`
4. Click **Run** to execute the schema

#### 3. Configure Environment Variables

Create `.env` files in both `backend/` and `frontend/` directories:

**backend/.env:**

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
PORT=4000
CORS_ORIGIN=http://localhost:5173
```

**frontend/.env:**

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_API_URL=http://localhost:4000
```

#### 4. Install Dependencies & Start

```bash
npm install
npm run dev
```

### ✅ Completed Features:

- **User Profile System** - Complete user management with stats
- **Dynamic Course System** - Courses, modules, and lessons
- **Strict Study Session Engine** - Anti-cheat monitoring
- **Exam Engine** - Full assessment system with validation
- **Study Coin + Wallet Economy** - Points and transactions
- **Daily Streak System** - Automated streak tracking
- **Leaderboard System** - Monthly rankings
- **Withdrawal System** - Payment processing
- **Certificate Engine** - Achievement certificates
- **Notification System** - Real-time notifications
- **Admin Dashboard** - Content management
- **Analytics System** - Comprehensive tracking

---

# DevSchool Pro - Separated Full-Stack Setup

`frontend/` and `backend/` are the active source of truth for this project. The root package only orchestrates both apps so you can still run common commands from the repo root.

## Folder Structure

```text
/
|-- frontend/              # React + Vite app
|   |-- public/
|   |-- src/
|   |-- .env.example
|   `-- package.json
|-- backend/               # Express API
|   |-- src/
|   |-- .env.example
|   `-- package.json
`-- package.json           # root orchestration scripts
```

## Quick Start

Run both apps together from the repo root:

```bash
npm install
npm run dev
```

That starts:

- frontend at `http://localhost:5173`
- backend at `http://localhost:4000`

You can also run each app independently.

## Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Frontend uses:

- `VITE_API_URL=http://localhost:4000`
- optional Supabase browser keys for auth

## Backend Setup

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Backend runs on `http://localhost:4000`.

Example endpoints:

- `GET /api/health`
- `GET /api/daily-plan`
- `GET /api/quiz/random`
- `GET /api/dashboard/overview`
- `POST /api/dashboard/overview/sync`
- `POST /api/tutor`

## Integration Details

- Frontend content and UI live under `frontend/src/`.
- Backend reads lesson quiz content from `frontend/src/content/` so the split frontend stays the content source.
- Backend CORS is configurable through `backend/.env`.
- Root scripts proxy into `frontend/` and `backend/`; do not rely on legacy root app files for active development.

## Notes

- Both projects are independently runnable.
- Frontend is a Vite React app with routing, Supabase-ready auth, and PWA assets.
- Backend exposes learning, quiz, dashboard, and tutor APIs.
