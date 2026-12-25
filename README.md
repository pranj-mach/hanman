# Hanman

A personal accountability assistant: you give it your daily plan, it checks the time, and it nudges you on your iPhone and Mac when you skip something, eventually in a cloned version of my own voice.

## Plan

1. Server skeleton (FastAPI) ← done
2. SQLite database for tasks and check-ins
3. API: add a task, list today, mark done or skipped
4. Scheduler that checks every minute for late tasks
5. Push notifications to iPhone and Mac with ntfy
6. Spoken nudges in my own cloned voice (XTTS-v2)
7. Google Calendar and Gmail
8. Run 24/7 on a small cloud server

## Run it on a Mac

```bash
git clone https://github.com/pranj-mach/hanman.git
cd hanman
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Then open http://127.0.0.1:8000 (and http://127.0.0.1:8000/docs for the test page).

Voice recordings and model files are kept out of this repo on purpose.
