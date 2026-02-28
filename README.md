# 🔐 Private Digital Vault v4

Full cloud storage platform — Google Drive style.

## What's New in v4

| Feature | v3 | v4 |
|---|---|---|
| Cloudflare R2 storage | ❌ | ✅ |
| Real-time collaboration (Socket.io) | ❌ | ✅ |
| Analytics dashboard | ❌ | ✅ |
| Live activity feed | ❌ | ✅ |
| Online presence (who's online) | ❌ | ✅ |
| User email + stats in admin | ❌ | ✅ |
| Per-user upload/download tracking | ❌ | ✅ |
| React Native mobile app | ❌ | ✅ |
| File type breakdown charts | ❌ | ✅ |
| Top uploaders leaderboard | ❌ | ✅ |

## Quick Start

```bash
npm install
copy .env.example .env   # Windows
# cp .env.example .env   # Mac/Linux
# Edit .env
npm start
```

## Folder Structure

```
vault-v4/               ← Web server
├── server.js           ← Express + Socket.io + R2
├── package.json
├── .env.example
├── .gitignore
├── SETUP_R2.md         ← Cloudflare R2 guide
├── public/
│   └── index.html      ← Full SPA frontend
├── uploads/            ← Local fallback storage
└── data/
    └── db.json         ← All metadata

vault-mobile/           ← React Native app
├── App.js              ← Full mobile app
├── package.json
└── README.md
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ADMIN_EMAILS` | Yes | Comma-separated admin Gmail addresses |
| `ADMIN_PASSWORD` | Yes | Fallback password login |
| `SESSION_SECRET` | Yes | Long random string |
| `GOOGLE_CLIENT_ID` | Yes | From Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | Yes | From Google Cloud Console |
| `BASE_URL` | Yes | Your live URL |
| `R2_ACCOUNT_ID` | Optional | Cloudflare account ID |
| `R2_ACCESS_KEY_ID` | Optional | R2 API key |
| `R2_SECRET_ACCESS_KEY` | Optional | R2 secret |
| `R2_BUCKET_NAME` | Optional | R2 bucket name |

R2 variables are optional — without them, files store locally on disk.

## Deploy

1. Push to GitHub
2. Deploy on Render (Build: `npm install`, Start: `node server.js`)
3. Set all environment variables
4. Set up UptimeRobot → ping `/ping` every 5 min
5. (Optional) Set up R2 → see `SETUP_R2.md`
