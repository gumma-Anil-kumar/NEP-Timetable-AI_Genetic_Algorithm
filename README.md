# IntelliScheduler - Automated Timetable Generation System

<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/version-2.0.0-blue?style=for-the-badge&color=6366f1" alt="Version">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge&color=22c55e" alt="License">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/NEP-2020-Compliant-purple?style=for-the-badge&color=a855f7" alt="NEP 2020">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/AI-Powered-orange?style=for-the-badge&color=f97316" alt="AI Powered">
  </a>
</p>

---

<p align="center">
  <strong>IntelliScheduler</strong> is an intelligent, AI-powered university timetable management system that automates academic scheduling using genetic algorithms, with natural language AI assistance powered by Groq LLM. Fully compliant with NEP 2020 requirements.
</p>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [Project Structure](#5-project-structure)
6. [Getting Started](#6-getting-started)
7. [API Endpoints](#7-api-endpoints)
8. [Data Models](#8-data-models)
9. [User Roles & Permissions](#9-user-roles--permissions)
10. [Genetic Algorithm](#10-genetic-algorithm)
11. [AI Features](#11-ai-features)
12. [Frontend Dashboard](#12-frontend-dashboard)
13. [Export Functionality](#13-export-functionality)
14. [Configuration](#14-configuration)
15. [Deployment](#15-deployment)
16. [Troubleshooting](#16-troubleshooting)
17. [Contributing](#17-contributing)
18. [License](#18-license)

---

## 1. Project Overview

**IntelliScheduler** is a comprehensive academic timetable management system designed for universities and educational institutions. It addresses the complex challenge of creating conflict-free timetables by combining:

- **Genetic Algorithm (GA)** - Evolutionary optimization for timetable generation
- **NEP 2020 Compliance** - Support for credit-based courses, L-T-P components, and flexible semester structures
- **AI-Powered Intelligence** - Natural language chat and quality analysis via Groq LLM
- **Multi-Role Access** - Tailored dashboards for Admin, DEO, Faculty, and Students
- **Real-time Conflict Detection** - Manual editing with instant validation

### Core Problem Solved

Creating a university timetable manually is an NP-hard combinatorial optimization problem involving:
- Faculty availability and preferences
- Room capacity and type (lecture hall vs lab)
- Student batch/section scheduling
- Course credit hours (Lecture-Tutorial-Practical components)
- Break and lunch periods
- Multiple programs across semesters

IntelliScheduler automatically generates conflict-free timetables in under a minute.

---

## 2. Features

### 2.1 Core Features

| Feature | Description |
|---------|------------|
| **Conflict-Free Generation** | GA engine considers faculty, rooms, and student batches to eliminate all scheduling clashes automatically |
| **Complex Constraint Solving** | Handle NEP 2020 requirements, credit hours, L-T-P splits, and any custom institutional constraints |
| **Drag-and-Drop Editing** | Manually adjust generated timetables with real-time conflict detection and instant validation |
| **AI-Powered Chatbot** | Ask questions about schedules in natural language — get instant answers about faculty loads, room usage, and more |
| **Flexible Timings** | Configure start times, period durations, breaks, and lunch — different settings for each semester |
| **Smart Analytics** | AI quality analysis, resource utilization insights, and optimization suggestions at your fingertips |
| **Multi-Role Access** | Admin, DEO, Faculty, and Student dashboards — each with tailored views and permissions |
| **Auto Account Creation** | Adding a faculty member automatically creates their login — no extra steps needed |
| **Section & Batch Support** | Manage multiple programs, batches, semesters, sections, and course assignments with ease |
| **Bulk User Import** | Upload Excel (.xlsx) files to create multiple users at once |

### 2.2 Academic Data Management

- **Programs** - CRUD operations for programs (B.Tech, M.Tech, B.Ed, etc.)
- **Batches** - Year-based batch management (e.g., 2024-2028)
- **Semesters** - Semester configuration with numbering
- **Sections** - Multiple sections per batch (A, B, C, etc.)
- **Courses** - Full course catalog with L-T-P components
- **Faculty** - Teaching staff with expertise mapping and workload constraints
- **Rooms** - Infrastructure with capacity and type (Lecture, Lab, Seminar)

### 2.3 Timetable Operations

- **Generate** - One-click automatic timetable generation
- **View** - Grid view and list view for timetables
- **Edit** - Move entries with conflict detection
- **Delete** - Remove unwanted timetables
- **Export** - PDF and Excel download

### 2.4 AI Capabilities

- **IntelliScheduler AI Chat** - Natural language Q&A about schedules
- **Timetable Analysis** - AI-powered quality reports
- **Dashboard Insights** - Smart suggestions for administrators

---

## 3. Technology Stack

### 3.1 Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 16.1.5 | React framework with App Router |
| **React** | 19.2.3 | UI library |
| **TypeScript** | 5.x | Type-safe JavaScript |
| **Tailwind CSS** | 4.x | Utility-first CSS framework |
| **Axios** | 1.13.3 | HTTP client |
| **Radix UI** | Latest | Accessible UI primitives |
| **Lucide React** | Icons | Icon set |
| **Framer Motion** | 12.31.1 | Animation library |
| **date-fns** | 4.1.0 | Date manipulation |

### 3.2 Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **FastAPI** | 0.109.0+ | Modern Python web framework |
| **Python** | 3.11+ | Programming language |
| **MongoDB** | Latest | NoSQL database |
| **Beanie** | 1.25.0+ | ODM for MongoDB |
| **Motor** | 3.3.0+ | Async MongoDB driver |
| **Pydantic** | 2.6.0+ | Data validation |
| **python-jose** | 3.3.0+ | JWT token handling |
| **passlib** | 1.7.4+ | Password hashing |
| **bcrypt** | 4.0.1 | Secure password hashing |
| **pandas** | 2.2.0+ | Data analysis |
| **openpyxl** | 3.1.2+ | Excel file handling |
| **reportlab** | 4.0.9+ | PDF generation |
| **httpx** | 0.26.0+ | HTTP client for API calls |

### 3.3 AI Integration

| Service | Purpose |
|---------|---------|
| **Groq Cloud API** | LLM-powered chat and analysis |
| **llama-3.3-70b-versatile** | Default AI model |

---

## 4. System Architecture

### 4.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        IntelliScheduler System                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────┐              ┌──────────────────────────────┐  │
│  │    Frontend          │              │     Backend                  │  │
│  ���    (Next.js)        │◄────────────►│     (FastAPI + Python)       │  │
│  │    Port: 3000        │   REST API   │     Port: 8000              │  │
│  │                     │   (JWT Auth) │                            │  │
│  │  - Landing Page     │              │  - API Endpoints           │  │
│  │  - Login/Signup    │              │  - Authentication          │  │
│  │  - Admin Dashboard│              │  - Timetable Generator      │  │
│  │  - DEO Dashboard │              │  - AI Integration          │  │
│  │  - Faculty View  │              │  - Export Service         │  │
│  │  - Student View │              │                            │  │
│  │  - AI Chatbot    │              │                            │  │
│  └──────────────────────┘              └──────────────────────────────┘  │
│           │                                        │                       │
│           │                                        │                       │
│           ▼                                        ▼                       │
│  ┌──────────────────────┐              ┌──────────────────────────────┐  │
│  │    Browser          │              │     MongoDB                │  │
│  │    (Client)        │              │     (Database)            │  │
│  │                    │              │     Port: 27017             │  │
│  │  - React SPA       │              │  - users collection       │  │
│  │  - Local Storage   │              │  - programs collection   │  │
│  │  - Session Mgmt   │              │  - batches collection     │  │
│  │                    │              │  - semesters collection   │  │
│  │                    │              │  - sections collection  │  │
│  │                    │              │  - courses collection   │  │
│  │                    │              │  - faculty collection   │  │
│  │                    │              │  - rooms collection      │  │
│  │                    │              │  - timetables collection │  │
│  └──────────────────────┘              └──────────────────────────────┘  │
│                                                 │                       │
│                                                 │                       │
│                                                 ▼                       │
│                              ┌──────────────────────────────────────┐  │
│                              │     Groq Cloud API                   │  │
│                              │     (AI Service)                    │  │
│                              │     llama-3.3-70b-versatile         │  │
│                              └──────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Component Flow

```
User Login Flow:
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│ Browser │────►│ Next.js │────►│ FastAPI│────►│MongoDB │────►│  JWT   │
│         │     │  (FE)  │     │  (BE)  │     │        │     │ Token  │
└─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────────┘
     │                                            │
     ▼                                            ▼
┌─────────┐                              ┌─────────────────────────┐
│ Router  │                              │ Role-based Dashboard │
│ to     │                              │ (Admin/DEO/Faculty/  │
│ Dashboard                            │ Student)           │
└─────────┘                              └─────────────────────────┘

Timetable Generation Flow:
┌─────────┐     ┌─────────┐     ┌─────────────┐     ┌─────────┐
│ Admin   │────►│  API    │────►│   GA       │────►│ Save    │
│ Clicks  │     │ Endpoint│     │  Engine   │     │ to DB  │
│Generate│     │         │     │(500 gens)  │     │        │
└─────────┘     └─────────┘     └─────────────┘     └─────────┘
```

---

## 5. Project Structure

```
IntelliScheduler/
├── README.md                          # Project documentation
├── UML_DIAGRAMS.md                   # UML diagrams
│
├── backend-fastapi/                  # FastAPI Backend
│   ├── main.py                       # Application entry point
│   ├── requirements.txt             # Python dependencies
│   ├── .env.example                 # Environment template
│   │
│   ├── app/
│   │   ��── api/
│   │   │   ├── v1/
│   │   │   │   ├── api.py           # Router registration
│   │   │   │   ├── endpoints/
│   │   │   │   │   ├── login.py           # Authentication
│   │   │   │   │   ├── users.py          # User management
│   │   │   │   │   ├── user_management.py # Bulk user operations
│   │   │   │   │   ├── programs.py      # Program CRUD
│   │   │   │   │   ├── courses.py       # Course CRUD
│   │   │   │   │   ├── faculty.py     # Faculty CRUD
│   │   │   │   │   ├── infrastructure.py # Room CRUD
│   │   │   │   │   ├── timetables.py  # Timetable operations
│   │   │   │   │   ├── generator.py  # Generation trigger
│   │   │   │   │   └── ai.py        # AI endpoints
│   │   │   │   │
│   │   │   │   └── api.py           # Main API router
│   │   │   │
│   │   │   └── deps.py              # Dependency guards
│   │   │
│   │   ├── core/
│   │   │   ├── config.py            # Settings (.env)
│   │   │   └── security.py          # JWT & password hashing
│   │   │
│   │   ├── db/
│   │   │   └── init_db.py           # Database initialization
│   │   │
│   │   ├── models/                 # MongoDB Documents
│   │   │   ├── users.py            # User model
│   │   │   ├── programs.py          # Program, Batch, Semester, Section
│   │   │   ├── courses.py          # Course model
│   │   │   ├── faculty.py          # Faculty model
│   │   │   ├── infrastructure.py  # Room model
│   │   │   ├── timetable.py        # Timetable, ScheduleConfig
│   │   │   └── student.py          # Student model
│   │   │
│   │   ├── schemas/                # Pydantic schemas
│   │   │   ├── user.py
│   │   │   ├── programs.py
│   │   │   ├── courses.py
│   │   │   ├── faculty.py
│   │   │   ├── infrastructure.py
│   │   │   ├── timetable.py
│   │   │   └── student.py
│   │   │
│   │   └── services/
│   │       ├── generator.py        # Genetic Algorithm
│   │       └── export.py          # PDF/Excel export
│   │
│   └── venv/                       # Python virtual environment
│
├── frontend/                       # Next.js Frontend
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.js
│   │
│   └── src/
│       ├── app/
│       │   ├── page.tsx            # Landing page
│       │   ├── layout.tsx          # Root layout
│       │   ├── providers.tsx       # Context providers
│       │   ├── globals.css        # Global styles
│       │   │
│       │   ├── (auth)/
│       │   │   ├── login/          # Login page
│       │   │   └── signup/        # Signup page
│       │   │
│       │   └── (dashboard)/      # Protected routes
│       │       ├── layout.tsx     # Dashboard layout
│       │       ├── admin/         # Admin pages
│       │       │   ├── page.tsx          # Dashboard
│       │       │   ├── programs/         # Programs CRUD
│       │       │   ├── courses/         # Courses CRUD
│       │       │   ├── faculty/         # Faculty CRUD
│       │       │   ├── rooms/           # Rooms CRUD
│       │       │   ├── generate/        # Generate page
│       │       │   ├── timetables/      # Timetable list
│       │       │   ├── schedule/       # Schedule config
│       │       │   └── users/          # User management
│       │       │
│       │       ├── deo/            # DEO pages
│       │       │   ├── page.tsx
│       │       │   ├── courses/
│       │       │   ├── faculty/
│       │       │   ├── programs/
│       │       │   ├── rooms/
│       │       │   ├── generate/
│       │       │   ├── timetables/
│       │       │   └── schedule/
│       │       │
│       │       ├── faculty/         # Faculty pages
│       │       │   ├── page.tsx
│       │       │   └── timetable/   # Personal timetable
│       │       │
│       │       └── student/        # Student pages
│       │           ├── page.tsx
│       │           └── timetable/
│       │
│       ├── components/
│       │   ├── ui/               # UI primitives
│       │   │   ├── button.tsx
│       │   │   ├── card.tsx
│       │   │   ├── input.tsx
│       │   │   ├── label.tsx
│       │   │   ├── select.tsx
│       │   │   ├── dialog.tsx
│       │   │   ├── toast.tsx
│       │   │   ├── tabs.tsx
│       │   │   ├── textarea.tsx
│       │   │   └── badge.tsx
│       │   │
│       │   ├── Sidebar.tsx         # Navigation sidebar
│       │   ├── TimetableGrid.tsx    # Grid view
│       │   ├── TimetableListView.tsx # List view
│       │   └── AIChatbot.tsx      # AI chat component
│       │
│       ├── context/
│       │   └── AuthContext.tsx    # Authentication context
│       │
│       └── lib/
│           ├── api.ts             # API client & functions
│           └── utils.ts           # Utility functions
│
└── assets/                        # UML & diagrams
    ├── SystemArchitecture.png
    ├── ERD.png
    ├── classDiagram.png
    ├── frontend-component-diag.png
    ├── backend-component-diag.png
    ├── SequenceDiagram-GeneticALgo.png
    └── ...
```

---

## 6. Getting Started

### 6.1 Prerequisites

| Requirement | Minimum Version |
|------------|---------------|
| **Node.js** | 18.x or higher |
| **npm** | 9.x or higher |
| **Python** | 3.11 or higher |
| **MongoDB** | 4.4 or higher (local or Atlas) |

### 6.2 Installation

#### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/IntelliScheduler.git
cd IntelliScheduler
```

#### Step 2: Backend Setup

```bash
# Navigate to backend
cd backend-fastapi

# Create virtual environment (optional but recommended)
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
copy .env.example .env
# Edit .env with your settings
```

#### Step 3: Frontend Setup

```bash
# Navigate to frontend
cd ../frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### 6.3 Environment Configuration

Create a `.env` file in `backend-fastapi/`:

```env
# Project Settings
PROJECT_NAME=IntelliScheduler
SECRET_KEY=your-super-secret-key-change-this-in-production
ACCESS_TOKEN_EXPIRE_MINUTES=5760  # 8 days

# MongoDB (local)
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=timetable_db

# MongoDB Atlas (alternative)
# MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/?retryWrites=true&w=majority

# Groq AI (optional but required for AI features)
GROQ_API_KEY=your-groq-api-key

# Frontend CORS
BACKEND_CORS_ORIGINS=["http://localhost:3000"]
```

### 6.4 Running the Application

#### Backend

```bash
cd backend-fastapi
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### Frontend

```bash
cd frontend
npm run dev
```

#### Access Points

| Service | URL |
|--------|-----|
| **Frontend** | http://localhost:3000 |
| **Backend API** | http://localhost:8000 |
| **API Docs** | http://localhost:8000/docs |
| **API Redoc** | http://localhost:8000/redoc |

---

## 7. API Endpoints

### 7.1 Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| POST | `/api/v1/login/access-token` | OAuth2 token login | No |
| POST | `/api/v1/login` | JSON-based login | No |
| GET | `/api/v1/users/me` | Get current user | Yes |
| POST | `/api/v1/users/signup` | Create new user | No |

### 7.2 User Management

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/user-management/users` | List all users | Admin |
| POST | `/api/v1/user-management/create-users` | Bulk create from Excel | Admin |
| DELETE | `/api/v1/user-management/users/{user_id}` | Delete user | Admin |

### 7.3 Programs

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/programs/` | List programs | Yes |
| POST | `/api/v1/programs/` | Create program | Admin |
| DELETE | `/api/v1/programs/{id}` | Delete program | Admin |
| POST | `/api/v1/programs/{id}/batches` | Add batch | Admin |
| DELETE | `/api/v1/programs/{id}/batches/{batch_id}` | Delete batch | Admin |
| GET | `/api/v1/programs/semesters` | List semesters | Yes |
| POST | `/api/v1/programs/semesters` | Create semester | Admin |
| DELETE | `/api/v1/programs/semesters/{id}` | Delete semester | Admin |
| POST | `/api/v1/programs/{id}/batches/{batch_id}/sections` | Add section | Admin |
| GET | `/api/v1/programs/{id}/batches/{batch_id}/sections` | List sections | Yes |
| DELETE | `/api/v1/programs/{id}/batches/{batch_id}/sections/{section_id}` | Delete section | Admin |

### 7.4 Courses

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/courses/` | List courses | Yes |
| POST | `/api/v1/courses/` | Create course | Admin |
| GET | `/api/v1/courses/{id}` | Get course | Yes |
| DELETE | `/api/v1/courses/{id}` | Delete course | Admin |

### 7.5 Faculty

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/faculty/` | List faculty | Yes |
| POST | `/api/v1/faculty/` | Create faculty | Admin |
| PUT | `/api/v1/faculty/{id}` | Update faculty | Admin |
| DELETE | `/api/v1/faculty/{id}` | Delete faculty | Admin |
| GET | `/api/v1/faculty/me/timetable` | Get my timetable | Faculty |

### 7.6 Infrastructure (Rooms)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/infrastructure/` | List rooms | Yes |
| POST | `/api/v1/infrastructure/` | Create room | Admin |
| DELETE | `/api/v1/infrastructure/{id}` | Delete room | Admin |

### 7.7 Timetables

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/timetables/` | List timetables | Yes |
| POST | `/api/v1/timetables/generate` | Generate timetable | Admin |
| GET | `/api/v1/timetables/{id}` | Get timetable | Yes |
| PATCH | `/api/v1/timetables/{id}` | Update entry | Admin |
| DELETE | `/api/v1/timetables/{id}` | Delete timetable | Admin |
| POST | `/api/v1/timetables/simulate` | Run simulation | Admin |

### 7.8 Schedule Configuration

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| GET | `/api/v1/timetables/schedule-configs/` | List configs | Yes |
| POST | `/api/v1/timetables/schedule-configs/` | Create config | Admin |
| PUT | `/api/v1/timetables/schedule-configs/{id}` | Update config | Admin |
| DELETE | `/api/v1/timetables/schedule-configs/{id}` | Delete config | Admin |
| GET | `/api/v1/timetables/schedule-configs/by-semester/{semester_id}` | Get by semester | Yes |

### 7.9 AI Features

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|--------------|
| POST | `/api/v1/ai/chat` | Chat with AI | Yes |
| POST | `/api/v1/ai/analyze` | Analyze timetable | Yes |
| GET | `/api/v1/ai/insights` | Get dashboard insights | Yes |

---

## 8. Data Models

### 8.1 User Model

```python
class User(Document):
    email: str                    # Unique email
    hashed_password: str        # Bcrypt hashed
    full_name: Optional[str]    # Full name
    role: str                 # admin, faculty, student, deo
    is_active: bool            # Account status
    created_at: datetime       # Creation timestamp
```

### 8.2 Program Model

```python
class Program(Document):
    name: str              # e.g., "B.Tech Computer Science"
    code: str              # e.g., "BTCS"
    type: str              # UG, PG, FYUP, ITE
    duration_years: int     # e.g., 4
    batches: List[Link[Batch]]

class Batch(Document):
    name: str                  # e.g., "2024-2028"
    start_year: int            # e.g., 2024
    end_year: int              # e.g., 2028
    current_semester: Optional[Link[Semester]]
    sections: List[Link[Section]]

class Semester(Document):
    name: str           # e.g., "Sem 1"
    number: int         # e.g., 1
    is_active: bool     # Active status

class Section(Document):
    name: str           # e.g., "A"
    student_count: int  # Number of students
```

### 8.3 Course Model

```python
class Course(Document):
    code: str          # e.g., "CS101"
    name: str        # e.g., "Data Structures"
    credits: int      # Credit hours
    type: str        # Major, Minor, Value-Added, etc.
    components: CourseComponent  # L-T-P structure
    
    # Relations
    program: Optional[Link[Program]]
    semester: Optional[Link[Semester]]
    is_elective: bool

class CourseComponent(BaseModel):
    lecture: int      # Lecture hours per week
    tutorial: int     # Tutorial hours per week
    practical: int   # Practical/Lab hours per week
```

### 8.4 Faculty Model

```python
class Faculty(Document):
    name: str                    # e.g., "Dr. John Smith"
    email: EmailStr             # Email address
    department: str            # Department
    designation: str          # Professor, Assistant Professor, etc.
    
    # Workload Constraints
    max_load_hours: int        # Maximum teaching hours
    current_load_hours: int    # Current load
    
    # Expertise
    can_teach: List[Link[Course]]  # Courses faculty can teach
    
    # Availability
    busy_slots: List[TimeSlot]  # Predefined busy slots
```

### 8.5 Room Model

```python
class Room(Document):
    name: str          # e.g., "Room 101"
    capacity: int      # Seating capacity
    type: str        # Lecture, Lab, Seminar
    features: List[str] # Projector, Computers, etc.
```

### 8.6 Timetable Model

```python
class Timetable(Document):
    program: Link[Program]
    batch: Link[Batch]
    semester: Link[Semester]
    section: Optional[Link[Section]]
    
    entries: List[TimetableEntry]
    
    is_draft: bool          # Draft vs Published
    created_at: datetime   # Creation timestamp

class TimetableEntry(BaseModel):
    entry_id: str       # Unique entry ID
    day: str          # Monday, Tuesday, etc.
    period: int        # Period number (1-8)
    course_id: str     # Course reference
    course_name: str  # Course name
    faculty_id: str    # Faculty reference
    faculty_name: str  # Faculty name
    room_id: str      # Room reference
    room_name: str    # Room name
    batch_id: str     # Batch reference
    section_id: str   # Section reference
    section_name: str # Section name
```

### 8.7 Schedule Configuration

```python
class ScheduleConfig(Document):
    semester: Optional[Link[Semester]]
    name: str = "Default Schedule"
    start_time: str = "09:00"        # HH:MM format
    period_duration_minutes: int = 60  # Per period
    periods_per_day: int = 8            # Periods per day
    breaks: List[BreakSlot]              # Break slots
    working_days: List[str] = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]

class BreakSlot(BaseModel):
    after_period: int          # Period after which break occurs
    duration_minutes: int      # Break duration
    name: str               # e.g., "Lunch", "Tea Break"
```

### 8.8 Time Slot

```python
class TimeSlot(BaseModel):
    day: str              # e.g., "Monday"
    periods: List[int]    # e.g., [1, 2, 3]
```

---

## 9. User Roles & Permissions

| Role | Permissions |
|------|-----------|
| **Admin** | Full system control, manage all users, AI insights, generate timetables, CRUD all data |
| **DEO** | Data entry & management, add programs/courses, faculty, schedule configuration, generate timetables |
| **Faculty** | View personal timetable, Today's schedule view, AI chatbot access |
| **Student** | View assigned timetable, Section-wise schedule |

### 9.1 Role-Based Routing

| Role | Redirect After Login |
|------|------------------|
| admin | /admin |
| deo | /deo |
| faculty | /faculty |
| student | /student |

---

## 10. Genetic Algorithm

### 10.1 Algorithm Overview

IntelliScheduler uses a **Genetic Algorithm (GA)** to automatically generate optimized, conflict-free timetables. The GA mimics natural evolution through selection, crossover, and mutation.

### 10.2 Algorithm Parameters

| Parameter | Value | Description |
|-----------|-------|------------|
| Population Size | 150 | Number of candidate timetables per generation |
| Generations | 500 | Maximum evolution cycles |
| Mutation Rate | 0.35 | Probability of mutation |
| Elite Size | 6 | Best solutions preserved per generation |
| Tournament Size | 5 | Parent selection size |

### 10.3 Fitness Function

The fitness function evaluates each candidate timetable:

#### Hard Constraints (Heavy Penalties: -100 each)

- **Faculty Double-Booking** - Faculty scheduled in two places at once
- **Faculty Busy Slot** - Class scheduled in faculty's unavailable time
- **Room Double-Booking** - Room used by two classes simultaneously
- **Section Double-Booking** - Student batch in two classes at once

#### Soft Constraints (Light Penalties: -10 to -3 each)

- **Room Type Mismatch** - Practical in non-lab room
- **Gap Penalty** - Large gaps in student schedules
- **Consecutive Overload** - More than 4 consecutive classes
- **Day Imbalance** - Uneven class distribution across days

### 10.4 Algorithm Steps

```
1. Initialize Population
   - Create 150 random timetables
   - Smart slot assignment (batch/faculty/room aware)

2. Evaluate Fitness
   - For each chromosome:
     - Count hard conflicts (faculty, room, batch double-booking)
     - Count soft conflicts (gaps, consecutive, room type)
     - Calculate fitness score

3. Selection (Tournament)
   - Select 5 random chromosomes
   - Return the best

4. Crossover (Uniform)
   - For each gene, randomly pick from parent1 or parent2

5. Mutation (35% chance per chromosome)
   - Strategy 1 (45%): Move to different valid time slot
   - Strategy 2 (25%): Change room (fix type mismatch)
   - Strategy 3 (20%): Change faculty (if overloaded)
   - Strategy 4 (10%): Swap two genes' time slots

6. Elite Preservation
   - Keep top 6 fittest unchanged

7. Termination
   - Perfect solution found (fitness >= 0)
   - Max generations reached (500)
   - Convergence (30 generations no improvement)

8. Return Best
   - Map genes to TimetableEntry
   - Save to MongoDB
```

---

## 11. AI Features

### 11.1 IntelliScheduler AI

Powered by **Groq Cloud API** using `llama-3.3-70b-versatile` model.

#### Features

- **Natural Language Chat** - Ask questions about schedules
- **Timetable Analysis** - Quality reports on generated timetables
- **Dashboard Insights** - Smart suggestions for administrators

### 11.2 AI Chat Example Questions

```
- "What classes does Dr. Kumar have on Monday?"
- "Which rooms are free during period 3?"
- "Show me the faculty workload distribution"
- "What are the busiest days for Section A?"
```

### 11.3 Timetable Analysis Report

The AI generates comprehensive quality reports covering:

1. **Faculty Workload** - Balance across faculty members
2. **Room Utilization** - Efficiency of room usage
3. **Day Distribution** - Evenness across the week
4. **Student Experience** - Gaps and consecutive classes
5. **Suggestions** - 3-5 actionable improvements

---

## 12. Frontend Dashboard

### 12.1 Admin Dashboard

Components:
- **Statistics Cards** - Programs, courses, faculty, rooms, timetables count
- **AI Insights Panel** - Smart suggestions with priority indicators
- **Quick Actions** - Generate, view, export operations

### 12.2 DEO Dashboard

Features:
- Data entry and management
- Timetable generation
- View all timetables

### 12.3 Faculty Dashboard

Features:
- Today's schedule view
- Full week timetable
- Day-highlighted schedule

### 12.4 Student Dashboard

Features:
- View assigned timetable
- Section-wise schedule
- Weekly view

---

## 13. Export Functionality

### 13.1 Export Formats

| Format | Method | Library |
|--------|--------|---------|
| **PDF** | `ExportService.to_pdf()` | ReportLab |
| **Excel** | `ExportService.to_excel()` | pandas + openpyxl |

### 13.2 Export Content

- **Raw Data Sheet** - All timetable entries
- **Grid View Sheet** - Day × Period pivot table

---

## 14. Configuration

### 14.1 Schedule Settings

Configure per semester:
- Start time
- Period duration (minutes)
- Periods per day
- Break slots (tea, lunch)
- Working days

### 14.2 Faculty Constraints

Faculty can define:
- Maximum load hours
- Busy time slots (meetings, committees)
- Courses they can teach

### 14.3 Room Types

- **Lecture** - Regular classroom
- **Lab** - Computer/ Science lab
- **Seminar** - Presentation room

---

## 15. Deployment

### 15.1 Development Mode

```bash
# Backend
cd backend-fastapi
uvicorn main:app --reload

# Frontend
cd frontend
npm run dev
```

### 15.2 Production Build

```bash
# Frontend
cd frontend
npm run build
npm start

# Backend (with gunicorn)
cd backend-fastapi
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker
```

### 15.3 Docker Deployment (Coming Soon)

Docker Compose configuration for easy deployment.

---

## 16. Troubleshooting

### 16.1 Common Issues

| Issue | Solution |
|-------|----------|
| MongoDB Connection Error | Check MONGODB_URI in .env |
| CORS Error | Add frontend URL to BACKEND_CORS_ORIGINS |
| JWT Error | Check SECRET_KEY matches frontend |
| No courses found | Add courses with program & semester |
| No faculty found | Add faculty with expertise |
| Generation fails | Ensure courses, faculty, rooms exist |
| AI not working | Check GROQ_API_KEY in .env |

### 16.2 Logs

Backend logs are in console with uvicorn. Check for error messages.

---

## 17. Contributing

Contributions welcome! Please create an issue or pull request.

### Development Workflow

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with local backend/frontend
5. Submit a pull request

---

## 18. License

MIT License - See LICENSE file for details.

---

## Screenshots

See the `assets/` folder for system diagrams and screenshots.

---

## Contact

For questions or support, please open an issue on GitHub.

---

<p align="center">
  <strong>Built with ❤️ for Educational Institutions</strong>
</p>