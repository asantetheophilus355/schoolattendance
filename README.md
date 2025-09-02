# Improved Student Attendance (Django)
Features:
- .env config via python-decouple
- Tailwind via CDN for UI
- Password reset via email (uses Django's built-in token flow)
- REST API endpoints with Token auth (DRF)
- Excel export (openpyxl) with First/Second semester sheets
- Default admin creation command: `python manage.py create_default_admin`

## Quick start (local testing - uses SQLite by default)
1. python -m venv venv
2. source venv/bin/activate  # Windows: venv\Scripts\activate
3. pip install -r requirements.txt
4. cp .env.sample .env  (edit .env to set SECRET_KEY and email settings)
5. python manage.py migrate
6. python manage.py create_default_admin
7. python manage.py runserver
Login at /login/ with default admin: ansantetheophilus055@gmail.com / Futuretech355

## Switching to PostgreSQL or external DB
- Set DATABASE_URL in .env to your postgres URL
- Install dj-database-url if necessary and update requirements

## Deploying to Render (short steps)
1. Push repo to GitHub.
2. Create a new Web Service on Render, connect GitHub repo.
3. Set Environment: PYTHON_VERSION, DATABASE_URL (if using managed DB), SECRET_KEY, EMAIL_* vars.
4. Build Command: pip install -r requirements.txt && python manage.py migrate && python manage.py create_default_admin
5. Start Command: gunicorn attendance_project.wsgi
"# schoolattendance" 
"# schoolattendance" 
