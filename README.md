# LinguaKu AI Microservice - Whisper Speech-to-Text

Production-ready AI microservice for audio transcription using OpenAI Whisper.

## 🚀 Quick Deploy to Render.com

### Step 1: Create Web Service
1. Go to https://render.com/
2. Click "New +" → "Web Service"
3. Connect your GitHub repo: `Whisper-AI-Python-LinguaKu`
4. Configure:
   - **Name**: linguaku-whisper-ai
   - **Environment**: Docker
   - **Region**: Choose closest to your users
   - **Branch**: main
   - **Dockerfile Path**: ./Dockerfile (default)

### Step 2: Configure Environment
- **Port**: 3000 (auto-detected from Dockerfile)
- **Health Check Path**: /health
- **Auto-Deploy**: Yes

### Step 3: Deploy
- Click "Create Web Service"
- Wait 5-10 minutes for first build
- Copy the public URL (e.g., `https://linguaku-whisper-ai.onrender.com`)

## 🧪 Test the Service

### Health Check
```bash
curl https://your-service.onrender.com/health
```

Expected response:
```json
{
  "status": "UP",
  "service": "LinguaKu AI",
  "whisper_loaded": true,
  "timestamp": "2025-12-24T..."
}
```

### Transcribe Audio
```bash
curl -X POST https://your-service.onrender.com/transcribe \
  -F "file=@audio.wav"
```

Expected response:
```json
{
  "success": true,
  "transcription": "hello how are you",
  "duration": 2.5,
  "language": "en"
}
```

## 🔗 Connect to Railway Backend

In your Railway backend, add environment variable:
```
PYTHON_AI_URL=https://your-whisper-service.onrender.com
```

Then redeploy Railway backend.

## 📁 Project Structure

```
/
├── Dockerfile           # Production Docker config
├── ai_service.py        # FastAPI application
├── requirements.txt     # Python dependencies
├── .gitignore          # Ignore unnecessary files
└── README.md           # This file
```

## ⚙️ Technical Details

- **Framework**: FastAPI + Uvicorn
- **Model**: faster-whisper (optimized Whisper)
- **Port**: 3000 (Render.com standard)
- **Audio Processing**: ffmpeg (installed via Docker)
- **Max File Size**: 10MB
- **Response Time**: 2-5 seconds per audio

## 🆓 Free Tier Limitations

Render.com free tier:
- Service "sleeps" after 15 minutes of inactivity
- First request after sleep takes 30-60 seconds
- 750 hours/month free usage
- Sufficient for demo and presentations

## 🐛 Troubleshooting

**Service sleeping?**
- First request wakes it up (wait 30-60s)
- Keep pinging /health every 10 minutes to keep alive

**Transcription fails?**
- Check file size < 10MB
- Ensure audio format is supported (WAV, MP3, M4A, etc.)
- Check Render logs for errors

**Build fails?**
- Verify Dockerfile is at repo root
- Check requirements.txt versions
- Review Render build logs

## 📞 Support

For issues, check:
1. Render.com logs
2. Railway backend logs
3. GitHub repo issues

---

**Ready for production deployment and academic presentations! 🎉**
