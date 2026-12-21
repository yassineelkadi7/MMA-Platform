# 🥋 MMA Fighting Platform

![Django](https://img.shields.io/badge/Django-5.2-green) ![Python](https://img.shields.io/badge/Python-3.11%2B-blue) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple) ![Leaflet](https://img.shields.io/badge/Leaflet-OpenStreetMap-brightgreen)

## 📌 Overview

**MMA Fighting Platform** is an all-in-one Django web application for MMA enthusiasts. It brings together MMA news, an event calendar, an AI training assistant, a round stopwatch, a fighter search and a map of nearby gyms, with full administration of users and articles.

Built with **Django**, **Bootstrap**, **Leaflet** and several external APIs (GNews, Groq, SportsData.io, OpenStreetMap/Overpass), it serves three kinds of users: amateurs, coaches and administrators.

---

## ✨ Features

| Module | Description |
|--------|-------------|
| 📰 **MMA News** | Latest MMA articles fetched from GNews (NewsAPI as fallback) and refreshed in the background. Admins can hide or show articles. |
| 🤖 **AI Assistant** | Chat with a Llama model (via Groq) about training, nutrition and fight preparation. Logged-in users can also generate training programs and download them as PDF. |
| 🗓️ **Events Calendar** | Upcoming MMA events from SportsData.io, event details and fight cards, with a countdown to the next event. |
| 🔍 **Fighter Search** | Search fighters by name and view their record (W-L-D), weight class, nationality and fighting style. |
| ⏱️ **Training Stopwatch** | Start/stop/reset timer for tracking rounds. |
| 📍 **Nearby Gyms** | Map (Leaflet + Overpass API) of MMA and fitness gyms within 10 km of your location. |
| 👤 **User Roles** | Amateur, Coach and Admin roles, managed in the Django admin. |
| 🛠️ **Administration** | Suspend users (their sessions are invalidated), change roles, moderate articles, and monitor external API calls on an API dashboard. |

---

## 🧰 Tech Stack

- **Backend**: Django 5.2 (Python), django-environ, WhiteNoise
- **Background jobs**: APScheduler (development); Celery + Redis ready for production
- **Frontend**: HTML5, Bootstrap 5, CSS, JavaScript
- **Database**: SQLite in development, PostgreSQL supported via `DATABASE_URL`
- **PDF generation**: pdflatex, with WeasyPrint as fallback
- **APIs**:
  - [GNews](https://gnews.io/) – news articles (fallback: [NewsAPI](https://newsapi.org/))
  - [Groq](https://console.groq.com/) – Llama LLM for the AI assistant
  - [SportsData.io](https://sportsdata.io/) – MMA events and fighters
  - [Overpass API](https://overpass-api.de/) + [OpenStreetMap](https://www.openstreetmap.org/) – gym locations
- **Mapping**: Leaflet.js
- **Tests**: pytest + pytest-django + Hypothesis (Python), Jest (JavaScript)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- pip and a virtual environment
- Node.js (only to run the JavaScript tests)
- Optional: a LaTeX distribution providing `pdflatex` for PDF training programs (WeasyPrint is used otherwise)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yassineelkadi7/MMA-Platform.git
   cd MMA-Platform
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install the dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure the environment**

   Copy `.env.example` to `.env` and fill in your own values:
   ```bash
   cp .env.example .env        # Windows: copy .env.example .env
   ```

   | Variable | Purpose |
   |----------|---------|
   | `SECRET_KEY` | Django secret key |
   | `DEBUG` | `True` for local development |
   | `ALLOWED_HOSTS` | Comma-separated host names |
   | `DATABASE_URL` | Optional; defaults to SQLite |
   | `GNEWS_API_KEY` | GNews key for the news feed |
   | `NEWS_API_KEY` | Optional NewsAPI fallback |
   | `GROQ_API_KEY` | Groq key for the AI assistant |
   | `GROQ_MODEL` | Default `llama-3.3-70b-versatile` |
   | `SPORTS_API_KEY` | SportsData.io key for events and fighters |

   > ⚠️ Never commit your `.env` file: it contains your secret keys.

5. **Apply the migrations and create an admin account**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **(Optional) Load sample data**
   ```bash
   python manage.py seed_sample_data   # sample articles, events and fights
   python manage.py fetch_news         # fetch real articles from the news API
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```
   Open <http://127.0.0.1:8000/>.

---

## 🗺️ Main Pages

| URL | Page |
|-----|------|
| `/` | Home |
| `/news/` | MMA news |
| `/events/calendar/` | Event calendar |
| `/events/fighters/` | Fighter search |
| `/training/` | Stopwatch |
| `/ai/chat/` | AI assistant |
| `/ai/generate-program/` | Training program generator |
| `/accounts/register/`, `/accounts/login/` | Sign up / log in |
| `/admin/` | Django admin |
| `/admin/api-monitor/` | API call monitoring dashboard |

---

## 🧪 Tests

```bash
# Python tests
pytest

# JavaScript tests
npm install
npm test
```

---

## 📁 Project Structure

```
MMA-Platform/
├── apps/
│   ├── accounts/       # custom User model, roles, registration, suspension
│   ├── ai_assistant/   # Groq chat, training programs, PDF export
│   ├── core/           # home page, API call logs, admin dashboard
│   ├── events/         # events, fights, fighters, weight classes
│   ├── news/           # articles, news API client, scheduled fetching
│   └── training/       # stopwatch
├── mma_platform/
│   └── settings/       # base.py, development.py, production.py
├── static/js/          # calendar, countdown, stopwatch (+ Jest tests)
├── templates/
├── manage.py
└── requirements.txt
```

`manage.py` uses `mma_platform.settings.development`; `wsgi.py` uses `mma_platform.settings.production`.
