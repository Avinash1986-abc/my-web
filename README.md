# Rural Learning Portal

A full-stack web-based e-learning platform built with **Node.js, Express, MySQL, and vanilla HTML/CSS/JavaScript** to connect teachers and students in low-resource or rural environments.

---

## Problem
Students in rural and bandwidth-constrained areas often lack centralized, lightweight access to recorded lectures, downloadable study notes, structured assignments, and self-paced assessments, while teachers lack a simple portal to publish content and monitor student progress.

## Solution
Rural Learning Portal provides a single self-hosted web application with role-based access for **Students** and **Teachers**. Teachers can upload video lectures, share PDF/PPT/DOC study materials, post assignments, and create timed MCQ quizzes; students can browse materials, submit assignments, take server-graded quizzes, track their progress, and message teachers or classmates.

---

## Features
- **Role-Based Authentication & Profiles**: JWT-authenticated registration and login (`student` and `teacher` roles) with bcrypt password hashing and editable user profiles.
- **Video Lectures**: Teachers upload and manage video lectures (up to 1 GB via Multer); students search and stream lessons.
- **Study Library**: Teachers upload PDF, PPT, PPTX, DOC, and DOCX notes (up to 200 MB); students filter and download materials grouped by subject.
- **Assignments & Submissions**: Teachers create and delete assignments; students upload assignment submissions (up to 50 MB).
- **Timed Server-Graded Quizzes**: Teachers create multi-question MCQ quizzes with a duration; students take timed quizzes (one attempt per quiz), with correct answers hidden prior to submission and grading enforced on the server.
- **Analytics & Honor Board**: Student performance summary (quiz accuracy, portal rank, subject breakdown) and a top-20 student scoreboard.
- **Classroom Chat**: Polling-based 1-to-1 messaging between peers and teachers/mentors with online and typing indicators.

---

## Architecture

```
Software Engineering/
├── backend/
│   ├── server.js               # Express app, static frontend & /uploads serving, API routes
│   ├── Db.js                   # MySQL connection pool (mysql2)
│   ├── Auth.js / Auth.routes.js
│   ├── Upload.js               # Multer storage & file-size/type filters
│   ├── Video.routes.js         # /api/videos
│   ├── Material.routes.js      # /api/materials
│   ├── Assignment.routes.js    # /api/assignments
│   ├── Quiz.routes.js          # /api/quizzes (server-side grading + studentOnly submit)
│   ├── Analytics.routes.js     # /api/analytics
│   ├── Chat.routes.js          # /api/chat
│   ├── setup.js                # Initial DB & table creation script
│   ├── migrate.js              # Schema migration script
│   └── .env.example            # Environment variable template
└── frontend/
    ├── api.js                  # Fetch & XHR API client + sessionStorage auth helpers
    ├── Main.js                 # Shared UI animations, modals, and dynamic sidebar
    ├── index.html              # Landing page
    ├── Login.html / Register.html
    ├── Dashboard-student.html / Dashboard-teacher.html
    ├── Tutorials.html / Upload-video.html / watch.html
    ├── Materials.html / Upload-materials.html
    ├── Assignments.html / Assignments-student.html
    ├── Quiz.html / Progress.html / Scoreboard.html / Chat.html
    └── student-profile.html / Teacher-profile.html
```

---

## Setup

### Prerequisites
- Node.js (v18+ recommended)
- MySQL Server

### Installation
1. Clone the repository and install backend dependencies:
   ```bash
   cd backend
   npm install
   ```
2. Create `backend/.env` from the template and fill in your local credentials:
   ```bash
   cp .env.example .env
   ```
3. Initialize the MySQL database and tables (`rural_learning_db`):
   ```bash
   node setup.js
   ```
4. Start the server (serves both the API and the frontend):
   ```bash
   node server.js
   ```
5. Open `http://localhost:5000/index.html` in your browser.

---

## Testing
Verified end-to-end against a live Express server and MySQL instance (`20/20` checks passing):
- **Health & Auth**: `/api/health` (`200`), teacher & student registration (`201`), login (`200`), and profile retrieval (`200`).
- **Assignments**: Assignment creation and teacher submission listing (`/api/assignments/teacher/all-submissions`, `200`).
- **Quiz Security & Server-Side Grading**:
  - Student `GET /api/quizzes` omits `correct` answers (`undefined`), while teacher `GET /api/quizzes` includes them.
  - Teacher `POST /api/quizzes/:id/submit` is blocked with `403` (`studentOnly`).
  - Submitting a fake score-only payload (`{ score: 999, total: 2 }`) without `answers` is rejected with `400`.
  - Submitting answers alongside a fake `score` ignores the client score and records the server-computed score (`1/2`).
  - Duplicate quiz re-attempts are blocked with `409`.
- **Analytics & Chat**: Student stats, progress report, scoreboard leaderboard, and direct message send/history (`200`).
- **Frontend Static Assets**: Verified `200 OK` responses for `Main.js`, `Quiz.html`, `Scoreboard.html`, `Progress.html`, and `Assignments-student.html`.

---

## My Contribution
- **[TODO: Fill in whether this was a solo or team project, and your specific contributions.]**

---

## Limitations
- **Video Watch Tracking**: `video_progress` is queried by analytics and engagement endpoints, but no backend route currently writes to `video_progress` when a student watches a video, so watched-video counts remain `0`.
- **Quiz Editing**: `AcademicAPI.updateQuiz` in `frontend/api.js` references `PUT /api/quizzes/:id`, which is not implemented on the backend.
- **Authenticated Video Streaming**: `/api/videos/stream/:filename` requires a Bearer token, so `<video>` elements in `watch.html` load via the static `/uploads/videos` path instead.
- **Chat Transport & State**: Chat uses 3-second HTTP polling and in-memory Maps for online/typing indicators (which reset on server restart), rather than WebSockets (`socket.io` is listed in `package.json` but unused).
- **Unused Dependencies & Helper Script**: `helmet`, `compression`, `morgan`, `express-rate-limit`, and `socket.io` are listed in `backend/package.json` but not wired into `server.js`; `backend/simulate_chat.js` requires `axios`, which is not in `package.json`.
- **Git History**: Earlier commits on `main` (`ca946c4`, `0ea612a`) still contain old fallback strings in git history (not rewritten to preserve commit history).

---

## Future Work
- Add a `POST /api/videos/:id/progress` endpoint triggered by `watch.html` to record `video_progress`.
- Implement `PUT /api/quizzes/:id` for editing published quizzes and teacher grading/feedback UI for assignment submissions.
- Wire up `helmet`, `compression`, `express-rate-limit`, and `socket.io` for real-time chat and production hardening.
- Add automated unit/integration tests (`npm test`) and cloud object storage (e.g., S3/Cloudinary) for uploaded videos and materials.
