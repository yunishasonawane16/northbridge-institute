# 🏛️ Northbridge Institute of Engineering & Technology

### Digital Campus Ecosystem | 2026

\<p align="center">
&#x20; A Modern, Intelligent & Full-Stack University Management Platform
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Next.js-15-black?logo=next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)" />
&#x20; \<img src="[https://img.shields.io/badge/React-19-61DAFB?logo=react](https://img.shields.io/badge/React-19-61DAFB?logo=react)" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)" />
&#x20; \<img src="[https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss)" />
&#x20; \<img src="[https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma)" />
\</p>

---

## 📌 Project Overview

**Northbridge Institute of Engineering & Technology** is a comprehensive digital campus ecosystem designed to modernize university operations through a centralized, intelligent, and responsive web platform.

The platform integrates institutional management, student services, faculty operations, admissions, placement analytics, and administrative workflows into one unified digital environment.

Built with modern full-stack technologies, the system focuses on usability, security, scalability, and efficient data management.

> **Demonstration Notice:** This project uses fictional institutional branding and realistic sample data for demonstration purposes. Student records, faculty profiles, financial information, and placement statistics are not real institutional records.

---

## ✨ Key Features

### 🌐 1. Institutional Website

- Modern and responsive homepage.
- About the institution and leadership.
- Academic programs and departments.
- Admissions and scholarship information.
- Research and campus infrastructure.
- News, events, achievements, and alumni.
- Interactive virtual campus explorer.
- Contact and institutional information.

### 🎓 2. Student ERP Portal

- Student profile management.
- Attendance tracking and analytics.
- Subject-wise attendance records.
- Marks, grades, and academic performance.
- Class and examination timetables.
- Assignment and study material management.
- Fee invoices and demonstration receipts.
- Placement applications and support requests.
- Document and notification management.

### 👨‍🏫 3. Faculty Portal

- Faculty dashboard.
- Assigned subjects and student records.
- Batch-wise attendance management.
- Marks entry and automatic GPA grading.
- Assignment publishing.
- Department notices and announcements.

### 🛡️ 4. Administration Dashboard

- Centralized administrative dashboard.
- Admission application management.
- Student and faculty management.
- Academic program and seat management.
- Placement job posting management.
- News, notices, and event management.
- Website content management system.
- Support ticket management.
- System settings and audit logs.
- Admission data export through CSV.

### 🤖 5. AI Institutional Assistant

- AI-powered institutional information assistant.
- Database-grounded responses using approved records.
- Optional Gemini and OpenAI integration.
- Explicit configuration status when AI services are unavailable.

### 📊 6. Placement & Analytics

- Multi-year placement trend visualization.
- Department-wise placement insights.
- Admission funnel analytics.
- Attendance and academic performance charts.
- Interactive data visualization using Recharts.

---

## 🧰 Technology Stack

| Category             | Technologies              |
| -------------------- | ------------------------- |
| Frontend Framework   | Next.js 15, React 19      |
| Programming Language | TypeScript 5              |
| Styling              | Tailwind CSS v4           |
| Animations           | Framer Motion             |
| Icons                | Lucide React              |
| Data Visualization   | Recharts                  |
| ORM                  | Prisma ORM v6             |
| Database             | SQLite / PostgreSQL-ready |
| Authentication       | JWT, JOSE, bcryptjs       |
| Validation           | Zod                       |
| AI Integration       | Google Gemini / OpenAI    |
| Deployment Support   | Docker, PostgreSQL        |

---

## 🏗️ System Architecture

The application follows a modern full-stack architecture:

```text
          USER / ADMIN / FACULTY
                    |
                    ▼
          NEXT.JS APPLICATION
                    |
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
     FRONTEND UI         API ROUTES
          │                   │
          │              AUTHENTICATION
          │                   │
          │              RBAC SECURITY
          │                   │
          └─────────┬─────────┘
                    |
                    ▼
               PRISMA ORM
                    |
                    ▼
             DATABASE LAYER
              SQLite / PostgreSQL
                    |
          ┌─────────┴──────────┐
          ▼                    ▼
     DATA ANALYTICS       EXTERNAL APIs
                          AI / EMAIL /
                          PAYMENTS
```

---

## 🔐 Security Implementation

Security is an important part of this platform.

- Password hashing using bcryptjs.
- Secure HTTP-only JWT authentication cookies.
- Role-Based Access Control (RBAC).
- Server-side authentication verification.
- Zod-based API input validation.
- Sliding-window rate limiting.
- File upload MIME-type and size validation.
- Security response headers.
- CSV formula-injection protection.
- Administrative activity audit logging.

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yunishasonawane16/northbridge-institute.git
```

### Step 2: Open Project Directory

```bash
cd northbridge-institute
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

```bash
cp .env.example .env
```

Add your required environment variables to `.env`.

### Step 5: Initialize Database

```bash
npx prisma generate
npx prisma db push
npm run db:seed
```

### Step 6: Run Development Server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Production Build

```bash
npm run build
npm run start
```

---

## 🔌 Optional Integrations

The platform supports optional external integrations:

| Integration   | Environment Variable              |
| ------------- | --------------------------------- |
| Google Gemini | `GEMINI_API_KEY`                  |
| OpenAI        | `OPENAI_API_KEY`                  |
| Google Maps   | `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` |
| Stripe        | `STRIPE_SECRET_KEY`               |
| Resend Email  | `RESEND_API_KEY`                  |
| Cloud Storage | S3 / R2 Configuration             |

These integrations require valid credentials and configuration before use.

---

## 📂 Main Application Routes

| Module          | Route             |
| --------------- | ----------------- |
| Public Website  | `/`               |
| Admissions      | `/admissions`     |
| Academics       | `/academics`      |
| Departments     | `/departments`    |
| Placements      | `/placements`     |
| Virtual Campus  | `/virtual-campus` |
| AI Assistant    | `/assistant`      |
| Login           | `/login`          |
| Student Portal  | `/portal/student` |
| Faculty Portal  | `/portal/faculty` |
| Admin Dashboard | `/admin`          |

---

## 🚀 Future Enhancements

- Mobile application integration.
- Advanced AI-based student assistance.
- Real-time notifications.
- Enhanced academic analytics.
- Production cloud database deployment.
- Advanced reporting and data visualization.
- Improved accessibility and multilingual support.

---

## 👩‍💻 Developer

**Yunisha Sonawane**

Computer Engineering Student

Sandip Institute of Technology and Research Centre, Nashik

Interested in Full-Stack Development, Artificial Intelligence, and modern web technologies.

GitHub: [@yunishasonawane16](https://github.com/yunishasonawane16)

---

## 🎯 Project Objective

The objective of this project is to explore and demonstrate how modern web technologies can be used to develop a centralized university management ecosystem.

This project demonstrates practical implementation of frontend development, backend architecture, database integration, authentication, role-based access control, and interactive data visualization.

---

\<p align="center">   ⭐ If you find this project interesting, consider giving it a star! \</p>

\<p align="center">   \*\*Built with dedication and modern web technologies.\*\* \</p>
