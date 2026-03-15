## Plan: K-12 MCQ Learning App

TL;DR: Build a web-first MCQ learning platform for grades 1–12 with a modern frontend framework (React + UI library), a service-oriented backend API (Node/Express or NestJS), and a relational data model (PostgreSQL). The app will support student quiz-taking, teacher/admin question authoring, progress tracking, and basic reporting.

**Phases & Steps**

### Phase 1 — Discovery & Architecture (1–2 days)
1. Define user personas & flows:
   - Student: select grade → pick subject/topic → complete quiz → view score + feedback → view progress
   - Teacher/Admin: create/edit questions → assign grade/subject/difficulty → review student results
2. Define MVP scope: one grade, one subject, basic MCQ behavior, no auth (or simple auth)
3. Choose the tech stack and architecture (frontend framework, backend framework, database, deployment targets)
4. Sketch the high-level data model and API surface (REST endpoints)

### Phase 2 — Backend MVP (2–3 days)
1. Initialize backend project (Node+Express or NestJS)
2. Define database schema (PostgreSQL):
   - `users` (id, name, email, role, grade)
   - `grades` (id, name)
   - `subjects` (id, name)
   - `questions` (id, text, subjectId, gradeId, difficulty, choices JSON, correctAnswer)
   - `quizzes` (id, userId, subjectId, gradeId, startedAt, completedAt)
   - `quiz_attempts` (id, quizId, questionId, selectedAnswer, isCorrect)
3. Implement core endpoints:
   - GET /grades, /subjects, /questions (filter by grade/subject)
   - POST /quizzes (start/submit)
   - GET /quizzes/:id/results
4. Add basic validation and error handling

### Phase 3 — Frontend MVP (2–3 days)
1. Initialize React project (Vite or Create React App)
2. Add UI library (MUI or Chakra UI) + routing (React Router)
3. Implement student quiz flow:
   - Grade/subject selection screen
   - Quiz screen (present one question at a time or all at once)
   - Results screen (score, per-question feedback)
4. Connect to backend API and wire data fetching + submission
5. Add simple state management (React Context or Zustand) for quiz session

### Phase 4 — Authentication & Roles (2 days)
1. Implement user auth (JWT): login/signup endpoints + middleware
2. Add frontend auth flow (login page, protect routes)
3. Add roles in backend middleware (student vs teacher/admin)
4. Add user management UI (profile, role assignment) as needed

### Phase 5 — Full Grade Coverage + Filtering (2–3 days)
1. Expand question database to support grades 1–12 + multiple subjects
2. Add filtering UI for grade/subject/difficulty
3. Ensure backend queries efficiently filter and paginate

### Phase 6 — Progress Tracking & Reporting (2–3 days)
1. Store quiz results and calculate analytics (accuracy by topic, streaks)
2. Build teacher/reporting dashboard (view student performance, most missed questions)
3. Add basic graphs/charts (e.g., using Recharts or Chart.js)

### Phase 7 — Question Authoring UX (2–3 days)
1. Build question CRUD UI for teachers (create/edit/delete)
2. Support bulk import (CSV/JSON) as an optional enhancement
3. Add previews and validation for question formats

### Phase 8 — Polish & Deploy (2–3 days)
1. Improve UI/UX (responsive, accessible for younger users, onboarding flows)
2. Add internationalization / localization scaffolding if needed
3. Deploy frontend + backend, connect to managed PostgreSQL
4. Add basic monitoring/logging (Sentry, etc.)

### Optional Enhancements (post-MVP)
- PWA / offline support
- Mobile app wrapper (React Native or Expo)
- Gamification (badges, streaks, leaderboards)
- Analytics dashboards and export

---

**Tech Stack (Recommended)**
- Frontend: **React** + **Material UI (MUI)** + **React Router**
- Backend: Node.js + Express (or NestJS)
- Database: PostgreSQL
- Auth: JWT + role-based middleware
- Optional: Docker + Kubernetes/managed platform for deploy

---

**Example Folder Layout**
- `/client/` — React app
- `/client/src/pages/` — pages (Quiz, Results, Admin)
- `/client/src/components/` — UI components
- `/server/` — backend API
- `/server/src/routes/` — REST route handlers
- `/server/src/models/` — DB schemas / ORM models
- `/server/src/middleware/` — auth, roles, validation

---

**Verification**
1. Student flow: select grade → take quiz → submit → see score + feedback
2. Teacher flow: create/edit question → ensure it shows up in quiz pool
3. Data persistence: quiz attempts stored, report shows accuracy
4. Auth: protected routes enforce roles (student cannot access admin UI)

---

**Decisions**
- Web-first (React + REST API), mobile is optional later
- Use a relational DB for structured question/quiz data
- Use component library for consistent UI and accessibility

---

**Further Considerations**
1. Offline needs: will determine PWA vs. full mobile app
2. Localization needs: plan data model & UI for multiple languages
3. Import requirements: CSV/Google Sheets import format?
4. Support teacher CSV/JSON upload for bulk question import (file mapping + validation)