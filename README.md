# Simple Planner

A lightweight productivity management web app built with plain HTML, CSS, and JavaScript. Everything runs directly in the browser with no frameworks, build tools, or backend required.

## Features

- **Dashboard**: Time-based greeting, today's date, task completion stats with a progress bar, today's scheduled activities, and a 25-minute Focus Timer (`Start`, `Pause`, `Reset`).
- **Tasks**: Add tasks with priority (`High`, `Medium`, `Low`), filter by `All`, `Pending`, or `Completed`, mark tasks done, and delete tasks.
- **Study Planner**: Plan study sessions with a subject, date, and duration in minutes (automatically sorted by date) with total planned minutes.
- **Schedule**: Add daily activities with date, start time, and end time (automatically sorted chronologically) and view today's items on the Dashboard.
- **Persistent Storage**: Automatically saves tasks, study sessions, and schedule items in the browser using `localStorage`.

## Project Structure

- `index.html` — Page layout (Dashboard, Tasks, Study, Schedule) and all JavaScript logic.
- `style.css` — Styling, color variables, and mobile-friendly responsive layout.
- `code-explanation.pdf` — Brief guide explaining the code and JavaScript functions.

## How to Run

1. Download or clone the project folder.
2. Open `index.html` in any modern web browser.
3. Start adding your tasks, study sessions, and daily schedule.

## Tech Stack

- HTML5
- CSS3 (CSS Variables, Flexbox, CSS Grid)
- Vanilla JavaScript (`DOM` manipulation, `localStorage`, `setInterval`)
