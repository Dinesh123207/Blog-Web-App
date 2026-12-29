<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Blog-Web-App — Project Banner" />
</p>

# Blog Web Application (Flask)

## Detailed Summary

Dynamic blogging web application built with **Flask 1.1.2**, SQLAlchemy ORM, Flask-Migrate, Flask-WTF forms, Flask-Mail, Bootstrap HTML/CSS templates, and JSON configuration (`info.json`). Configured for local PostgreSQL or Heroku deployment (`Procfile`, `runtime.txt`, `gunicorn`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  USER["Browser (HTML / CSS / Bootstrap)"] --> GUNI["Gunicorn / Flask (blog.py)"]
  GUNI --> WTF["Flask-WTF Forms & Session"]
  GUNI --> MAIL["Flask-Mail Notifications"]
  GUNI --> ORM["Flask-SQLAlchemy + Flask-Migrate"]
  ORM --> DB["PostgreSQL Database"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Configure DB & mail parameters in info.json"] --> B["2. Initialize schema with Flask-Migrate"]
  B --> C["3. Readers browse posts rendered via Jinja2 templates"]
  C --> D["4. Authors submit/edit posts validated by WTForms"]
  D --> E["5. Changes persisted to PostgreSQL via SQLAlchemy"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python, Flask 1.1.2, Gunicorn, Werkzeug |
| **Database & ORM** | PostgreSQL, SQLAlchemy 1.3, Flask-SQLAlchemy, Flask-Migrate |
| **Forms & Mail** | Flask-WTF, WTForms, Flask-Mail, Flask-Session |
| **Frontend** | HTML, CSS, JavaScript, Bootstrap, Jinja2 |

## Getting Started

Update `info.json` with your PostgreSQL/SMTP values, install `requirements.txt`, migrate DB, and run `python blog.py`.
