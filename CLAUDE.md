# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

This is an NLP Emotion Detection web application. It provides a browser-based UI where users enter text and receive emotion analysis results from a backend API.

**Stack:**
- Frontend: HTML5, Bootstrap 4.3.1, Vanilla JavaScript
- Backend: Python (Flask expected; not committed to this repo)
- API endpoint: `GET /emotionDetector?textToAnalyze=<text>`

## Project Structure

```
oaqjp-final-project-emb-ai/
├── templates/
│   └── index.html         # Main UI (Bootstrap card, text input, results div)
├── static/
│   └── mywebscript.js     # Calls /emotionDetector and renders the HTML response
├── README.md
└── CLAUDE.md
```

## Development Notes

- The backend server is **not** in this repository. The frontend expects a running server that serves `templates/index.html` and handles requests to `/emotionDetector`.
- The typical Python entry point is a Flask app (e.g., `server.py` or `app.py`) that is run with `python server.py` or `flask run`.
- Results from the API are injected directly as HTML into `#system_response`. The backend response should be a formatted HTML string.

## Common Tasks

### Running the application
```bash
# Install Python dependencies (once requirements.txt exists)
pip install -r requirements.txt

# Start the Flask server
python server.py
# or
flask run
```

### Frontend
No build step required. Static files are served by the Flask app from `static/` and `templates/`.

### Testing
No automated tests currently exist in this repository. Manual testing:
1. Start the backend server.
2. Open the app in a browser.
3. Enter text and click "Run Sentiment Analysis".
4. Verify emotion results appear in the response area.

## Git Workflow

- Primary development branch pattern: `claude/<feature-name>`
- Never push directly to `main` or `master` without a PR.
- Write clear, descriptive commit messages.
