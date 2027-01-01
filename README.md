# Blox Fruits AI

An unofficial, fan-made AI assistant for **Blox Fruits** players. Ask questions about builds, combos, raids, grinding, and trades—or upload screenshots and short gameplay clips for instant multimodal analysis.

## Features
- **Multimodal Chat:** Powered by the Gemini API for text, image, and short video clip analysis (up to 3 MB per upload on Vercel serverless).
- **Authentication:** Email Sign-Up/Login and Google OAuth via Supabase Auth.
- **Zero-Build Frontend:** Fast static layout using HTML, CSS, JS, and the Supabase JS CDN SDK.
- **Serverless Backend:** Lightweight Vercel API route (`api/chat.js`) keeping API keys safely server-side.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript (`index.html`, `hero-bg.png`)
- **Backend:** Vercel Serverless Function (`api/chat.js`)
- **Auth:** Supabase Auth (`@supabase/supabase-js@2`)
- **AI:** Google Gemini API (`GEMINI_API_KEY` environment variable)

## Project Structure
```text
blox-fruits-ai-app/
├── api/
│   └── chat.js
├── hero-bg.png
├── index.html
└── README.md
