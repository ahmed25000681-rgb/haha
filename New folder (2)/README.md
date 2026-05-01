# VideoSnatch 🎬

A production-ready, self-contained web app to download videos and audio from **YouTube**, **Facebook**, and **Instagram** — powered by `yt-dlp` and `FastAPI`.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Platforms** | YouTube, Facebook, Instagram |
| **Quality** | High (best video+audio, MP4, ≤1080p) or Audio-only (MP3, 192kbps) |
| **UI** | Dark glassmorphism with animated bento grid |
| **Async** | Non-blocking downloads via thread pool + job polling |
| **Error handling** | User-friendly messages for private/geo-blocked/rate-limited content |

---

## 🚀 Running Locally

### 1 — Prerequisites

```bash
# Python 3.10+
python --version

# ffmpeg (required for audio extraction and video merging)
# Ubuntu / Debian
sudo apt install ffmpeg

# macOS
brew install ffmpeg

# Windows (via Chocolatey)
choco install ffmpeg
```

### 2 — Install & Run

```bash
# Clone / unzip the project
cd videosnatch

# Install Python dependencies
pip install -r requirements.txt

# Start the server
python app.py
# → http://localhost:8000
```

---

## ☁️ Deploying to Render (Free Tier)

1. Push to a GitHub repo.
2. On [render.com](https://render.com) → **New → Web Service**.
3. Set:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python app.py`
   - **Environment**: Python 3
4. Add environment variable if needed: `PORT=8000`
5. Deploy — ffmpeg is pre-installed on Render's build environment.

---

## 🐳 Docker (Optional)

```dockerfile
FROM python:3.12-slim
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8000
CMD ["python", "app.py"]
```

---

## 📁 File Structure

```
videosnatch/
├── app.py           # Everything: FastAPI backend + HTML frontend (single file)
├── requirements.txt # Python dependencies
└── README.md        # This file
```

---

## ⚠️ Legal Notice

This tool is intended for **personal, offline use only**. Always respect platform Terms of Service and content creators' rights. Do not redistribute copyrighted content.
