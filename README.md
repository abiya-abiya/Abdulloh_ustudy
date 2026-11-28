# Ustudy

A Django website for a learning center: courses, speakers (mentors), branches, news, and a "sign up for a free lesson" application form. The UI is in Uzbek.

## Features

- **Courses** — list and detail pages (format, duration, price, target audience, skills, image/video)
- **Speakers** — mentors, optionally linked to a course
- **Branches** — addresses with map coordinates
- **News** — published news with detail pages
- **Applications** — visitors submit name, phone, branch and course; staff track them in the admin
- **Admin panel** at `/admin/` for managing all content

## Tech stack

Python 3.14 · Django 6.1 · PostgreSQL · Gunicorn · Nginx · Docker Compose

## Project structure

```
config/      Django settings and root URLs
courses/     Courses app
page/        Home, about, contacts, news, speakers, branches, applications
templates/   HTML templates
static/      CSS, JS, images
nginx/       Nginx config
```

## Pages

| URL | Page |
|-----|------|
| `/` | Home |
| `/about-us/` | About us |
| `/contacts/` | Contacts |
| `/news/` | News |
| `/speakers/` | Speakers |
| `/list_branches/` | Branches |
| `/apply/` | Application form |
| `/courses/list_course/` | Course list |
| `/courses/detail_course/<id>/` | Course detail |
| `/admin/` | Admin panel |

## Run locally

Requires Python 3.14+ and a running PostgreSQL.

```bash
git clone git@github.com:abiya-abiya/Abdulloh_ustudy.git
cd Abdulloh_ustudy
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then fill in SECRET_KEY and DB_* values
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000.

## Run with Docker

```bash
cp .env.example .env          # set SECRET_KEY and DB_PASSWORD at minimum
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
```

The site is served by Nginx on port 80. Migrations and `collectstatic` run automatically on container start.

Useful commands:

```bash
docker compose ps             # service status
docker compose logs -f web    # Django logs
docker compose down           # stop (data volumes are kept)
```

> `docker compose down -v` also deletes the database, uploaded media and certificates.

### Environment variables

| Variable | Description |
|----------|-------------|
| `SECRET_KEY` | Django secret key (required) |
| `DEBUG` | `True` / `False` |
| `ALLOWED_HOSTS` | Comma-separated hosts |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL connection (`DB_HOST` is set to `db` automatically in Docker) |
| `CSRF_TRUSTED_ORIGINS` | Docker only, e.g. `https://example.com` |
| `NGINX_CONF` | Docker only: which `nginx/<name>.conf` to mount (default `http`) |

## Tests

```bash
python manage.py test
```
