# Master Time Table Portal

An academic scheduling application for organizing departments, semesters, subjects, faculty availability, classrooms and timetable generation. The portal provides role-oriented views and a scheduling engine rather than asking administrators to assemble every timetable manually.

**Status:** An academic full-stack project with implemented scheduling, account and export flows. Generated schedules require review; it is not presented as an institution-wide conflict-free solver.

**Public frontend:** [Master Time Table Portal](https://mastertimetable.vercel.app) returned HTTP 200 during documentation review. Hosted API and authenticated scheduling flows were not verified.

## Capabilities

- Create and maintain departments, subjects, faculty assignments, rooms and time slots.
- Capture faculty availability associated with department and semester.
- Generate timetables for individual department/semester combinations or generate multiple groups.
- Review department, faculty and master timetable views.
- Inspect workload/occupancy, check conflicts and edit individual entries.
- Export combined schedules as PDFs.
- Sign in using admin, HOD, faculty or student roles, with role-aware account management and portal navigation.

## Architecture

```mermaid
flowchart TD
    UI["React scheduling portal"] -->|Axios / REST| DRF["Django REST Framework"]
    DRF --> Auth["Token authentication and role checks"]
    Auth --> API["Viewsets and schedule operations"]
    API --> Engine["TimetableEngine"]
    API --> ORM["Django ORM"]
    Engine --> ORM
    ORM --> DB[("PostgreSQL or configured database")]
    API --> PDF["Combined PDF export"]
    PDF --> UI
```

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite 5, React Router, Axios, React Hot Toast |
| Backend | Python 3.11, Django 4.2, Django REST Framework |
| Data | Django ORM, PostgreSQL by default; MySQL client dependency is also included |
| Reports | ReportLab on the backend; jsPDF and AutoTable in the frontend |
| Deployment configuration | Gunicorn, WhiteNoise, Vercel SPA rewrites |

### Scheduling strategy

[TimetableEngine](backend/timetable/utils.py) reads the timetable's department and semester, skips break slots, maps subjects to assigned faculty and loads availability and classroom data. It places consecutive lab slots first, then theory sessions, and persists timetable entries and summary counts.

This is a heuristic implementation rather than a mathematical optimization solver. The current engine treats department timetables independently; it does not guarantee conflict-free faculty or room use across departments. Review global occupancy and incomplete schedule counts before publishing a generated timetable.

## Project structure

```text
backend/
├── manage.py
├── master_timetable/         Django settings, URLs, WSGI
├── timetable/
│   ├── models.py             Academic entities and timetable entries
│   ├── api_views.py          REST operations
│   ├── serializers.py        API serialization
│   ├── utils.py              TimetableEngine
│   ├── urls.py               API route registration
│   ├── migrations/           Database history
│   └── management/commands/  Development data setup
├── templates/                Legacy Django template views
└── requirements.txt
frontend/
├── src/api/                  Axios client and token handling
├── src/components/           Layout and timetable grid
├── src/pages/                Role dashboards and schedule screens
└── package.json
```

## Run locally

### 1. Backend

Use Python 3.11 (the repository pins 3.11.9), PostgreSQL and a dedicated development database. Install compatible native database-driver build dependencies if required by your OS; the requirements include both PostgreSQL and MySQL drivers.

From the repository root:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create `backend/.env` before migrating. The setting names below come from [settings.py](backend/master_timetable/settings.py); replace the example placeholders with your own local-only values.

```dotenv
SECRET_KEY=replace-with-a-fresh-development-secret
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DB_ENGINE=django.db.backends.postgresql
DB_NAME=timetable_dev
DB_USER=timetable_dev
DB_PASSWORD=replace-with-your-local-db-password
DB_HOST=localhost
DB_PORT=5432
DB_SSLMODE=disable
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
CORS_ALLOW_ALL=False
```

Create the PostgreSQL database and user separately. Then run:

```bash
python manage.py migrate
python manage.py check
python manage.py runserver
```

The local API is served at `http://127.0.0.1:8000/api/`. The development-data command adds example academic records and role users; inspect it carefully and use it only in a disposable local database with fresh credentials. Do not reuse sample accounts outside development.

### 2. Frontend

In another terminal, from the repository root:

```bash
cd frontend
npm ci
```

Create `frontend/.env.local` with the following API origin. The Axios client appends `/api`.

```dotenv
VITE_API_URL=http://127.0.0.1:8000
```

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Main API resources

[Django URL configuration](backend/timetable/urls.py) and [API views](backend/timetable/api_views.py) define the exact endpoints and payloads.

| Endpoint | Operation |
| --- | --- |
| `POST /api/auth/login/`, `/api/auth/logout/`; `GET /api/auth/me/` | Sign in, sign out, profile |
| `/api/departments/`, `/api/subjects/`, `/api/faculty/`, `/api/classrooms/` | Master data |
| `GET /api/timeslots/` | Time-slot listing |
| `/api/faculty-availability/`, `/api/faculty-assignments/` | Availability and teaching assignments |
| `POST /api/timetables/generate/`, `/api/timetables/generate_all/` | Generate department schedules |
| `/api/timetables/`, `/api/timetable-entries/:id/` | Timetable retrieval and entry operations |
| `/api/conflict-check/`, `/api/faculty-workload/`, `/api/timeslot-occupancy/` | Review scheduling constraints |
| `POST /api/timetables/export-pdf/` | Combined schedule PDF |

The frontend includes a DRF token in the Authorization header and uses client-side navigation guards. Authentication does not replace endpoint-level object and role authorization; verify those separately before a public deployment.

## Validation and deployment

```bash
# Backend, after local configuration
python manage.py check
python manage.py test

# Frontend
npm run build
```

The current project does not include a dedicated test suite or CI workflow; a successful Django system check is not evidence of schedule correctness. Test role restrictions, overlapping schedules, lab pairs, unavailable faculty and incomplete schedules, and verify PDF output using synthetic academic data.

[frontend/vercel.json](frontend/vercel.json) specifies the SPA build and fallback. [backend/Procfile](backend/Procfile) defines Gunicorn and a migration/static-collection release command. Deploy the frontend and backend independently, set explicit API/CORS origins and review migrations in staging. Use TLS, a unique signing key, restricted origins and valid production database credentials. Never deploy with development data or accounts.

## Author

[Preetham Gowda B](https://github.com/PreethamGowda-B)
