# StudyPlanner - upload a PDF timetable, get a smart 2-hour-a-day study plan

Django + PostgreSQL (SQLite fallback). A student uploads their school timetable as a PDF; StudyPlanner reads the lessons,
finds the free time around them and builds a weekly plan (2 hours a day by default) that covers **every subject**, hardest
first, then **learns** from what the student completes.

> **Status:** verified by running it: Django 5.2 + PostgreSQL 16 - `scripts/setup_local.py --seed`, migrations, seed data,
> 39 tests, and the pages rendered in a browser. Not verified: Windows specifically, and timetable PDFs from your own school
> (see "Reading your PDF" below - layouts vary, so always check the review page).

## Run it in VS Code (Windows / macOS / Linux)

1. Install Python 3.11+ and PostgreSQL (or `docker compose up -d db`). Open this folder in VS Code.
2. Terminal: `python -m venv .venv`, activate it (Windows: `.venv\Scripts\activate`), then `pip install -r requirements.txt`.
3. `python scripts/setup_local.py --seed` - creates `.env` (with a fresh secret key), the database, the tables and a demo student.
   If PostgreSQL has a different password, edit `POSTGRES_PASSWORD` in `.env` and run it again. Use `--reset` to start over.
4. Press **F5** -> "Django: run server", open http://127.0.0.1:8000 and sign in as `student` / `Demo@12345`
   (or register your own account). To use SQLite instead, blank out `POSTGRES_DB` in `.env`.

Try the PDFs in `samples/` (four different layouts): upload one, review the lessons, set subject difficulty and exam dates,
then **Generate my plan**.

## How it works

1. **Reading your PDF** (`planner/pdf.py`, `planner/parser.py`) - tries ruled tables, text-aligned tables, positioned words and
   plain text lines, and keeps the best reading. Understands days across the top or down the side, merged double periods,
   BREAK/LUNCH rows, rooms and teacher names, times like `08:00-08:40`, `8.30`, `1:15pm`. Scanned images (no text) cannot be
   read - add the lessons by hand. The PDF is **not stored**; only the lessons are. Always check the review page: you can
   remove or add lessons.
2. **Free time** - each day's study window (default 15:00-21:00 on school days, 09:00-20:00 at weekends) minus lessons (+30 min
   rest after the last one), dinner and blackouts.
3. **Weekly targets** - the week's study minutes (7 x 120 = 840) are shared between subjects by weight:
   difficulty (1-5) x exam proximity (up to 2.5x as an exam nears) x lessons per week x a *learned factor*.
4. **Scheduling** - day by day, each block goes to the subject with the largest remaining share, with learning-science nudges:
   review a subject the day it was taught, preview tomorrow's, space repeats 2-3 days apart, never the same subject twice in a
   day, hardest subject first while fresh. Blocks (default 40 min + 10 min breaks) are placed around your preferred time of day.
   If a day has less than 2 free hours, the plan says so rather than hiding it.
5. **Learning** (`planner/learning.py`) - mark blocks Done/Skipped and how they felt (Easy/Fine/Hard). Subjects that feel hard get
   more time next time, easy ones less (changes are damped and capped), and the app learns your best time of day from
   completion rates (when "Preferred time" is on Auto).
6. **Mid-week regenerate** keeps what is done, counts it toward the targets and only re-plans from now on.

Extras: week grid showing lessons and study blocks, day-by-day checklist, progress bars, `.ics` calendar export, print / save
as PDF, dark mode.

## Layout

| Path | What |
|---|---|
| `planner/parser.py`, `pdf.py` | timetable reading (pure parser + pdfplumber wrapper) |
| `planner/engine.py`, `learning.py` | optimiser and feedback learning (pure Python, unit-tested) |
| `planner/services.py` | database glue: import, generate, learn |
| `planner/views.py`, `templates/` | pages |
| `samples/`, `scripts/make_sample_pdfs.py` | demo timetables in four layouts |
| `tests/` | `pytest` (needs PostgreSQL or SQLite as configured in `.env`) |

## Limits (honest)

- PDF layouts vary a lot. Four common ones are tested; unusual ones (colour-coded without text, rotated pages, two weeks per page)
  may need manual fixes on the review page. Only the first 8 pages are read.
- "Optimal" here means a transparent heuristic (fair shares + spacing + difficulty), not a mathematically proven optimum;
  there is no clinical evidence behind the weights, and they are meant to be tuned in `planner/engine.py`.
- Times are plain local clock times; the server timezone (`TIME_ZONE`, default Africa/Harare) decides what "today" is.
- No e-mail reminders or phone app yet (use the .ics export for calendar alerts).
- Security: CSRF, per-user data isolation, strict Content-Security-Policy, uploads validated (type, size, `%PDF-` header) and
  never stored. Parsing untrusted PDFs uses pdfplumber in-process; for a public deployment run it in a worker with limits.

```
pytest                                   # all tests
python scripts/make_sample_pdfs.py       # regenerate the sample PDFs
python manage.py seed_demo               # recreate the demo student
```
