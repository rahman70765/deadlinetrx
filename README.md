Deadline Tracker
A small web app I built to keep track of assignment deadlines. You sign up,
log in, add your deadlines, and tick them off when they're done. It marks
anything overdue in red so you can't pretend you didn't see it.
Live URL: https://deadlinetrx.onrender.com  (replace after deploying)
Author: Abdul Rahman prn- 2030321014
Why I picked this
I kept missing deadlines because they were scattered across WhatsApp groups,
the LMS and my own notes. I wanted one simple place to see them all, sorted by
date.
How it shows SaaS and PaaS
SaaS: the app is software delivered over the internet. Nobody installs
anything, they just open the URL in a browser. It's multi-user: every account
has its own login, and the database queries always filter by `user_id`, so one
person can never see or change another person's tasks.
PaaS: I didn't set up or manage a server. I pushed my code to GitHub and
Render built it, installed the packages from `requirements.txt`, ran it with
gunicorn and gave me a public HTTPS URL. I only worry about the code, the
platform handles the servers.
Tech used
Python 3 + Flask (backend and routing)
SQLite (database)
Jinja2 templates with plain HTML/CSS (frontend)
Werkzeug for password hashing (passwords are never stored as plain text)
gunicorn as the production server
Project structure
```
app.py              routes, database setup, login logic
templates/          HTML pages (base, login, register, dashboard)
requirements.txt    packages Render installs
Procfile            tells the platform how to start the app
```
Running it on your own computer
```bash
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Then open http://127.0.0.1:5000
Deploying to Render
Push this folder to a new GitHub repository.
On render.com, click New > Web Service and connect the repo.
Settings:
Build command: `pip install -r requirements.txt`
Start command: `gunicorn app:app`
Under Environment, add `SECRET_KEY` with any long random string.
Click Deploy. When it finishes, Render shows the public URL.
Known limitations
On Render's free plan the disk is wiped on every redeploy, so the SQLite data
resets. For real use I'd switch to Render's PostgreSQL.
No password reset or email reminders yet.
No CSRF protection on forms. I'd add Flask-WTF next.
Features I'd add next
Email or notification reminders
Edit existing tasks
Filter by course
