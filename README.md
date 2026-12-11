README.md - Complete Project Documentation
Markdown

# 🔗 OneLink — All Important Links in One Place

> A professional link directory portal built with Django + PostgreSQL.
> Organize, discover, and access all important government, information,
> and service links from one central place.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)
![Django](https://img.shields.io/badge/Django-4.2-green?style=flat-square&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=flat-square&logo=postgresql)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple?style=flat-square&logo=bootstrap)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Local Development Setup](#local-development-setup)
- [Database Setup](#database-setup)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [Admin Portal](#admin-portal)
- [Deployment](#deployment)
- [How It Works](#how-it-works)
- [CSV Import/Export](#csv-importexport)
- [PWA Support](#pwa-support)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)

---

## 🌐 Overview

**OneLink** is a full-stack web application that serves as a centralized
directory of important links — government portals, information services,
utility websites, and more.

Users can:
- Browse and search links by category, tag, or keyword
- Bookmark favorite links (session-based)
- Rate and report links
- View most popular and recently added links
- Install as a PWA (Progressive Web App)

Admins can:
- Add, edit, delete categories and links
- Tag links with multiple tags
- Pin featured links
- Import links via CSV
- Export all data
- View click analytics
- Manage user reports and feedback


---

## 💻 Local Development Setup

### Prerequisites


✓ Python 3.11+ installed
✓ Git installed
✓ VS Code (recommended)
Step 1 — Clone the Repository

git clone https://github.com/yourusername/OneLink.git
cd OneLink
Step 2 — Create Virtual Environment


# Create
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# You should see (venv) in your terminal
Step 3 — Install Dependencies

pip install -r requirements.txt
Step 4 — Run Migrations (Creates db.sqlite3)

# Make sure DATABASE_URL is NOT set
# Windows:
set DATABASE_URL=

# Run migrations
python manage.py makemigrations core
python manage.py migrate
Step 5 — Create Admin User

python manage.py createsuperuser

# Fill in:
# Username: admin
# Email: admin@example.com
# Password: yourpassword
Step 6 — Run the Server

python manage.py runserver
Step 7 — Open in Browser
Public Site: http://127.0.0.1:8000/
Admin Login: http://127.0.0.1:8000/secret-admin-portal/
Django Admin: http://127.0.0.1:8000/django-admin/

---

## 🗃️ Database Setup

### Local Development (SQLite — Default)

No setup needed!
When DATABASE_URL is NOT set, Django automatically
uses SQLite and creates db.sqlite3 in the project root.
Production (PostgreSQL — Railway)
Create account at railway.app
New Project → Add PostgreSQL
Copy the PUBLIC connection URL:
postgresql://postgres:password@host:port/railway
Add as DATABASE_URL environment variable in Render


### How Django Chooses the Database

```python
# In settings.py:

DATABASE_URL = os.environ.get('DATABASE_URL')

if DATABASE_URL:
    # Production → Uses Railway PostgreSQL
    DATABASES = {'default': dj_database_url.config(...)}
else:
    # Local → Uses SQLite file
    DATABASES = {'default': {'ENGINE': 'sqlite3', 'NAME': BASE_DIR / 'db.sqlite3'}}
🔐 Environment Variables
Local Development
No .env file needed for basic local development.
SQLite is used automatically.

Optional .env for connecting to Railway DB locally:



```env
# .env (not committed to git)
DATABASE_URL=postgresql://postgres:pass@host:port/railway
DJANGO_DEBUG=True
DJANGO_SECRET_KEY=any-local-key
Production (Set in Render Dashboard)
┌──────────────────────────┬──────────────────────────────────────┐
│ Variable │ Value │
├──────────────────────────┼──────────────────────────────────────┤
│ DATABASE_URL │ postgresql://... (Railway public URL)│
│ DJANGO_SECRET_KEY │ generated secure key │
│ DJANGO_DEBUG │ False │
│ DJANGO_ALLOWED_HOSTS │ .onrender.com,link-portal.onrender.com│
│ PYTHON_VERSION │ 3.11.0 │
│ DJANGO_SUPERUSER_USERNAME│ admin │
│ DJANGO_SUPERUSER_EMAIL │ admin@example.com │
│ DJANGO_SUPERUSER_PASSWORD│ securepassword │
└──────────────────────────┴──────────────────────────────────────┘


### Generate a Secret Key

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
▶️ Running the Project
Daily Development Commands

# 1. Activate virtual environment
venv\Scripts\activate          # Windows
source venv/bin/activate       # Mac/Linux

# 2. Make sure local DB is used
set DATABASE_URL=              # Windows (clears Railway URL if set)

# 3. Run development server
python manage.py runserver

# 4. Open browser
# http://127.0.0.1:8000/

# 5. Stop server
# Press Ctrl + C
Database Commands

# Create new migration after model changes
python manage.py makemigrations core

# Apply migrations
python manage.py migrate

# Show migration status
python manage.py showmigrations

# Create superuser
python manage.py createsuperuser
Useful Utility Commands

# Check for broken links
python manage.py check_links

# Export data backup
python manage.py dumpdata core --indent 2 > backup.json

# Restore from backup
python manage.py loaddata backup.json

# Open Django shell
python manage.py shell

# Check for code issues
python manage.py check
🔑 Admin Portal
Access
URL: http://127.0.0.1:8000/secret-admin-portal/
(Hidden from public — direct URL access only)

Login: Use your superuser credentials

---

## 🚀 Deployment

### Architecture

GitHub Repo
    │
    │ git push (auto-trigger)
    ▼
Render.com (Web Server)
    │ Django App
    │ Gunicorn
    │ WhiteNoise (static files)
    │
    ▼
Railway.app (Database)
    │ PostgreSQL
    │ Public URL: thomas.proxy.rlwy.net
    └─────────────────────────────────
Step 1 — Push to GitHub

git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/OneLink.git
git branch -M main
git push -u origin main
Step 2 — Create Railway PostgreSQL
Go to railway.app → Login with GitHub
New Project → Add PostgreSQL
Copy the PUBLIC connection URL
(thomas.proxy.rlwy.net:PORT format)


### Step 3 — Deploy on Render

1. Go to render.com → New → Web Service
2. Connect your GitHub repo
3. Fill in settings:

   Name:          link-portal
   Branch:        main
   Runtime:       Python 3
   Build Command: ./build.sh
   Start Command: gunicorn linkportal.wsgi:application

4. Add Environment Variables (see table above)
5. Click "Create Web Service"
6. Wait 3-5 minutes for first deploy
Step 4 — Create Production Admin User
Option A: Via build.sh (automatic)
Add to Render environment variables:
DJANGO_SUPERUSER_USERNAME = admin
DJANGO_SUPERUSER_EMAIL = admin@example.com
DJANGO_SUPERUSER_PASSWORD = yourpassword

Option B: Via Render Shell
python manage.py createsuperuser

### Step 5 — Access Live Site

Public Site:  https://link-portal.onrender.com
Admin:        https://link-portal.onrender.com/secret-admin-portal/
build.sh (Runs on Every Deploy)

#!/usr/bin/env bash
set -o errexit
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py migrate
python manage.py createsuperuser --noinput || true
🌐 URL Structure
Public URLs:
┌─────────────────────────────────────┬──────────────────────────┐
│ URL │ View │
├─────────────────────────────────────┼──────────────────────────┤
│ / │ Homepage │
│ /go/<id>/ │ Track click + redirect │
│ /service/<slug>/ │ SEO service page │
│ /category/<slug>/ │ Category filter page │
│ /sitemap.xml │ Auto sitemap │
├─────────────────────────────────────┼──────────────────────────┤
│ API Endpoints: │ │
│ /api/suggest/?q= │ Auto-suggest (AJAX) │
│ /api/bookmark/<id>/ │ Toggle bookmark (POST) │
│ /api/rate/<id>/ │ Rate link (POST) │
│ /api/report/<id>/ │ Submit report (POST) │
│ /api/feedback/ │ Submit feedback (POST) │
│ /api/bookmarks/ │ Get bookmarks │
├─────────────────────────────────────┼──────────────────────────┤
│ Admin URLs (Hidden): │ │
│ /secret-admin-portal/ │ Admin login │
│ /secret-admin-portal/dashboard/ │ Admin dashboard │
│ /secret-admin-portal/logout/ │ Admin logout │
│ /secret-admin-portal/export-csv/ │ Export CSV │
│ /django-admin/ │ Django built-in admin │
└─────────────────────────────────────┴──────────────────────────┘
