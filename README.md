# The School

A school/community platform built with Django in mid-2020: teachers create groups, share files and post updates, students join groups and comment.

## What it does

- Accounts with profiles (teacher or student) and email confirmation
- Groups: create, edit, delete, join, leave, remove members (some of it over Ajax)
- Files shared inside a group
- Posts with comments, likes and dislikes
- Simple blog and search
- A COVID-19 statistics page that reads a public API

## Stack

Django 3.0, SQLite (with a Postgres configuration in `settings.py`), Bootstrap 4, django-ckeditor, requests + BeautifulSoup.

## Running it

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Configuration is read from the environment: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, and `EMAIL_HOST_PASSWORD` for the optional email features.

## Note

This is a learning project from 2019-2020 and is kept as it was written. It was never finished or deployed, and there are no automated tests.
