# 🎓 ShikshaSetu Foundation
### Student Success & Intervention Intelligence Platform

**Every Student Matters. Every Opportunity Counts.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Application-D97998?style=for-the-badge)](https://shikshasetu-foundation.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Source%20Code-28313B?style=for-the-badge&logo=github)](https://github.com/Gayathri47499/shikshasetu-foundation)
[![Challenge](https://img.shields.io/badge/Veltris-AI%20Academy-F6C9D5?style=for-the-badge)](https://github.com/Gayathri47499/shikshasetu-foundation)

**Project:** Veltris Vertical AI Academy — Challenge A  
**Challenge Theme:** AI for Social Impact — Improving Education Access  
**Candidate:** Gayathri Sanjana Sri  
**Email:** gayathrisanjana075@gmail.com

---

## 🌐 Live Application

**Explore the deployed platform:**

### [https://shikshasetu-foundation.vercel.app/](https://shikshasetu-foundation.vercel.app/)

The application is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** Supabase PostgreSQL
- **AI Integration:** Google Gemini 3.5 Flash

---

## 📌 1. Project Overview

ShikshaSetu Foundation is an AI-enabled Student Success and Intervention Intelligence Platform designed to help educational foundations identify students who may need additional support, understand attendance patterns, prioritize outreach activities, and monitor intervention outcomes.

The platform is designed around the operational requirements of a foundation supporting **10 semi-urban and rural schools with approximately 900 enrolled students**.

Traditional attendance monitoring often relies on fragmented records and manual identification. This makes it difficult for teachers and outreach teams to identify students requiring attention, coordinate household visits, and evaluate whether interventions are effective.

ShikshaSetu addresses these challenges through a centralized, explainable and human-in-the-loop intelligence system.

The platform connects:

- Student attendance and academic information.
- Explainable student review prioritization.
- School-level analytics and monitoring.
- Capacity- and budget-constrained outreach planning.
- Intervention lifecycle and outcome tracking.
- Grounded Generative AI assistance.
- Social impact reporting and KPI monitoring.

The objective is not to replace teachers or outreach workers. It is to provide them with actionable information so that limited resources can be directed towards students who may need support.

---

## 🎯 2. Problem Statement

The ShikshaSetu Foundation challenge highlights several operational difficulties:

1. Inconsistent student attendance across schools.
2. Delayed identification of students who may need intervention.
3. Manual and fragmented student-risk identification.
4. Lack of a consolidated view of attendance, academic performance and intervention history.
5. Limited outreach resources and difficulty prioritizing household visits.
6. Inconsistent recording of intervention outcomes.

### Our proposed solution

A centralized intelligence platform that transforms student and school data into explainable review priorities, supports practical outreach planning, and enables continuous monitoring of intervention activities.

---

## 📊 3. Assessment Dataset

The prototype uses the three datasets supplied in the Veltris Challenge A assessment.

### Dataset A1 — School-level information

Contains information about 10 schools, including enrollment and average attendance.

| Metric | Value |
|---|---:|
| Total schools | 10 |
| Total enrolled students | 900 |
| Enrollment-weighted attendance | 71.03% |
| Lowest attendance | School 7 — 61% |
| Highest attendance | School 1 — 82% |

The weighted attendance is calculated using:

`Σ(Enrolled Students × Attendance Percentage) / Total Enrollment`

### Dataset A2 — Student-level illustrative records

Contains 12 synthetic student profiles with:

- Student ID
- School ID
- Attendance percentage
- Previous academic score
- Distance from school
- Previous intervention visits

These records are explicitly labelled as synthetic assessment data.

### Dataset A3 — Operational constraints

The outreach planner follows the assessment's resource limitations:

| Constraint | Value |
|---|---:|
| Outreach workers | 5 |
| Maximum visits per worker per day | 4 |
| Working days per week | 5 |
| Maximum weekly visits | 100 |
| Average visit cost | ₹250 |
| Weekly outreach budget | ₹25,000 |

**Capacity calculation:**

`5 workers × 4 visits/day × 5 days = 100 visits/week`

`100 visits × ₹250 = ₹25,000/week`

These constraints are enforced by the backend planning logic.

---

## ✨ 4. Key Features and Modules

### 1. Foundation Intelligence Dashboard

- Centralized overview of all 10 schools.
- Total enrollment and weighted attendance.
- Student review and high-priority counts.
- Weekly outreach capacity and budget utilization.
- School-wise attendance comparison.
- Attendance trend visualization.
- Quick navigation to important workflows.

### 2. School Analytics

- School-level attendance monitoring.
- Comparison across schools.
- Identification of schools requiring additional attention.
- Visual attendance analysis.

### 3. Student Profiles and Directory

- Searchable student records.
- Attendance and academic performance.
- Distance and previous visit information.
- Priority-band indicators.
- Synthetic-data labels.
- Student-level profile review.

### 4. Explainable Risk Intelligence

A transparent, rule-based prioritization engine helps identify student records that require human review.

The prototype uses the following weighted factors:

| Factor | Weight |
|---|---:|
| Attendance | 40% |
| Academic performance | 30% |
| Distance/access context | 20% |
| Prior-visit follow-up context | 10% |

The system provides:

- Explainable prioritization factors.
- Missing-data indicators.
- Non-stigmatizing review cautions.
- Educator review and override.
- Override and audit logging.

**Important:** This is an operational triage and review-prioritization prototype, not a trained or validated student-dropout prediction model. The 12 synthetic student records are insufficient for building a production-grade supervised prediction model.

### 5. Intelligent Intervention Planner

A constraint-based outreach planning engine designed around the supplied operational requirements.

Features include:

- Weekly visit proposals.
- Outreach worker allocation.
- Daily worker capacity enforcement.
- Weekly visit capacity enforcement.
- Budget validation.
- Human approval before visit assignment.
- Downloadable offline visit task CSV.

The backend strictly enforces:

- Maximum 4 visits per worker per day.
- Maximum 100 visits per week.
- Maximum ₹25,000 weekly budget.

Proposed visits are not automatically assigned. Teacher Coordinator or Administrator approval is required.

### 6. Intervention Lifecycle Management

- Intervention tracking.
- Visit status management.
- Follow-up monitoring.
- Intervention outcome recording.
- Field-note draft capture.
- Offline-friendly field support.

### 7. Grounded AI Teacher Assistant

Integrated with **Google Gemini 3.5 Flash**.

The assistant supports teachers and authorized users by answering questions about available school, attendance and intervention information.

Key safeguards:

- Retrieves authorized backend information first.
- Computes quantitative values using Python.
- Minimizes personally identifiable information in AI context.
- Uses a backend provider abstraction.
- Includes a deterministic fallback when Gemini is unavailable.
- Keeps teachers in the decision-making loop.

The assistant is designed to support decisions, not independently assign risk or make consequential intervention decisions.

### 8. Outcome Analytics

- Intervention completion monitoring.
- Follow-up status.
- Outcome recording.
- Attendance improvement indicators.
- Intervention performance analysis.

### 9. Impact Reports

Provides social-impact monitoring through indicators such as:

- Attendance improvement.
- Prolonged absenteeism.
- Intervention completion rate.
- Student retention.
- Follow-up completion.
- Outreach cost per positive outcome.
- Time to first review.

The platform supports a 90-day impact measurement framework.

### 10. Data Upload and CSV Validation

- CSV upload.
- Data preview.
- Row-level validation.
- Invalid-record identification.
- Error reporting.
- Data-quality checks.

### 11. Notifications

A centralized notification interface for relevant platform updates and follow-up activities.

### 12. Role-Based Authentication

The platform supports three application roles:

| Role | Access |
|---|---|
| Foundation Administrator | Foundation-wide management and analytics |
| Teacher Coordinator | School-scoped student review and intervention approval |
| Outreach Worker | Worker-scoped assigned visits and field activities |

Server-side authorization enforces access boundaries.

---

## 🧠 5. AI and Intelligence Methodology

The solution combines deterministic business rules, traditional analytics and Generative AI.

| Approach | Application |
|---|---|
| Deterministic rules | Data validation, authorization, approval gates and capacity constraints |
| Traditional analytics | Attendance calculations, school comparisons and impact KPIs |
| Explainable prioritization | Transparent weighted student review signals |
| Generative AI | Gemini-powered teacher assistance |
| Human-in-the-loop | Educator review, override and visit approval |
| Future ML opportunity | Supervised student-support prediction after representative labelled data becomes available |

### Why not train a dropout prediction model?

The assessment provides only 12 synthetic student-level profiles and does not provide verified dropout labels or sufficient longitudinal outcome data.

Training a supervised model on this limited dataset would not support a reliable production claim.

Therefore, the current implementation uses transparent rule-based prioritization. A supervised ML model can be evaluated in the future when representative, longitudinal and properly labelled data becomes available.

---

## 🏗️ 6. System Architecture

The application follows a full-stack architecture with a React frontend, FastAPI backend, PostgreSQL database and backend-integrated Gemini service.

### Architecture flow

```text
             APPLICATION USERS
       Admin | Teacher | Outreach
                    |
                    v
          REACT + TYPESCRIPT
          Vite | Tailwind CSS
          Recharts | Framer Motion
                    |
                    v
              FASTAPI
          REST API | Pydantic
          Authentication | RBAC
                    |
          +---------+----------+
          |         |          |
          v         v          v
       ANALYTICS  RISK       INTERVENTION
       & KPIs     ENGINE     PLANNER
          |         |          |
          +---------+----------+
                    |
                    v
            POSTGRESQL
              SUPABASE
                    |
          +---------+----------+
          |                    |
          v                    v
      GEMINI API          REPORTING
    Gemini 3.5 Flash       PDF / CSV
          |
          v
   GROUNDED AI ASSISTANT
   + DETERMINISTIC FALLBACK

Deployment:
Vercel Frontend → Render Backend → Supabase Database
```

### Database entities

The normalized database structure includes:

- Roles
- Users
- Schools
- Students
- Attendance Records
- Academic Records
- Risk Assessments
- Outreach Workers
- Interventions
- Intervention Outcomes
- Visit Schedules
- Notifications
- Audit Events
- Import Batches
- Assistant Messages

Database access is implemented through SQLAlchemy.

---

## 🛠️ 7. Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- Framer Motion
- Lucide React
- Axios
- React Router

### Backend

- Python
- FastAPI
- SQLAlchemy
- Pydantic
- Pandas
- NumPy
- FPDF2
- PyJWT

### Database and Authentication

- PostgreSQL
- Supabase
- SQLite for local development
- PBKDF2-SHA256 password hashing
- HS256 JWT authentication
- Role-Based Access Control

### Artificial Intelligence

- Google Gemini 3.5 Flash
- Backend AI provider abstraction
- Deterministic fallback provider
- Python-based quantitative calculations

### Deployment and Development

- Git
- GitHub
- Vercel
- Render
- Supabase
- Alembic
- Pytest
- Google Antigravity
- Visual Studio Code

---

## 🔐 8. Security and Responsible AI

The platform incorporates security and responsible AI considerations:

- Password hashing using PBKDF2-SHA256.
- JWT-based authentication.
- Server-side role-based access control.
- School-scoped teacher access.
- Worker-scoped outreach access.
- Audit-event logging.
- Human approval for intervention assignments.
- PII minimization in AI requests.
- Backend-only Gemini API key configuration.
- Synthetic assessment records clearly labelled.
- Deterministic fallback when the AI provider is unavailable.

The application is designed to support educators while keeping consequential decisions under human control.

---

## 📈 9. Social Impact Measurement

The platform includes an impact measurement framework based on eight indicators:

1. Attendance improvement.
2. Prolonged absenteeism.
3. Intervention completion.
4. Successful intervention outcomes.
5. Student retention.
6. Outreach cost per positive outcome.
7. Follow-up completion.
8. Time to first review.

### 90-Day Implementation Framework

| Phase | Timeline | Activities |
|---|---|---|
| Baseline | Days 1–15 | Establish attendance and data-quality baselines |
| Pilot | Days 16–45 | Run monitored school and outreach workflows |
| Review | Days 46–75 | Review outcomes, missing data and operational performance |
| Evaluation | Days 76–90 | Measure indicators and prepare an evaluation report |

These are proposed measurement activities. The prototype does not claim that real-world improvements have already been achieved.

---

## 💻 10. Local Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Node.js and npm.
- Git.
- PostgreSQL or SQLite.
- Google Gemini API key (optional for local fallback testing).

### Clone the repository

```bash
git clone https://github.com/Gayathri47499/shikshasetu-foundation.git

cd shikshasetu-foundation
```

### Backend setup

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the environment file:

```powershell
copy .env.example .env
```

Configure the required environment variables in `backend/.env`:

```env
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_long_random_secret
DATABASE_URL=sqlite:///./shikshasetu.db
```

Use your production PostgreSQL connection string instead of SQLite when configuring a PostgreSQL environment.

Start the backend:

```bash
uvicorn app.main:app --reload --port 8000
```

Backend API:

`http://localhost:8000`

Swagger API documentation:

`http://localhost:8000/docs`

### Frontend setup

Open a second terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the frontend environment file:

```powershell
copy .env.example .env
```

Configure:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

Open:

`http://localhost:5173`

**Security note:** Never commit `.env` files, Gemini API keys, database passwords or Supabase service-role credentials to GitHub.

---

## 🧪 11. Testing and Verification

The development verification reported the following results:

### Backend

`pytest -v`

**6/6 tests passed**, covering:

- Exact Veltris assessment dataset seeding.
- Risk engine transparency and safeguards.
- Daily, weekly and budget constraints in the planner.
- RBAC and teacher override.
- CSV validation.
- AI assistant and reporting functionality.

### Frontend

```bash
npm run build
```

Production build completed successfully using:

```bash
tsc -b && vite build
```

### Backend health check

```text
GET /api/health
```

Observed development response:

```json
{
  "status": "ok",
  "app": "ShikshaSetu Foundation",
  "subtitle": "Student Success & Intervention Intelligence Platform",
  "environment": "development",
  "gemini_configured": false
}
```

These are development verification results, not an independent external security or production audit.

---

## 🚀 12. Production Deployment

The application is deployed using the following services:

| Component | Hosting |
|---|---|
| React Frontend | Vercel |
| FastAPI Backend | Render |
| PostgreSQL Database | Supabase |
| AI Assistant | Google Gemini API |

### Deployment links

**Live application:**  
https://shikshasetu-foundation.vercel.app/

**GitHub repository:**  
https://github.com/Gayathri47499/shikshasetu-foundation

---

## 📁 13. Project Structure

```text
shikshasetu-foundation/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── entities.py
│   │   ├── security.py
│   │   ├── seed.py
│   │   ├── auth.py
│   │   ├── risk_engine.py
│   │   ├── planner_engine.py
│   │   ├── assistant_service.py
│   │   ├── csv_ingestion.py
│   │   ├── kpi_engine.py
│   │   └── pdf_report.py
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── layouts/
│   │   └── assets/
│   ├── package.json
│   └── .env.example
│
├── shikshasetu_eda.ipynb
├── ARCHITECTURE.md
├── VELTRIS_SUBMISSION_REPORT.md
├── PRESENTATION_OUTLINE.md
├── AI_USAGE_DECLARATION.md
└── README.md
```

*The structure above is a high-level overview. Refer to the repository for the complete implementation and current file organization.*

---

## 🔮 14. Future Enhancements

Potential future improvements include:

- Integration with real-time school attendance systems.
- Larger longitudinal datasets for model evaluation.
- Fairness evaluation and validation with education experts.
- Improved offline synchronization for field workers.
- More detailed intervention effectiveness analysis.
- Multilingual teacher and parent communication support.
- Advanced school-level trend forecasting.
- Controlled pilot studies to evaluate measurable social impact.

---

## 👩‍💻 15. About the Developer

**Gayathri Sanjana Sri**  
Veltris AI Academy Participant

Interested in building practical AI-powered applications that combine data science, backend engineering, cloud deployment and responsible AI.

This project reflects my work in translating an education-access challenge into a full-stack intervention intelligence platform, integrating data analytics, explainable prioritization, constrained resource planning and Generative AI.

📧 **Email:** gayathrisanjana075@gmail.com

🔗 **GitHub:** https://github.com/Gayathri47499

🌐 **Live Project:** https://shikshasetu-foundation.vercel.app/

---

## ❤️ Acknowledgement

Developed as part of the **Veltris Vertical AI Academy — Challenge A: AI for Social Impact — Improving Education Access**.

**ShikshaSetu Foundation — Every Student Matters. Every Opportunity Counts.**
