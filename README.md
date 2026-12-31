# Rural Learning Portal

A full-stack e-learning platform built with **Node.js, Express, MySQL and vanilla HTML/CSS/JavaScript** to connect teachers and students in low-resource or rural environments.

## Problem
Students in rural and low-bandwidth areas often lack simple, central access to recorded lectures, study notes, assignments and self-paced tests. Teachers lack an easy way to publish content and follow student progress.

## Solution
A single self-hosted web application with separate **Student** and **Teacher** roles. Teachers publish lectures, materials, assignments and quizzes. Students study, submit work, take quizzes, track progress and send messages.

## Features
- **Authentication:** JWT login, bcrypt password hashing and editable profiles.
- **Video lectures:** Teachers upload videos (up to 1 GB); students search and watch them.
- **Study materials:** PDF, PPT, PPTX, DOC and DOCX files (up to 200 MB), grouped by subject.
- **Assignments:** Teachers create them; students upload submissions (up to 50 MB).
- **Quizzes:** Timed MCQ quizzes with one attempt, graded on the server.
- **Analytics:** Quiz accuracy, rank, subject breakdown and a top-20 scoreboard.
- **Chat:** One-to-one messaging with online and typing indicators.

## Architecture
```
Browser (HTML, CSS, JavaScript)
        |
Express server (REST API, static files, uploads)
        |
MySQL database (rural_learning_db)
```
- `backend/`: server, API routes, authentication, uploads and database scripts
- `frontend/`: web pages and the shared API client

## Setup
**Requirements:** Node.js (v18 or later) and MySQL Server.

1. Install dependencies:
   ```bash
   cd backend
   npm install
   ```
2. Create your settings file and fill in your values:
   ```bash
   cp .env.example .env
   ```
   On Windows CMD, use `copy .env.example .env`.
3. Create the database and tables:
   ```bash
   node setup.js
   ```
4. Start the server:
   ```bash
   node server.js
   ```
5. Open `http://localhost:5000/index.html`.

## Testing
20 of 20 checks passed against a local server and MySQL database:
- Health check, registration, login and profile
- Assignment creation and the teacher submission list
- Quiz security: answers hidden from students, fake scores rejected or ignored, teacher submissions and repeat attempts blocked
- Analytics, scoreboard and chat
- Loading of key frontend files

Video upload and playback were not covered by these checks.

## My Contribution
- Solo project. I designed and built the application.
- I used AI tools (Antigravity, Claude and ChatGPT) to review the code, fix bugs and improve the documentation.

## Limitations
- Watched-video progress is not recorded, so the count stays 0.
- Editing a published quiz is not implemented.
- The protected video streaming route is not used; videos load directly from the uploads folder.
- Chat checks for messages every 3 seconds; online status resets when the server restarts.
- `helmet`, `compression`, `morgan`, `express-rate-limit` and `socket.io` are installed but not used.
- `simulate_chat.js` needs `axios`, which is not listed in `package.json`.
- Old fallback secrets remain in earlier Git history.

## Future Work
- Record video watch progress.
- Add quiz editing and assignment grading with feedback.
- Add security middleware and real-time chat.
- Add automated tests and cloud file storage.