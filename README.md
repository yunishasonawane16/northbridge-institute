# Northbridge Institute of Engineering & Technology — Digital Campus Ecosystem (2026)

A production-oriented, full-stack university web platform, intelligent admissions system, student ERP, faculty portal, placement intelligence suite, interactive virtual campus explorer, AI institutional knowledge assistant, and enterprise administration CMS built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS v4**, **Framer Motion**, **Recharts**, and **Prisma ORM**.

> **Demonstration Notice**: All institutional branding, student records, tuition fees, applications, faculty profiles, and placement statistics represent realistic sample data seeded for showcase purposes.

---

## Architecture Overview

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript 5 |
| Styling & Motion | Tailwind CSS v4 (Swiss editorial tokens), Framer Motion, Lucide Icons |
| Charts | Recharts (multi-year placement trends, branch outcomes, ERP attendance, admissions funnel) |
| Database | Prisma ORM v6 — SQLite (`./prisma/dev.db`) for zero-config local execution; PostgreSQL-ready via `docker-compose.yml` |
| Auth & Security | `bcryptjs` password hashing (cost 12), `jose` HS256 signed HTTP-only JWT cookies, server-side RBAC in middleware + API routes + RSC pages, `zod` input validation, sliding-window rate limiter, CSV formula-injection guard, `AuditLog` persistence |
| File Uploads | MIME-allowlisted, size-bounded local storage outside `public/` served strictly via RBAC-protected `/api/files/[id]` |
| AI Assistant | Server-side `/api/ai/chat` grounded strictly in live approved DB records (`GEMINI_API_KEY` or `OPENAI_API_KEY`). Honestly reports setup state when unset instead of simulating AI responses. |

---

## Demonstration Portal Accounts

All accounts are seeded by `npm run db:seed`:

| Role | Email | Password | Portal Route |
| --- | --- | --- | --- |
| **Administrator** | `admin@northbridge-edu.example` | `Admin@2026!` | `/admin` |
| **Faculty** | `dr.elena.vance@northbridge-edu.example` | `Faculty@2026!` | `/portal/faculty` |
| **Student** | `aarav.sharma@student.northbridge-edu.example` | `Student@2026!` | `/portal/student` |

Sample public application tracker test record:
- Application No: `NIET-2026-1042`
- Email: `lukas.meyer@example.edu`

---

## Local Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```
2. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Generate a secure `AUTH_SECRET`:
   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
3. **Push database schema & seed sample data**:
   ```bash
   npx prisma generate
   npx prisma db push
   npm run db:seed
   ```
4. **Run locally**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.

### Production Build
```bash
npm run build
npm run start
```

---

## PostgreSQL Production Deployment

The Prisma schema models are compatible with PostgreSQL:

1. Start PostgreSQL (e.g., via Docker):
   ```bash
   docker compose up -d
   ```
2. In `prisma/schema.prisma`, switch `provider = "sqlite"` to `provider = "postgresql"`.
3. Update `DATABASE_URL` in `.env` to your PostgreSQL connection string:
   ```env
   DATABASE_URL="postgresql://northbridge:strong_password@localhost:5432/northbridge_db?schema=public"
   ```
4. Create and run migrations, then seed:
   ```bash
   npx prisma migrate dev --name init
   npm run db:seed
   ```

---

## External Integrations (Optional)

All optional integrations remain server-side and fail gracefully with explicit status messages when unconfigured:

- **AI Assistant**: Set `GEMINI_API_KEY` (default `gemini-2.5-flash`) or `OPENAI_API_KEY` (default `gpt-4o-mini`) in `.env`.
- **Google Maps**: Set `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` in `.env` for `/contact`.
- **Stripe Payments**: Set `STRIPE_SECRET_KEY` and `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`. When unset, student fee payments clearly label recorded entries as simulated demonstration transactions.
- **Email Notifications (Resend)**: Set `RESEND_API_KEY` and `EMAIL_FROM`.
- **Cloud Storage (S3 / R2)**: Configure `STORAGE_PROVIDER`, `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`.

---

## Major Modules & Routes

- **Public Website (20+ routes)**: `/`, `/about`, `/leadership`, `/vision-mission`, `/academics`, `/departments`, `/departments/[slug]`, `/research`, `/admissions`, `/scholarships`, `/placements`, `/campus-life`, `/virtual-campus`, `/infrastructure`, `/faculty`, `/achievements`, `/news-events`, `/examination`, `/alumni`, `/careers`, `/contact`, `/assistant`, `/sitemap.xml`, `/robots.txt`
- **Authentication**: `/login`
- **Student ERP Portal**: `/portal/student` (profile, attendance chart, subject-wise attendance, marks & grades, class timetable, exam timetable, assignments, study materials, fee invoices & demo receipts, placement applications, support requests, documents, notifications)
- **Faculty Portal**: `/portal/faculty` (assigned subjects, student roster, batch attendance marking, marks entry with auto GPA grading, assignment publishing, department notices)
- **Enterprise Admin Dashboard**: `/admin` (overview analytics, admission review & round management & CSV export, student/faculty CRUD, program seat availability, placement job postings, news/notices/events CMS, support tickets & contact inquiries, live website CMS blocks & system settings, immutable audit logs)

---

## Security Controls

- Password hashing with `bcryptjs` (salt rounds: 12)
- Signed HS256 HTTP-only JWT cookies (`SameSite=Lax`, `Secure` in production)
- Server-side `middleware.ts` + per-route `requireApiAuth()` RBAC checks
- Zod schema validation on every API payload
- In-memory sliding-window rate limiting on login, admissions submission, tracking, contact, and AI chat endpoints
- MIME-type and file-size validation on uploads saved outside `public/`
- Security response headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`)
- CSV formula-injection guarding in admissions exports
- Administrative and security action logging in `AuditLog`
