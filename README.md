# 🏛️ Northbridge Institute of Engineering & Technology

### The Next Generation Digital Campus Ecosystem

\<p align="center">
&#x20; \<strong>A Complete Full-Stack University Management & Digital Campus Platform\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge\&logo=next.js\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Prisma-v6-2D3748?style=for-the-badge&logo=prisma&logoColor=white](https://img.shields.io/badge/Prisma-v6-2D3748?style=for-the-badge\&logo=prisma\&logoColor=white)" />
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/yunishasonawane16/northbridge-institute](https://github.com/yunishasonawane16/northbridge-institute)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge\&logo=github)" />
&#x20; \</a>
\</p>

---

## 🌟 Overview

**Northbridge Institute of Engineering & Technology** is a modern, intelligent, and comprehensive digital campus ecosystem developed to transform traditional university operations into an integrated digital experience.

The platform brings together institutional information, student management, faculty operations, admission workflows, placement intelligence, academic analytics, and administrative services under a centralized web application.

Designed with a modern full-stack architecture, the ecosystem combines responsive user interfaces, secure authentication, structured database management, interactive dashboards, and optional AI-powered assistance.

The goal is to demonstrate how modern web technologies can be used to build a connected and efficient university management environment.

---

## 🖥️ Project Preview

### 🏠 Homepage
![College Homepage](./screenshots/homepage.png)

### 🎓 Student Dashboard
![Student Dashboard](./screenshots/student-dashboard.png)

### 👨‍🏫 Faculty Dashboard
![Faculty Dashboard](./screenshots/faculty-dashboard.png)

### 🛡️ Admin Dashboard
![Admin Dashboard](./screenshots/admin-dashboard.png)

## 🚀 Core Modules

### 01. 🌐 Institutional Website

A complete digital presence for the institution.

- Modern homepage and institutional overview.
- Leadership and vision-mission sections.
- Academic programs and departments.
- Admission and scholarship information.
- Research and institutional achievements.
- Campus infrastructure and campus life.
- Interactive virtual campus explorer.
- News, events, and alumni information.
- Careers and contact information.

### 02. 🎓 Student ERP Portal

A centralized academic management environment for students.

- Personal student profile.
- Attendance monitoring and visualization.
- Subject-wise attendance records.
- Academic marks and grade management.
- Class and examination timetables.
- Assignment and study material access.
- Fee invoices and demonstration receipts.
- Placement application management.
- Student support requests.
- Document and notification management.

### 03. 👨‍🏫 Faculty Management Portal

Dedicated tools for academic staff.

- Faculty dashboard.
- Assigned subjects and student rosters.
- Batch-wise attendance marking.
- Student marks entry.
- Automatic GPA grading.
- Assignment publishing.
- Department announcements and notices.

### 04. 🛡️ Enterprise Administration Dashboard

A centralized administrative control system.

- Dashboard analytics and overview.
- Admission application review.
- Admission round management.
- Student and faculty CRUD operations.
- Academic program and seat availability.
- Placement job posting management.
- News, notices, and events CMS.
- Website content management.
- Contact inquiries and support tickets.
- System configuration and audit logs.
- CSV admission data export.

### 05. 🤖 AI Institutional Knowledge Assistant

An optional AI-powered institutional assistant.

- Institutional information assistance.
- Database-grounded responses.
- Integration support for Google Gemini.
- Integration support for OpenAI.
- Server-side AI processing.
- Explicit setup status when AI credentials are unavailable.

### 06. 📊 Placement Intelligence & Analytics

Interactive dashboards for institutional insights.

- Multi-year placement trends.
- Department-wise placement outcomes.
- Admission funnel visualization.
- Attendance analytics.
- Academic performance charts.
- Interactive charts powered by Recharts.

---

## 🧰 Technology Stack

| Technology      | Purpose                          |
| --------------- | -------------------------------- |
| Next.js 15      | Full-stack application framework |
| React 19        | Component-based user interface   |
| TypeScript 5    | Type-safe development            |
| Tailwind CSS v4 | Responsive styling               |
| Framer Motion   | UI animations                    |
| Lucide Icons    | Interface icons                  |
| Recharts        | Interactive data visualization   |
| Prisma ORM v6   | Database management              |
| SQLite          | Local development database       |
| PostgreSQL      | Production database support      |
| bcryptjs        | Password hashing                 |
| JOSE            | JWT authentication               |
| Zod             | Input validation                 |
| Docker          | Database deployment support      |

---

## 🏗️ Application Architecture

```text
                   DIGITAL CAMPUS
                         |
          ┌──────────────┼──────────────┐
          |              |              |
          ▼              ▼              ▼
       STUDENT         FACULTY         ADMIN
        PORTAL          PORTAL        DASHBOARD
          |              |              |
          └──────────────┼──────────────┘
                         |
                         ▼
                  NEXT.JS APP
                         |
              ┌──────────┴──────────┐
              |                     |
              ▼                     ▼
         FRONTEND UI            API ROUTES
                                    |
                                    ▼
                             AUTHENTICATION
                                    |
                                    ▼
                             RBAC SECURITY
                                    |
                                    ▼
                                ZOD
                              VALIDATION
                                    |
                                    ▼
                               PRISMA ORM
                                    |
                                    ▼
                                DATABASE
                                    |
                       ┌────────────┼────────────┐
                       |            |            |
                       ▼            ▼            ▼
                    ANALYTICS      AI        INTEGRATIONS
```

---

## 🔐 Security & Authentication

The application incorporates multiple security mechanisms:

- bcryptjs password hashing with cost factor 12.
- Signed HS256 JWT authentication.
- HTTP-only authentication cookies.
- SameSite cookie protection.
- Role-Based Access Control (RBAC).
- Server-side access verification.
- Zod-based request validation.
- Sliding-window rate limiting.
- MIME-type and file-size validation.
- Protected file download endpoints.
- Security response headers.
- CSV formula-injection protection.
- Administrative audit logging.

---

## ⚙️ Getting Started

Follow the instructions below to run the project locally.

### Prerequisites

Install the following tools:

- Node.js
- npm
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/yunishasonawane16/northbridge-institute.git
```

### 2. Navigate to the Project

```bash
cd northbridge-institute
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create your local environment file:

```bash
cp .env.example .env
```

Generate an authentication secret:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Add the generated secret and required configuration values to `.env`.

### 5. Initialize the Database

```bash
npx prisma generate
npx prisma db push
npm run db:seed
```

### 6. Start the Development Server

```bash
npm run dev
```

Open your browser:

```text
http://localhost:3000
```

### 7. Create a Production Build

```bash
npm run build
npm run start
```

---

## 🔌 External Integrations

The application supports the following optional integrations:

| Service       | Configuration                     |
| ------------- | --------------------------------- |
| Google Gemini | `GEMINI_API_KEY`                  |
| OpenAI        | `OPENAI_API_KEY`                  |
| Google Maps   | `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` |
| Stripe        | `STRIPE_SECRET_KEY`               |
| Resend        | `RESEND_API_KEY`, `EMAIL_FROM`    |
| Cloud Storage | S3 / R2 credentials               |

All integrations require appropriate credentials and environment configuration.

---

## 🗄️ Database & Deployment

The project uses Prisma ORM with SQLite for convenient local development.

PostgreSQL support is provided through the Prisma schema configuration and Docker Compose setup.

For PostgreSQL configuration:

1. Start the database using Docker Compose.
2. Change the Prisma datasource provider to `postgresql`.
3. Configure the PostgreSQL `DATABASE_URL`.
4. Generate and run database migrations.
5. Seed the database with demonstration records.

```bash
docker compose up -d
npx prisma migrate dev --name init
npm run db:seed
```

---

## 🗺️ Main Application Routes

| Section         | Route             |
| --------------- | ----------------- |
| Homepage        | `/`               |
| About           | `/about`          |
| Academics       | `/academics`      |
| Departments     | `/departments`    |
| Research        | `/research`       |
| Admissions      | `/admissions`     |
| Scholarships    | `/scholarships`   |
| Placements      | `/placements`     |
| Virtual Campus  | `/virtual-campus` |
| Faculty         | `/faculty`        |
| News & Events   | `/news-events`    |
| Contact         | `/contact`        |
| AI Assistant    | `/assistant`      |
| Login           | `/login`          |
| Student Portal  | `/portal/student` |
| Faculty Portal  | `/portal/faculty` |
| Admin Dashboard | `/admin`          |

---

## 📈 Development Roadmap

- [x] Institutional website structure.
- [x] Student ERP portal.
- [x] Faculty management portal.
- [x] Administrative dashboard.
- [x] Authentication and role-based access controls.
- [x] Database integration.
- [x] Interactive analytics.
- [x] Optional AI assistant integration.
- [ ] Production cloud deployment.
- [ ] Mobile application integration.
- [ ] Enhanced multilingual support.
- [ ] Additional real-time features.

---

## 🎯 Project Objectives

This project was developed to demonstrate the practical application of modern full-stack development concepts.

Key learning and implementation areas include:

- Full-stack web application development.
- Modern frontend architecture.
- Backend API development.
- Relational database integration.
- Authentication and authorization.
- Data visualization and analytics.
- Secure application development.
- AI service integration.

---

## 👩‍💻 About the Developer

**Yunisha Sonawane**

Computer Engineering Student
Sandip Institute of Technology and Research Centre, Nashik

Interested in Full-Stack Development, Artificial Intelligence, and modern web technologies.

**GitHub Profile:** [@yunishasonawane16](https://github.com/yunishasonawane16)

**Project Repository:** [Northbridge Institute](https://github.com/yunishasonawane16/northbridge-institute)

---

## ⚠️ Demonstration & Data Disclaimer

This project is an educational and demonstration-oriented implementation.

All institutional branding, student information, faculty profiles, admission records, placement statistics, and financial information are fictional sample data.

Payment functionality is demonstrative unless properly configured with production payment credentials.

Do not use demonstration credentials or sample data for real institutional operations.

---

\<p align="center">   \<strong>Designed to demonstrate the future of connected digital campuses.\</strong> \</p>

\<p align="center">   ⭐ If you find this project interesting, consider starring the repository! \</p>

\<p align="center">   Made with dedication by \<strong>Yunisha Sonawane\</strong> \</p>
