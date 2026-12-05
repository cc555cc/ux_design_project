# UX Design Project

Interactive sandwich-ordering prototype with:
- **Frontend**: React + TypeScript + Vite
- **Backend**: Python API (keyword-rule chatbot, optionally assisted by Claude; order storage; confirmation and password-reset emails)

---

## 1) Prerequisites

Install these first:

- **Git**
- **Node.js 20.19+ or 22.12+ (current LTS recommended)** and npm (required by Vite 8)
- **Python 3.10+**

Check versions:

```bash
git --version
node --version
npm --version
python --version
```

> If `npm run dev` fails with Vite/Node compatibility errors (for example around `styleText`), upgrade Node to a current LTS release.

---

## 2) Repository Structure

```text
ux_design_project/
├── client/   # React frontend
└── server/   # Python chatbot API
```

---

## 3) Backend Setup (server)

The frontend expects the backend at **http://127.0.0.1:8010**.

### Windows (PowerShell)

```powershell
cd server
python -m venv .venv
.\.venv\Scripts\python -m pip install --upgrade pip
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python src\app.py
```

### macOS/Linux

```bash
cd server
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
.venv/bin/python src/app.py
```

### Environment variables (`server/.env`)

`app.py` loads `server/.env` automatically on startup (the file is gitignored, never commit it). Create it with:

```text
# Order confirmation and password-reset emails
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@gmail.com
SMTP_PASSWORD=your-16-char-app-password
# MAIL_FROM=optional-sender@example.com   (defaults to SMTP_USER)

# Optional: lets the chatbot use Claude to interpret messages
# ANTHROPIC_API_KEY=sk-ant-...
```

- `SMTP_PASSWORD` for Gmail must be an **app password**: Google Account → Security → turn on 2-Step Verification → search "App passwords" → create one, paste the 16 characters without spaces. `SMTP_PORT` is `587` (STARTTLS, default) or `465` (SSL).
- Without the SMTP settings the server still runs, but confirmation and password-reset emails are not sent.
- Without `ANTHROPIC_API_KEY` the chatbot uses its keyword rules only.
- Restart the server after editing `.env`.

### Optional: improve word matching (WordNet)

Without this, the chatbot still works, but linguistic matching is less flexible.

Windows:

```powershell
.\.venv\Scripts\python -c "import nltk; nltk.download('wordnet', download_dir='.venv/nltk_data')"
$env:NLTK_DATA = ".venv/nltk_data"
.\.venv\Scripts\python src\app.py
```

macOS/Linux:

```bash
.venv/bin/python -c "import nltk; nltk.download('wordnet', download_dir='.venv/nltk_data')"
NLTK_DATA=.venv/nltk_data .venv/bin/python src/app.py
```

### Optional: change backend port

Default is `8010`. To override, set `SANDWICH_API_PORT` (a `PORT` variable, if set, takes priority, as on hosting platforms):

Windows (PowerShell):

```powershell
$env:SANDWICH_API_PORT = "8000"
.\.venv\Scripts\python src\app.py
```

macOS/Linux:

```bash
SANDWICH_API_PORT=8000 .venv/bin/python src/app.py
```

---

## 4) Frontend Setup (client)

Open a second terminal.

### Environment variables (`client/.env`)

The store map needs a Google Maps API key. Create `client/.env` (gitignored):

```text
VITE_GOOGLE_MAPS_KEY=your-google-maps-key
```

Without it the rest of the site works, but the map will not load. Restart `npm run dev` after editing.

### Install and run

```bash
cd client
npm install
npm run dev
```

The Vite dev server prints a local URL (usually `http://localhost:5173`).

---

## 5) Run the Full Application

1. Start backend (`server/src/app.py`) and keep it running.
2. Start frontend (`npm run dev`) in a separate terminal.
3. Open the frontend URL in your browser.
4. Go to the order experience and test chat/voice flow.

---

## 6) Verify It Is Working

### Backend health check

In a third terminal:

```bash
curl http://127.0.0.1:8010/api/menu
```

You should receive JSON with sandwich categories.

### Frontend-to-backend integration check

From the UI, open the order/chatbot section and send a message like:

`I want a footlong wheat sandwich with turkey`

You should see:
- chatbot response text
- updated sandwich/order state

---

## 7) Development Commands

### Frontend (`client`)

```bash
npm run dev      # Start Vite dev server
npm run build    # Production build + TypeScript project build
npm run lint     # ESLint
npm run preview  # Preview production build locally
```

### Backend (`server`)

```bash
python -m unittest discover tests
```

Use your virtual environment’s Python executable (`.venv/.../python`) if needed.

---

## 8) Common Troubleshooting

### A) Chatbot not responding / proxy errors
- Confirm backend is running on `127.0.0.1:8010`.
- Confirm frontend is running from `client/`.
- Check [client/vite.config.ts](./client/vite.config.ts) proxy target (`/api -> 127.0.0.1:8010`).

### B) `ModuleNotFoundError: nltk`
- Reinstall backend dependencies:
  - `pip install -r requirements.txt` in `server/` using the active venv.

### C) Port already in use
- Change backend port with `SANDWICH_API_PORT`.
- If you change backend port, also update proxy in [client/vite.config.ts](./client/vite.config.ts) or set it back to `8010`.

### D) Confirmation / password-reset emails not arriving
- Check `server/.env` has `SMTP_HOST`, `SMTP_USER` and `SMTP_PASSWORD` set, then restart the server.
- For Gmail, `SMTP_PASSWORD` must be an app password, not your normal password.

### E) Map not loading
- Set `VITE_GOOGLE_MAPS_KEY` in `client/.env` and restart `npm run dev`.

### F) Frontend build/dev errors after Node upgrade
- Delete `client/node_modules` and reinstall:
  - `npm install`

### G) Voice controls unavailable
- Browser speech APIs are browser-dependent.
- Test in latest Chrome/Edge first.
- Ensure microphone permission is granted.

---

## 9) API and Server Docs

For endpoint contracts and server specifics:
- [server/API.md](./server/API.md)
- [server/README.md](./server/README.md)

