# Sahaya — Women & Girls Guided Support Platform (`Sunrise` UI)

Sahaya is a privacy-first guided support and verified directory web application for women and girls across India, localized in **English (`en`)**, **हिन्दी (`hi`)**, and **ಕನ್ನಡ (`kn`)**.

## Project Structure

- `backend/` — FastAPI + SQLAlchemy + SQLite/PostgreSQL backend
- `frontend-react/` — Vite + React 18 frontend implementing the `Sunrise` design system
- `illustrations/` — Source SVG hero illustrations (`hero-together.svg`, `hero-safe-door.svg`, `hero-generations.svg`)
- `docs/` — Frontend & API inventory, design notes, and translation logs

## Running Locally

### 1. Configure Gemini and start the FastAPI backend

To enable AI chat locally, copy the example environment file and add your Gemini API key:

```powershell
Copy-Item backend\.env.example backend\.env
notepad backend\.env
```

Set `GEMINI_API_KEY` in `backend\.env`. The backend loads this file at startup; it is git-ignored. Keep the key on the backend and never add it to frontend settings, commit it, or send it in chat. The chat requires a verified Sahaya account; messages are sent to Google Gemini for replies and are not saved by SheConnect.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 2. Start the React Frontend
```bash
cd frontend-react
npm install
npm run dev
```
Open `http://localhost:5173`.

### 3. Run browser end-to-end tests

Install backend requirements and frontend dependencies, ensure Microsoft Edge is installed, then run:

```powershell
cd C:\Projects\SheConnect\backend
..\.venv\Scripts\python.exe tests\test_selenium_e2e.py
```

The Selenium suite starts the backend and Vite frontend if they are not already running. It covers registration and OTP, sign-in and access control, support matching and results, directory search and filters, chat UI, localization, responsive layout, and admin organisation management. The live Gemini reply test is skipped when `GEMINI_API_KEY` is not configured.

## Deploying

The React frontend is configured for Netlify in the repository-root `netlify.toml`. Connect the repository to Netlify and set the build environment variable `VITE_API_BASE_URL` to the deployed API URL ending in `/api/v1`.

The FastAPI backend and PostgreSQL database are described by the repository-root `render.yaml`. After deploying the Render Blueprint:

1. Set `GEMINI_API_KEY`, `SMTP_USER`, and `SMTP_PASS` as private Render environment variables. Do not commit these values or send them in chat.
2. Deploy the Netlify site and copy its site origin (for example, `https://your-site.netlify.app`).
3. Update Render's `CORS_ORIGINS` to that exact origin, then redeploy the API.
4. Set Netlify's `VITE_API_BASE_URL` to the Render API origin followed by `/api/v1`, then trigger a new Netlify deploy.

The Render configuration uses small paid compute plans for the API and PostgreSQL. It creates a fresh production database and seeds the service directory; local SQLite user accounts are not migrated.
