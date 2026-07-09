# 🔵 NEXUS — Your Personal J.A.R.V.I.S.

A beautiful, voice-controlled personal assistant that lives on your phone. Built as an installable **Progressive Web App** — no Play Store, no build tools, no API keys, no backend. One HTML file does it all.

> *"At your service. All systems are green."*

![NEXUS](icons/icon-192.png)

## ✨ What Nexus can do

| Category | Say things like… |
|---|---|
| 🎙️ **Voice control** | Tap the core / mic and speak, or enable the **“Hey Nexus”** wake word |
| 🗣️ **Talks back** | Pick from your phone's voices, tune speech rate & pitch |
| ⚡ **Device diagnostics** | "run diagnostics", "battery status", "network status" |
| ☁️ **Live weather** | "what's the weather", "do I need an umbrella" (free Open-Meteo API, uses your location) |
| 🚀 **App launcher** | "open WhatsApp / YouTube / Spotify / Instagram / Maps / Netflix…" (25+ apps) |
| ✉️ **Mail** | "check my mail", "search mail for invoices" |
| 📞 **Calls & SMS** | "call 98765 43210", "text 98765 43210 saying I'm on my way", "WhatsApp 919876543210 saying hello" |
| 🧠 **Knowledge** | "who is Nikola Tesla", "what is quantum computing" (Wikipedia) |
| 🔎 **Search & media** | "search for iron man suits", "play Believer", "YouTube lo-fi beats" |
| 🗺️ **Navigation** | "navigate to the airport", "where is the nearest cafe" |
| 🧮 **Calculator** | "what is 18 percent of 4500", "calculate 25 times 8" |
| ⏱️ **Timers & reminders** | "set a timer for 10 minutes", "remind me to drink water in 30 minutes" (with notifications + vibration) |
| 📝 **Notes** | "take a note buy milk", "show my notes", "clear notes" |
| 🎭 **Fun** | "tell me a joke", "flip a coin", "roll a dice" |
| 🖥️ **Live HUD** | Real-time battery, network type & speed, weather and OS readouts |

Plus: animated arc-reactor core, drifting starfield, glassmorphic sci-fi UI, offline support, and it remembers your name.

## 📲 Put it on your phone (2 minutes)

The easiest way is **GitHub Pages** (free hosting — HTTPS is required for the mic, location and notifications):

1. On GitHub, open this repository → **Settings → Pages**.
2. Under *Build and deployment*, set **Source: Deploy from a branch**, pick branch **main**, folder **/ (root)** → Save.
3. Wait ~1 minute, then on your phone open:
   `https://<your-username>.github.io/<repo-name>/Nexus%20Assistant/`
4. In Chrome, tap **⋮ → Add to Home screen → Install**.
5. Launch NEXUS from your home screen — it runs full-screen like a native app.
6. Allow **microphone**, **location** and **notification** permissions when asked.
7. Open ⚙️ settings inside Nexus: set your name, pick a voice, and (optionally) arm the **“Hey Nexus”** wake word.

> 💡 Quick local test on a computer: `python3 -m http.server` inside this folder, then visit `http://localhost:8000`.

## 🎙️ Voice tips

- **Tap-to-talk:** tap the glowing core or the mic button, then speak.
- **Wake word:** enable it in settings, then just say *“Hey Nexus, what's the weather?”* hands-free. (Keeps the mic hot — uses more battery. Android Chrome only.)
- Everything also works by **typing** — handy in quiet places.

## 🔒 Privacy & honest limitations

- **Everything stays on your phone.** Notes, reminders and settings live in your browser's local storage. There is no server and no tracking. The only network calls are to Open-Meteo (weather) and Wikipedia (knowledge).
- **A web app cannot read other apps' private data** — no app should be able to silently read your inbox or WhatsApp chats. Nexus deep-links you *into* the right app/screen instead (e.g. it opens Gmail pre-filtered to your search).
- Speech recognition uses your phone's built-in engine (Google's, on Android).
- Reminders fire while Nexus is open or in the background; the OS may stop them if it kills the tab to save battery.

## 🛠️ Tech

- **Zero dependencies** — vanilla HTML/CSS/JS in a single file
- Web Speech API (recognition + synthesis) · Battery API · Network Information API · Geolocation · Notifications · Vibration · Storage Estimate
- Open-Meteo & Wikipedia REST (both free, key-less, CORS-enabled)
- Service worker + web manifest → installable, offline-capable PWA

## 🧩 Make it yours

- Add app shortcuts: edit the `APPS` map in `index.html`.
- Add new voice commands: push a `{ re: /pattern/, run: fn }` entry into the `INTENTS` array.
- Add jokes to `JOKES`, greetings to `GREET_REPLIES`.
