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

## How to run it locally

You'll need Python 3.10+ and the Flutter SDK installed.

### 1. Start the Backend
First, set up your Python environment and start the API:
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Start the server
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8005
```
*(The backend runs on `http://localhost:8005`. Note: If you don't connect a MongoDB instance, it will fall back to using mock data in memory so the app doesn't crash.)*

### 2. Start the Frontend
In a new terminal window, serve the web app:
```bash
cd frontend
python3 -m http.server 3000
```
*(You can now access the web app at `http://localhost:3000`)*

### 3. Run the Mobile App
If you want to run the Flutter app:
```bash
cd mobile
flutter pub get
flutter run
```

---
*Project maintained for educational outreach and intervention tracking.*
*Built to make education accessible and inevitable.*
