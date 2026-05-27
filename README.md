# 🔧 Pro Media Fixer

> AI-powered media processing platform — fix, convert, and enhance images, videos, and documents.

---

## 🌟 Features

### Image Tools (Free)
- ✅ Remove Background (Remove.bg API)
- ✅ Remove Watermark / Object (ClipDrop AI)
- ✅ Enhance / HDR
- ✅ Portrait Mode
- ✅ Focus / Sharpen
- ✅ Blur / Unblur
- ✅ Compress Image
- ✅ Convert Format (JPG, PNG, WEBP, GIF)

### Video Tools (Free + Premium)
- ✅ Convert Video (MP4, AVI, MKV, MOV, WEBM)
- ✅ Compress Video
- ✅ Trim Video
- ✅ Merge Videos
- ✅ Extract Audio (MP3, AAC, WAV)
- ⭐ Upscale to 4K (Premium only)
- ✅ Remove Watermark

### Document Tools (Free)
- ✅ PDF to Word
- ✅ Word to PDF
- ✅ Image to PDF
- ✅ Merge PDFs
- ✅ Compress PDF
- ✅ Remove Watermark

### Payments
- 💳 Visa / Mastercard
- 📱 MTN Mobile Money
- 📱 Airtel Money
- 💰 PayPal
- Powered by **Flutterwave**

---

## 📁 Project Structure

```
pro-media-fixer/
├── server/
│   ├── server.js              # Express app entry point
│   ├── config/
│   │   ├── auth.js            # JWT middleware
│   │   └── multer.js          # File upload config
│   ├── routes/
│   │   ├── auth.js            # /api/auth
│   │   ├── process.js         # /api/process  ← main tool endpoint
│   │   ├── convert.js         # /api/convert
│   │   ├── payment.js         # /api/payment
│   │   └── files.js           # /api/files
│   ├── services/
│   │   ├── imageService.js    # Sharp + AI APIs
│   │   ├── videoService.js    # FFmpeg operations
│   │   ├── docService.js      # PDF-lib + Mammoth
│   │   └── cleanup.js         # Auto file cleanup
│   ├── uploads/               # Temporary upload storage
│   └── processed/             # Temporary output storage
├── client/
│   ├── index.html             # Landing page
│   ├── tools.html             # Tool workspace
│   ├── dashboard.html         # User dashboard
│   ├── pricing.html           # Pricing page
│   ├── signin.html            # Sign in / Sign up
│   ├── payment.html           # Checkout page
│   ├── css/
│   │   ├── main.css           # Shared styles
│   │   ├── home.css           # Landing page styles
│   │   └── tools.css          # Tools page styles
│   └── js/
│       ├── main.js            # Shared JS
│       └── tools.js           # Tools logic
├── .env.example               # Environment variable template
├── package.json
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- FFmpeg (included via `ffmpeg-static`)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and fill in:
- `JWT_SECRET` — any random secret string
- `FLUTTERWAVE_PUBLIC_KEY` — from your Flutterwave dashboard
- `FLUTTERWAVE_SECRET_KEY` — from your Flutterwave dashboard
- `REMOVE_BG_API_KEY` — from remove.bg (free tier available)
- `CLIPDROP_API_KEY` — from clipdrop.co (for object removal)

### 3. Start the Server

```bash
# Development (auto-reload)
npm run dev

# Production
npm start
```

Open **http://localhost:3000** in your browser.

---

## 🌐 Hosting Guide

### Option A: Render.com (Recommended — Free Tier)
1. Push code to GitHub
2. Create a new **Web Service** on Render
3. Set Build Command: `npm install`
4. Set Start Command: `npm start`
5. Add Environment Variables from your `.env`

### Option B: Railway.app
1. Connect GitHub repo
2. Auto-detects Node.js
3. Add environment variables in dashboard
4. Deploy

### Option C: VPS (Ubuntu + Nginx)
```bash
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2
npm install -g pm2

# Start app
pm2 start server/server.js --name pro-media-fixer
pm2 save && pm2 startup

# Nginx reverse proxy
# Point your domain to localhost:3000
```

### Option D: Vercel (Frontend only)
- Frontend (client/) works as static files on Vercel
- Deploy backend separately on Render/Railway

---

## 📱 Android APK

### Method 1: WebView Wrapper (Easy)
1. Create a new Android project in Android Studio
2. Replace `MainActivity.java` content:
```java
WebView webView = findViewById(R.id.webview);
webView.getSettings().setJavaScriptEnabled(true);
webView.loadUrl("https://your-hosted-domain.com");
```
3. Build APK

### Method 2: Capacitor (Recommended)
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Pro Media Fixer" "com.promediafixer.app"
# Copy client/ to www/
cp -r client/* www/
npx cap add android
npx cap open android
# Build signed APK in Android Studio
```

---

## 💳 Flutterwave Setup

1. Register at [flutterwave.com](https://flutterwave.com)
2. Go to Dashboard → Settings → API Keys
3. Copy **Public Key** → `FLUTTERWAVE_PUBLIC_KEY` in `.env`
4. Copy **Secret Key** → `FLUTTERWAVE_SECRET_KEY` in `.env`
5. In `client/payment.html`, replace `'YOUR_FLUTTERWAVE_PUBLIC_KEY'` with your actual public key

---

## 🤖 AI API Keys

| Service | Purpose | Get Key |
|---------|---------|---------|
| Remove.bg | Background removal | [remove.bg/api](https://www.remove.bg/api) |
| ClipDrop | Object removal, upscaling | [clipdrop.co](https://clipdrop.co/apis) |

Both have free tiers. The app works without them (falls back to local processing).

---

## ⚙️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Sign in |
| GET  | `/api/auth/me` | Get current user |
| POST | `/api/process` | Process a file (main endpoint) |
| POST | `/api/process/merge` | Merge multiple files |
| POST | `/api/convert` | Quick format conversion |
| POST | `/api/payment/verify` | Verify Flutterwave payment |
| GET  | `/api/payment/plans` | List pricing plans |
| GET  | `/api/health` | Server health check |

---

## 📋 Pricing

| Plan | Price | Output Quality |
|------|-------|---------------|
| Free | $0 | Up to 1080p |
| Premium Monthly | $1/month | Up to 4K |
| Premium Yearly | $4.6/year | Up to 4K |

---

## 📄 License
MIT © 2025 Pro Media Fixer
