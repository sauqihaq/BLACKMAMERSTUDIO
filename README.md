# BlackMamer Studio 🎵

Roblox Audio Converter — convert & download audio with speed adjustment for Roblox.

## Deploy ke Railway (Recommended)

### Langkah-langkah:

1. **Buat repo GitHub baru** (bisa private)
   ```
   git init
   git add .
   git commit -m "BlackMamer Studio"
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```

2. **Buka [railway.app](https://railway.app)** → Login dengan GitHub

3. **New Project → Deploy from GitHub repo** → pilih repo yang baru dibuat

4. Railway otomatis detect Dockerfile dan build

5. Setelah deploy selesai, klik **Settings → Networking → Generate Domain**

6. Share URL ke siapapun! ✅

---

## Struktur File

```
blackmamer-studio/
├── server.js          ← Backend (Express + yt-dlp + ffmpeg)
├── package.json
├── Dockerfile
├── .gitignore
└── public/
    └── index.html     ← Frontend (langsung serve dari server)
```

## Local Development

```bash
# Install dependencies
npm install

# Pastikan yt-dlp & ffmpeg terinstall di sistem
yt-dlp --version
ffmpeg -version

# Run
node server.js
# → http://localhost:3001
```

## API Endpoints

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | `/api/health` | Health check |
| GET | `/api/info?url=...` | Get title & thumbnail dari URL |
| POST | `/api/convert-url` | Download & convert audio dari URL |

### POST /api/convert-url
```json
{
  "url": "https://youtube.com/watch?v=...",
  "format": "mp3",
  "speed": 4.3,
  "amp": -2,
  "dur": 350
}
```
