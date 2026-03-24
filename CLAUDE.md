# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Spendly is a Flask-based expense tracking web application. It's structured as a step-by-step learning project where features are implemented incrementally (Steps 1-9).

## Commands

### Run the Development Server
```bash
cd expense-tracker
python app.py
```
The app runs on port 5001 with debug mode enabled.

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Run Tests
```bash
pytest
```

## Architecture

### Flask Application Structure
- **app.py**: Main Flask application with route definitions. Placeholder routes exist for features marked as "coming in Step X" - these should be implemented incrementally.
- **templates/**: Jinja2 templates using template inheritance via `base.html`. All pages extend the base template which includes the navbar and footer.
- **static/**: CSS and JavaScript assets. `style.css` contains the existing styling; `main.js` is currently empty for future features.
- **database/db.py**: Database module to be implemented by students. Should contain:
  - `get_db()`: Returns SQLite connection with row_factory and foreign keys enabled
  - `init_db()`: Creates tables using CREATE TABLE IF NOT EXISTS
  - `seed_db()`: Inserts sample data for development

### Template System
- Base template at `templates/base.html` provides the page structure with blocks: `title`, `head`, `content`, `scripts`
- Navigation links use Flask's `url_for()` for route resolution
- Static assets are served via `url_for('static', filename='...')`

### Database Pattern
The expected pattern is SQLite with:
- `sqlite3.Row` as row_factory for dict-like access
- Foreign keys enabled via `PRAGMA foreign_keys = ON`
- Tables: users, expenses (to be defined by implementer)

## Development Notes

- The app uses port 5001 explicitly (not the default 5000)
- Debug mode is enabled in `app.run(debug=True, port=5001)`
- CSS uses Google Fonts: DM Serif Display and DM Sans
- Placeholder routes return plain strings indicating which step they belong to