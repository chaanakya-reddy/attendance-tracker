# Semester Attendance Report

A responsive, multi-subject attendance dashboard for managing attendance across a semester. It runs fully in the browser and saves data in Local Storage—no backend, login, API key, or build tools required.

## Included subjects

- Data Structures
- Portfolio Building
- Object Oriented Programming Using Python
- DBMS
- EVS
- Professional Ethics
- Universal Human Values
- Principles of Artificial Intelligence
- Discrete Mathematics Graph Theory

You can also add more subjects from the **Add Subject** button.

## Features

- Switch between subjects using the course selector.
- Separate attendance records and calculations for every subject.
- Add, view, edit, and delete sessions for the selected subject.
- Confirmation prompt before deleting a session.
- Local Storage persistence across browser refreshes.
- Sample December 2026 sessions to demonstrate the dashboard.
- Month navigation and attendance view filters.
- Per-subject summary with points, percentage, and Safe (>= 75%) / Low (< 75%) status.
- All-subject overview showing attendance for every subject.
- Summarise modal for the selected subject.
- Responsive light theme with soft green accents.

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage

## Run instructions

1. Download and extract this project.
2. Open `index.html` in a modern web browser.
3. Select a subject from the dropdown, or use **Add Subject** to create another.
4. Use **Add Session** to record attendance. Edit and Delete are available on each row.
5. Your data is saved automatically in that browser's Local Storage.

No installation or server is required. For local development, you may also use VS Code Live Server.

## Attendance calculation

- Present = 2/2 points
- Late = 1/2 points
- Absent = 0/2 points
- Excused = excluded from the points denominator

Attendance percentage is calculated as points earned divided by the maximum points for counted sessions. The status is Safe at 75% or above and Low below 75%.

## Data storage note

Data is stored in the browser's Local Storage on the device and browser where the app is used. Clearing browser site data will remove saved attendance records. Export or backup your data before clearing browser storage.
