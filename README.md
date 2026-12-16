# Library management desktop application — Tkinter

A Python desktop application for managing a small library. The source is separated into database and graphical-interface modules for books, members, loans and statistics.

## Repository contents

- `bibliotheque_app/main.py` — application entry point.
- `database.py` — database access.
- `gui_livres.py`, `gui_membres.py`, `gui_emprunts.py` — library management screens.
- `gui_statistiques.py` — statistics interface.
- `bibliotheque.db` — SQLite database.
- `Projet Tkinter.pdf` — project document.

## Technologies

Python, Tkinter, SQLite

## Run locally

Install Python 3. Run `python bibliotheque_app/main.py` from the repository root. The application uses the included SQLite database file; keep the database and source files in their expected relative locations.

## Notes

This repository is a learning and development project. Refer to the source code and project-specific documentation for exact dependencies, configuration, and implementation details.

## Author

Aymen ELYAAKOUBI · [GitHub](https://github.com/Aymen-ELYAAKOUBI)
