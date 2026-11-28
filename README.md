# 1000 Rejections

A web app for collecting 1000 rejections, inspired by the idea that trying more often means succeeding more often. Log each attempt, mark it as rejected or an accidental success, and watch the grid fill up.

**Live site:** https://1krejections.com

![Screenshot of the 1000 Rejections grid](screenshots/grid.png)

## Features

- 1000-cell grid where each cell is one attempt, logged in order
- Three states: in progress (pending), rejected, and accidental success
- Analysis panel with totals, success and rejection rates, and a donut chart
- Five themes (Coquette, Minimal, Midnight, Sage, Color-blind safe), saved per account
- Accounts with sign up, log in, and log out, so every user has their own private grid
- Responsive layout: 25 columns on desktop, 10 on mobile

## Tech stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** HTML, CSS, and vanilla JavaScript
- **Production:** gunicorn behind nginx

## Security

- Passwords are stored as salted hashes, never as plain text
- All database queries use parameters, so SQL injection is not possible through user input
- Every query is filtered by the logged-in user, so accounts can't see each other's data
- Rate limiting on log in and sign up, plus a honeypot field against simple bots
- Secure session cookies and security headers in production, and the app refuses to start in production without a secret key

## Run it locally

You need Python 3.9 or newer.

```
git clone -b login https://github.com/astro-seta/1000-rejections.git
cd 1000-rejections
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

On macOS or Linux, activate the environment with `source venv/bin/activate`.

Then open http://127.0.0.1:5000 and create an account. The database (`app.db`) is created automatically on the first run.

## Branches

| Branch | What it is |
|---|---|
| `login` | Full version with accounts and a database (this one) |
| `main` | Single-user Flask version that saves to a local file |
| `static` | Static version that saves to the browser, with no server needed |

## Project structure

```
1000-rejections/
├─ app.py              # Flask app, routes, and database
├─ requirements.txt
├─ templates/
│  ├─ index.html       # Main grid page
│  └─ auth.html        # Sign up and log in page
└─ screenshots/
```

## Your data

Your tries are stored in the site's database and are only visible to your account. Please don't log anything you wouldn't want stored on a server.

## Author

Made by Seta ([@astro-seta](https://github.com/astro-seta)).

## License

Copyright (c) 2026 astro-seta. All rights reserved.
This code is published for viewing and portfolio purposes only.
You may not copy, modify, distribute, or sell it without written permission.