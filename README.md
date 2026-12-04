# Navis Asset — Backend API

REST API for the Navis Asset website, built with Django REST Framework. It serves the site's content (news, FAQ, partners, customer reviews) and accepts client applications for crypto wallet recovery.

![Python](https://img.shields.io/badge/Python-3.12-0D1117?style=flat-square&logo=python)
![Django](https://img.shields.io/badge/Django-5.2-0D1117?style=flat-square&logo=django)
![DRF](https://img.shields.io/badge/Django_REST_Framework-3.14-0D1117?style=flat-square&logo=django)
![JWT](https://img.shields.io/badge/Auth-JWT-0D1117?style=flat-square&logo=jsonwebtokens)
![OpenAPI](https://img.shields.io/badge/Docs-OpenAPI_%2F_Swagger-0D1117?style=flat-square&logo=swagger)

## Features

- **Content API** for the frontend: news with images, FAQ, partners with logos, customer reviews.
- **Client applications**: a form endpoint that stores contact details, country, wallet type, recovery method and wallet volume.
- **User accounts**: registration and JWT authentication (access and refresh tokens).
- **Admin panel** to manage all content and review applications.
- **Interactive docs**: Swagger UI and ReDoc generated from the code with drf-spectacular.
- **Media uploads** for news images and partner logos.

## API

Full interactive documentation runs at `/api/docs/` (Swagger UI) and `/api/redoc/` (ReDoc). The OpenAPI schema is at `/api/schema/`.

| Area | Endpoints |
| :--- | :--- |
| News | `GET /api/news-list/` · `GET /api/news-detail/<id>/` |
| FAQ | `GET /api/faq-list/` · `GET /api/faq-detail/<id>/` |
| Partners | `GET /api/partner-list/` · `GET /api/partner-detail/<id>/` |
| Reviews | `GET /api/feedback-list/` · `GET /api/feedback-detail/<id>/` |
| Applications | `POST /api/application-create/` · `GET /api/application-list/` · `GET /api/application-detail/<id>/` |
| Auth | `POST /auth/register/` · `POST /api/token/` · `POST /api/token/refresh/` |

Example application request:

```bash
curl -s -X POST localhost:8000/api/application-create/ \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Aibek", "surname": "Usenov", "country": "KG",
        "email": "aibek@example.com", "phone": "+996700000000",
        "recovery_types": "Через резервную копию",
        "wallet_type": "hardware", "wallet_volume": "1500.00",
        "agreement": true
      }'
```

Register and get a token:

```bash
curl -s -X POST localhost:8000/auth/register/ -H "Content-Type: application/json" \
  -d '{"username": "demo", "email": "demo@example.com", "password": "Str0ng-pass-123", "password2": "Str0ng-pass-123"}'

curl -s -X POST localhost:8000/api/token/ -H "Content-Type: application/json" \
  -d '{"username": "demo", "password": "Str0ng-pass-123"}'
# {"refresh": "…", "access": "…"}
```

## Data model

| Model | Fields |
| :--- | :--- |
| `News` | title, content, date, image |
| `FAQ` | question, answer |
| `Partner` | name, logo image |
| `Feedback` | user name, rating, text, date |
| `Application` | name, surname, country, email, phone, recovery method, wallet type, wallet volume, consent flag |
| `User` | custom user model based on Django's `AbstractUser` |

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd core
python manage.py migrate
python manage.py createsuperuser   # for /admin/
python manage.py runserver
```

Then open:

- API docs: http://localhost:8000/api/docs/
- Admin panel: http://localhost:8000/admin/

Uploaded images are stored in `core/media/` and served by Django while `DEBUG` is on.

## Project structure

```text
core/
  core/             Django project: settings, root URLs, WSGI/ASGI
  main/             Content and applications: models, serializers, views, URLs
  users/            Custom user model and registration
  media/            Uploaded images (news, partners)
  manage.py
requirements.txt    Pinned dependencies
```

## Tech stack

Django 5.2 · Django REST Framework · Simple JWT · drf-spectacular · django-countries · django-cors-headers · Pillow · Gunicorn · SQLite

## Author

Atambek Abdisalamov · [GitHub](https://github.com/Atambek07)
