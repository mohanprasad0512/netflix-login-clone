# Login Page — React + Express (Week 11 Project)

A full-stack login flow: React frontend, Express backend, mock authentication (no database).

## Structure
```
netflix-login-clone/
├── frontend/   React app (Vite)
└── backend/    Express API
```

## Setup

### 1. Backend
```bash
cd backend
npm install
npm start
```
Runs on `http://localhost:4000`.

Mock credentials:
- `demo@example.com` / `password123`
- `test@user.com` / `test1234`

### 2. Frontend
In a new terminal:
```bash
cd frontend
npm install
npm run dev
```
Runs on `http://localhost:5173`.

## How it works
- The login form validates that email and password are non-empty before submitting (frontend validation).
- On submit, it POSTs to `http://localhost:4000/api/login` via axios.
- The Express server checks the credentials against an in-memory mock user list and returns a JSON success/error response.
- On success, the frontend redirects to `/dashboard`, a placeholder page.
- On failure (wrong credentials or missing fields), an inline error message is shown.

## Notes
- The UI is an original design inspired by streaming-service login conventions (dark theme, floating-label inputs, centered card) — it is not a copy of any specific company's branding or assets, so it's safe to use for your own portfolio/submission.
- To connect a real database later, replace the `MOCK_USERS` array in `backend/server.js` with a DB query and add password hashing (e.g. bcrypt).
