# SheStays (formerly Girl-Dropout)

SheStays is a platform built to help track and prevent female students from dropping out of school. It uses data and machine learning to flag students who might be at risk, giving teachers and social workers a chance to step in before it's too late.

## What it does
- **Risk Analysis:** Looks at things like attendance, family income, and distance to school using a Random Forest model to predict if a student is at high, medium, or low risk of dropping out.
- **Alerts:** Automatically sends a Telegram message to the team when a student is flagged as high risk.
- **Management:** Let you register schools, manage classrooms, and keep track of student data.
- **Dashboard:** A web-based view to see dropout patterns and statistics across different districts.
- **Mobile app:** Includes a Flutter app so social workers can check data on the go.

## Tech Stack
- **Backend:** Python, FastAPI, Uvicorn, MongoDB
- **Machine Learning:** Scikit-Learn, Pandas
- **Frontend:** Vanilla HTML/JS/CSS
- **Mobile:** Flutter

## Project Status: 🔒 Final & Locked
This version of SheStays has been polished and **locked** with its premium dark-mode interface. The UI is robustly embedded to ensure it renders perfectly across any device and environment without further modifications needed.

## Quick Start (Out of the Box)
This repository is pre-configured and ready to run immediately.

### 1. Start the Backend
```bash
cd backend
source venv/bin/activate  # or activate your venv
python3 -m uvicorn main:app --reload --host 0.0.0.0 --port 8005
```
*(Runs on `http://localhost:8005`. Pre-configured with database credentials for instant access.)*

### 2. Start the Frontend
```bash
cd frontend
python3 -m http.server 3000
```
*(Access the locked premium dashboard at `http://localhost:3000`)*

### 3. Mobile App (Optional)
```bash
cd mobile
flutter run
```

---
*Project maintained for educational outreach and intervention tracking.*
*Built to make education accessible and inevitable.*
