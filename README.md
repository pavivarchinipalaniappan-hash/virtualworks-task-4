# Quote Generator with History

A Flask app that fetches random quotes and keeps a history in SQLite, for anyone who wants a quick quote and a record of recent ones.

![Screenshot](screenshot.png)

## Built with
Python, Flask, SQLite, HTML, CSS, JavaScript (fetch)

## Run it on your computer
Requirements: Python 3.10 or newer.

Windows (PowerShell):
```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```
macOS / Linux:
```
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```
Open http://127.0.0.1:5000

## API
| Method | Path | What it does |
|---|---|---|
| GET | `/api/quote` | Fetch a new quote, save it, return it with the last 10 |
| GET | `/api/history` | The last 10 saved quotes |

## How I tested it
Automated browser tests against the practice API (`mock_quotes_api.py`), following the task's test plan.

| # | Test | Result |
|---|---|---|
| 1 | Normal, 5 clicks | Passed: 5 quotes saved |
| 2 | API fails (`--fail 1`) | Passed: friendly message, history kept |
| 3 | Slow API (`--slow 8`) | Passed: friendly message after about 5 s |
| 4 | Repeats (`--repeat`), 10 clicks | Passed: 2 entries, no duplicates |
| 5 | Broken JSON (`--bad-json`) | Passed: friendly message, no error page |
| 6 | Restart and reload | Passed: history still there |
| 7 | 15 clicks | Passed: only the last 10 shown |

## Project structure
```
app.py            Flask server and API routes
static/           index.html, app.js, style.css
```

## What I learned
- How to call an API from Flask
- How to save data in SQLite
- How to stop duplicate quotes
## Credits
Built on the VirtualWorks Task 4 starter. Quotes come from [DummyJSON](https://dummyjson.com/docs/quotes).
