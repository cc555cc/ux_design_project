# UX Design Project

Interactive sandwich-ordering prototype for "Long Story Sub":
- **Frontend**: React + TypeScript + Vite + Tailwind
- **Backend**: Python chatbot API. Claude (`claude-haiku-5-5`) interprets chat messages, with keyword rules as an automatic fallback when no API key is set or the call fails

### Features

- **Build Menu**: picture-card sub builder with a live sandwich preview, 6-inch/Footlong sizes, an 8-portion limit, Undo, suggested subs, and a bag for several subs
- **Voice & Chat**: order by typing or speaking; replies can be read aloud
- **Checkout**: pickup or delivery, time slots, and an order confirmation email (SMTP)
- **Accounts**: sign up with username + email, log in with either, past orders, and "Forgot password?" with an emailed 6-digit code
- **Saved progress**: the sub in progress, chat and bag survive a page refresh

> Accounts are stored in the browser (`localStorage`), so an account exists only in the browser that created it.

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
├── client/   # React frontend (deployed on Vercel)
└── server/   # Python chatbot API (deployed on Railway)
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

Default is `8010`. To override:

Windows (PowerShell):

```powershell
$env:SANDWICH_API_PORT = "8000"
.\.venv\Scripts\python src\app.py
```

macOS/Linux:

```bash
SANDWICH_API_PORT=8000 .venv/bin/python src/app.py
```

### Environment variables (`.env`)

Keys are not committed (both `.env` files are gitignored), so create them on each new machine. Everything still runs without them, with the limits noted below.

`server/.env` (read automatically when the server starts):

```bash
# Claude: smarter chat understanding (console.anthropic.com -> API Keys; starts with sk-ant-)
# Empty -> the chatbot uses its keyword rules instead
ANTHROPIC_API_KEY=

# SMTP: order confirmation and password reset emails (Gmail example)
# Empty -> emails fail with "Email is not set up on the server"
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=   # a Gmail App Password, not your normal password
MAIL_FROM=       # optional, defaults to SMTP_USER
```

`client/.env`:

```bash
# Google Maps on the About page. Empty -> the map does not load
VITE_GOOGLE_MAPS_KEY=
```

Restart the server or `npm run dev` after changing a `.env` file.

---

## 4) Frontend Setup (client)

Open a second terminal:

### Windows/macOS/Linux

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
4. Go to **Order Now** to build a sub, or switch to **Voice & Chat**; use the account icon to sign up or log in.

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

### D) Frontend build/dev errors after Node upgrade
- Delete `client/node_modules` and reinstall:
  - `npm install`

### E) Voice controls unavailable
- Browser speech APIs are browser-dependent.
- Test in latest Chrome/Edge first.
- Ensure microphone permission is granted.

### F) Emails fail ("could not be sent")
- Check `SMTP_USER` and `SMTP_PASSWORD` in `server/.env` (Gmail needs an App Password).
- Some networks (campus/work Wi-Fi, some ISPs, VPNs) and Railway's free/Hobby plans block outgoing SMTP ports, so sending times out. Try another network, such as a phone hotspot.

### G) "No route for POST /api/..." after pulling new code
- The backend loads its code once at startup. Stop it (Ctrl+C) and start it again.

### H) Chat ignores Claude / `401 authentication_error`
- `ANTHROPIC_API_KEY` must be the full key (`sk-ant-api03-...`, about 108 characters). The Console shows it only once, when created. If it's missing or invalid, the chatbot falls back to keyword rules.

---

## 9) Deployment

- **Frontend** on Vercel: [client/vercel.json](./client/vercel.json) forwards `/api/*` to the Railway backend.
- **Backend** on Railway: it listens on Railway's `PORT` (and `0.0.0.0`) automatically. Add the `server/.env` keys under Railway → Variables, and `VITE_GOOGLE_MAPS_KEY` under Vercel → Environment Variables.

---

## 10) API and Server Docs

For endpoint contracts and server specifics:
- [server/API.md](./server/API.md)
- [server/README.md](./server/README.md)

