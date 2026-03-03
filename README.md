
<!-- markdownlint-disable-next-line -->
<p align="center">
  <img src="https://github.com/user-attachments/assets/1aab9d36-e3e9-4559-9fe8-101546436a82" alt="1" width="473" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/21d36fe3-e882-4f41-abd1-330c693b464d" alt="2" width="701" />
</p>

---

# 🔍 Crawrix

**Smart search across the web — because why search one place when you can search everywhere?**

Crawrix is a meta-search engine that pulls results from multiple sources simultaneously. Think of it as your personal research assistant that doesn't sleep.

> ⚠️ **Commercial Use** — This project is under **Apache 2.0 + Commons Clause**. Basically, don't sell this without asking first.
> 📧 **Contact**: danpain800@gmail.com

---

## ✨ What It Does

Enter a keyword, and Crawrix goes out to fetch relevant links from:

- **DuckDuckGo** — for the privacy-conscious
- **Qwant** — European vibes
- **Bing** — Microsoft's got results too
- **Wikipedia** — when you need facts
- **Reddit** — community opinions matter
- **Hacker News** — tech news nerds unite
- **StackExchange** — actual answers to actual questions

One search = results from everywhere. No tab switching. No copying/pasting between search engines.

---

## 🛠️ The Stack

| Part | Tech |
|------|------|
| Frontend | React 19 + TypeScript |
| Backend | Python Flask |
| APIs | Qwant, Hacker News, StackExchange, DuckDuckGo, Bing, Wikipedia, Reddit |

---

## 🚀 Getting It Running

### What You Need

- Node.js 18+
- Python 3.9+
- pip

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Opens at **http://localhost:3000**

### Backend

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Runs on **http://localhost:5000**

### Production

```bash
# Frontend
npm run build

# Backend
pip install gunicorn
gunicorn -w 4 app:app
```

---

## 📡 API

### `/parse` — POST

Search endpoint. Sends keywords, gets links back.

```bash
curl -X POST http://localhost:5000/parse \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["python", "flask"], "lang": "en"}'
```

### `/health` — GET

Just checks if the server is alive.

---

## 🛡️ Security Stuff

We take security seriously:

- **SSRF Protection** — won't let anyone probe your internal network
- **Rate Limiting** — 10 requests/minute per IP (play nice)
- **Input Validation** — max 10 keywords, 50 chars each
- **URL Validation** — only http/https allowed

---

## 🌍 Languages

- 🇺🇸 English
- 🇪🇸 Spanish

Switching between them is built-in.

---

## 📝 Changelog

### 🪐 v3.0.0 — Grand Update

**Removed**

- Aggressive mode (both frontend and backend)
- OpenLibrary API
- All aggressive mode UI components

**Added**

- Qwant API integration
- Hacker News API integration
- StackExchange API integration
- Better URL safety checks
- Rate limiting: 10 requests/minute per client IP

**Improved**

- Refactored backend to synchronous requests (simpler = better)
- Frontend sends only safe parameters (`keywords`, `lang`)
- Better error handling (returns empty list instead of crashing)
- Keyword validation: max 10 keywords, 50 chars each

---

### 🌀 v2.0.0 — Security Overhaul

**What's Changed:**

- **SSRF Protection** — blocks private IP ranges (192.168.x.x, 10.x.x.x, 172.16.x.x), localhost (127.0.0.1, localhost, ::1), reserved/loopback/multicast IPs
- **Input Validation** — keywords must be a list, max 10 keywords, max 50 chars each
- **Error Handling** — try-except on all HTTP requests, won't crash if search engines change structure
- **Rate Limiting** — Global: 10 req/min, /parse endpoint: 5 req/min

---

### v1.5.2 — SEO & Analytics

- robots.txt updated
- sitemap.xml added and activated
- Google Search Console connected
- Google Tag Manager + Google Analytics integrated
- 301 redirect logic implemented
- SEO meta tags (title, description, OG, Twitter)
- Changelog modal added to UI

---

### v1.4.2 — Patch

- robots.txt fixed
- Attention window added
- Web app icon updated

---

### v1.4.1 — Patch

- Renamed to **Crawrix** (finally a memorable name)

---

### v1.4.0 — Full Stack Launch

- Deployed to Render (React frontend + Flask backend, live!)
- Mobile responsive improvements
- Git version control set up

---

### v1.3.0 — Component Refactor

- Split app into microservices/components
- Better text styling

---

### v1.2.0 — Multilingual Support

- English + Spanish translations
- Fixed aggressive mode translation bugs
- Better state management
- Optimized API calls

---

### v1.1.0 — UI Enhancements

- Modal window for project details
- Hints and navigation options
- Better styling for buttons/modals

---

## 🤝 Want to Contribute?

1. Fork it
2. Create a branch
3. Make changes
4. Submit a PR

Simple as that.

---

## 📄 License

Apache 2.0 + Commons Clause. See LICENSE file for details.

---

<div align="center">

**Built with 🔍 and a lot of coffee**

</div>
