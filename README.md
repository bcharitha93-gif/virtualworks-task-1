# Quick Notes

A notes app where you type a note,click Save,and it shows in a list.Notes are stored in SQLite,so they stay after a restart.

![Screenshot](screenshot.png)
<!-- Add screenshots of the app to the repository and link them here. -->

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
| GET | `/notes` | All notes, newest first |
| POST | `/notes` | Save a note: {"text": "..."} |

## How I tested it
I ran python check_notes.py and all 7 checks passed.After restarting the server,python check_notes.py --after-restart passed 2 0f 2 ,so saved notes stay after a restart.

## Project structure
```
app.py            Flask server and API routes
static/           index.html, app.js, style.css
```

## What I learned
- I learned how the browser sends a note to Flask with fetch(),and how Flask saves it in SQLite and sends the list back.

## Credits
Starter project from VirtualWorks(internship practice task).I completed the TODOs in app.py and app.js.