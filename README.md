# 📚 BooksAI — Production Web App

An AI-powered book & notes chat app. Upload PDFs or text files and get answers grounded in your content — powered by Claude.

**Your Anthropic API key lives only on the server. Users never see it.**

---

## Project Structure

```
booksai/
├── server/              ← Express backend (holds API key)
│   ├── index.js         ← Main server + /api/chat proxy
│   ├── .env.example     ← Copy to .env and add your key
│   └── package.json
├── client/              ← React frontend (Vite)
│   ├── src/App.jsx      ← Full UI — calls /api/chat
│   ├── index.html
│   └── package.json
├── railway.toml         ← Deploy to Railway
├── render.yaml          ← Deploy to Render
├── Procfile             ← Deploy to Heroku
└── .gitignore           ← Protects .env from git
```

---

## Local Development

### 1. Install dependencies
```bash
npm run install:all
```

### 2. Set your API key
```bash
cd server
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY=sk-ant-your-key-here
```

### 3. Run both servers
```bash
# From root folder
npm run dev
# → Backend:  http://localhost:3001
# → Frontend: http://localhost:5173
```

---

## Deploy to Production

### ─────────────────────────────────
### Option A — Railway (Recommended)
### ─────────────────────────────────

1. Push code to GitHub
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Select your repo
4. Click **Variables** → Add:
   ```
   ANTHROPIC_API_KEY = sk-ant-your-key-here
   NODE_ENV          = production
   ```
5. Railway auto-detects `railway.toml` and deploys ✅

Live in ~2 minutes at a `*.railway.app` URL.

---

### ─────────────────────────────────
### Option B — Render (Free Tier)
### ─────────────────────────────────

1. Push code to GitHub
2. Go to https://render.com → New → Web Service
3. Connect your repo
4. In **Environment Variables**, add:
   ```
   ANTHROPIC_API_KEY = sk-ant-your-key-here
   ```
5. Render reads `render.yaml` automatically ✅

---

### ─────────────────────────────────
### Option C — Heroku
### ─────────────────────────────────

```bash
# Install Heroku CLI, then:
heroku create booksai-app
heroku config:set ANTHROPIC_API_KEY=sk-ant-your-key-here
heroku config:set NODE_ENV=production

git push heroku main
heroku open
```

---

### ─────────────────────────────────
### Option D — VPS (DigitalOcean / AWS EC2 / Hetzner)
### ─────────────────────────────────

```bash
# SSH into your server, then:
git clone https://github.com/youruser/booksai.git
cd booksai
npm run install:all

# Build the frontend
cd client && npm run build && cd ..

# Set environment variable
export ANTHROPIC_API_KEY=sk-ant-your-key-here

# Run with PM2 (keeps alive after logout)
npm install -g pm2
pm2 start server/index.js --name booksai
pm2 save
pm2 startup

# Optional: use nginx as reverse proxy on port 80/443
```

---

## Security Features

| Feature | Detail |
|---|---|
| **API key hidden** | Stored in `.env` on server only — never sent to browser |
| **Rate limiting** | 20 requests/min per IP (configurable in `server/index.js`) |
| **Helmet** | HTTP security headers |
| **CORS lock** | Set `ALLOWED_ORIGIN` in `.env` to your frontend domain |
| **Input sanitisation** | Messages stripped to role/content only, capped at 8000 chars |
| **Prompt cap** | System prompt capped at 50,000 chars |

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ Yes | — | Your Anthropic API key |
| `PORT` | No | `3001` | Port the server runs on |
| `ALLOWED_ORIGIN` | No | `*` | Lock CORS to your domain in production |
| `NODE_ENV` | No | `development` | Set to `production` when deploying |

---

## Customising Rate Limits

Edit `server/index.js`:

```js
const limiter = rateLimit({
  windowMs: 60 * 1000,  // 1 minute
  max: 20,              // requests per IP per window
});
```

---

## Supported File Types

| Type | Notes |
|---|---|
| `.txt` | Plain text — works perfectly |
| `.md` | Markdown — works perfectly |
| `.pdf` | Text-based PDFs only (not scanned/image PDFs) |
