
# VoiceBoard — Live Speech-to-Text

A single-page web app that transcribes speech to text in real time, with a simple sign-in flow and a dashboard for recording, viewing, and exporting transcripts.

**Live demo:** _add your deployed link here_

## Features

- **Email/password auth** — sign up and sign in, with session persistence so you stay logged in across page reloads
- **Live transcription** — click the mic button to start/stop; words appear on screen as you speak, with interim (in-progress) text shown differently from finalized text
- **Two transcription engines:**
  - **Browser Web Speech API** (default, no setup) — works out of the box in Chrome/Edge
  - **Deepgram real-time API** (optional) — paste a Deepgram API key to stream microphone audio over a WebSocket for higher-accuracy, punctuated transcription
- **Live waveform animation** while recording
- **Session stats** — live word count, character count, and recording duration
- **Transcript actions** — copy to clipboard, download as `.txt`, or clear
- **Dark, responsive UI** built with plain CSS (no frameworks)

## Tech Stack

- **Frontend only** — vanilla HTML, CSS, and JavaScript (single file, no build step, no backend)
- **Speech recognition:**
  - `SpeechRecognition` / `webkitSpeechRecognition` (Web Speech API) as the default engine
  - [Deepgram](https://deepgram.com/) streaming API via raw `WebSocket`, with manual audio capture (`getUserMedia`), resampling to 16kHz, and PCM16 encoding via the Web Audio API (`AudioContext` + `ScriptProcessorNode`)
- **Persistence:** `localStorage` for user accounts and session state (client-side only — see note below)
- **Fonts:** Inter (UI) and JetBrains Mono (transcript) via Google Fonts

## Getting Started

No installation or build step required.

1. Clone the repo:
   ```bash
   git clone https://github.com/Madhankumarajay/Speech-to-Text.git
   ```
2. Open `sde-intern-app.html.html` directly in a browser (Chrome or Edge recommended for full Web Speech API support), or serve it with any static server:
   ```bash
   npx serve .
   ```
3. Sign up with any email/password, then click the mic button and start speaking.

### Using Deepgram (optional)

To use the higher-accuracy streaming engine instead of the browser's built-in one:
1. Get a free API key from [Deepgram](https://console.deepgram.com/).
2. Paste it into the "Deepgram API Key" field on the dashboard and click **Apply**.
3. Start recording as usual — audio will now stream to Deepgram over a WebSocket instead of using the browser API.

## Notes

- This is a demo/assessment project: accounts and sessions are stored in the browser's `localStorage` only (no real backend), so data isn't shared across devices or browsers, and passwords are **not** hashed. Don't reuse a real password when testing.
- The Web Speech API requires Chrome or Edge (or another Chromium-based browser); Firefox and Safari have limited/no support.
- Microphone access requires HTTPS (or `localhost`) — it won't work when opened directly from a non-secure origin in some browsers.
