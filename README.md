# my_resume_website

A simple Django resume site that renders a static resume-style homepage from the `base` app.

Quick start (Windows PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate
pip install django
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ to view the homepage. Admin is at `/admin/` (use `python manage.py createsuperuser` to create a user).

Notes:

- Django app: `base` (templates in `base/templates`, static resources in `base/static`).
- Uses SQLite (`db.sqlite3`) for development.
