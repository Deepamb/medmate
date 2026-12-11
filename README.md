# MedMate: Medicine Reminder and Expiry Tracker

MedMate helps people remember their medicines. Users add medicines and schedules, get reminders on Telegram,
and mark each dose as taken or skipped. A linked caregiver is alerted when a dose is missed.

> MedMate is a reminder tool. It does not give medical advice, recommend doses or check drug interactions.

## Features
- Register and log in (bcrypt password hashing, JWT tokens)
- Add, edit and delete medicines; each user only sees their own data
- Schedules that create one dose per day; times stored in UTC and shown in the user's time zone
- Duplicate and overlapping schedules are rejected
- Background scheduler (APScheduler): each reminder is sent once, and a caregiver is alerted if a dose is missed for 30 minutes
- Reminders sent through the Telegram Bot API
- Expiry and low-stock alerts, and a weekly adherence report
- Simple web interface (HTML, CSS, JavaScript)

## Tech stack
Python, FastAPI, SQLAlchemy, PostgreSQL (hosted on Neon), JWT, bcrypt, APScheduler, Telegram Bot API, HTML/CSS/JavaScript, pytest

## Run locally
1. Create and activate a virtual environment, then install the libraries:

        python -m venv venv
        venv\Scripts\activate
        pip install -r requirements.txt

2. Create a `.env` file in the project folder:

        SECRET_KEY=a-long-random-string-of-32-or-more-characters
        DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
        TELEGRAM_BOT_TOKEN=your-bot-token        # optional

   If `DATABASE_URL` is not set, the app falls back to a local SQLite file, which is handy for quick tries.

3. Start the server:

        uvicorn app.main:app --reload

Open http://127.0.0.1:8000 for the app and http://127.0.0.1:8000/docs for the API.

## Telegram reminders (optional)
1. Create a bot with @BotFather and put its token in `.env` as `TELEGRAM_BOT_TOKEN`.
2. Send any message to your bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your chat ID.
3. Save the chat ID under Settings in the app.

Without a token, reminders are printed in the server console instead.

## Tests

    python -m pytest

**Last run: 3 passed.** The tests use a temporary SQLite database, so they do not touch your real data.

| What is tested | Why it matters |
|---|---|
| Register, log in, wrong password, missing token | Login and protected routes behave correctly |
| Users cannot see each other's medicines | Per-user data isolation (404 for someone else's record) |
| Schedule creates a dose, marking it taken lowers the tablet count | The core reminder workflow |

## Project structure
- `app/` : API routes, models, authentication, scheduler and notifications
- `static/index.html` : the web interface
- `tests/` : pytest tests

## Limitations and possible improvements
- The scheduler runs inside the web app, so on a host that sleeps, reminders pause. A separate worker (for example Celery) would fix this
- The tests use SQLite while the app runs on PostgreSQL
- Tables are created with `create_all`; Alembic migrations would be the next step
- Ideas: email reminders, rate limiting, Docker and a hosted demo