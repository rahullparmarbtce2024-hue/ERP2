# College ERP - Backend API

FastAPI backend for College/University/Hostel Management System.

## Quick Start (Local)

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # Edit .env with your values
uvicorn app.main:app --reload
```

Visit: http://localhost:8000/api/docs

## Render.com Deployment

- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Python Version:** 3.11.9 (set in .python-version)

## Environment Variables (set on Render dashboard)

| Variable | Value |
|---|---|
| DATABASE_URL | postgresql://... (from Render PostgreSQL) |
| SECRET_KEY | any long random string |
| ALGORITHM | HS256 |
| ACCESS_TOKEN_EXPIRE_MINUTES | 60 |

## API Endpoints

| Method | URL | Description |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login |
| POST | /api/auth/send-otp | Send OTP |
| POST | /api/auth/verify-otp | Verify OTP |
| GET | /api/students/ | List students |
| POST | /api/students/ | Create student |
| GET | /api/attendance/student/{id} | Student attendance |
| POST | /api/attendance/mark | Mark attendance |
| GET | /api/fees/student/{id} | Student fees |
| GET | /api/admin/stats | Admin statistics |

## Roles
student | parent | faculty | mentor | warden | admin | super_admin | accountant | event_coordinator
