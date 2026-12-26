# RealVoice — One-Way Live WeChat Caption Translator

**Live App (Open in Desktop Google Chrome):** [https://qxz-777.github.io/realvoice/](https://qxz-777.github.io/realvoice/)

A free, zero-install web app that captures **Grandparents'** incoming voice from **WeChat Desktop** (or a mic / virtual audio cable) in **Google Chrome**, streams it directly to the **Gemini Live API**, and displays large, kid-friendly live English captions with picture emojis and optional split Bluetooth voice routing.

> [!IMPORTANT]
> **Key Requirements & Limitations**
> - **Desktop Google Chrome Only:** Requires **Google Chrome** on desktop (`Chrome 141+` on macOS 14.2+, or Google Chrome on Windows). Safari, Firefox, and phones/tablets are **not supported** (they lack system-audio capture, floating subtitle PiP, and/or Bluetooth speaker routing).
> - **One-Sided Translation Only (`Grandparents → Kid`):** Translates *incoming* WeChat audio on this computer into local English captions (+ optional Bluetooth voice) for your kid. It does **not** translate or send your kid's voice back into WeChat.

## 100% Private (Bring Your Own Key)
- **No backend & no accounts:** Audio streams directly between *your* Chrome browser and Google's Gemini Live API.
- Each family uses their own free Gemini API key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey) — saved locally in their own browser (`localStorage`). Nothing passes through the host website.

## How to Host & Share (Free, 1 Minute)
This folder contains **only** the public static files (`index.html` and `README.md`) — no local scripts, Python server, or personal/private files:

- **Netlify Drop (easiest):** Drag this `share/` folder into [app.netlify.com/drop](https://app.netlify.com/drop) to get an instant `https://` link.
- **GitHub Pages / Cloudflare Pages:** Upload `index.html` and `README.md` to a repository and enable Pages.

## How to Use
1. Open the `https://` link in **Desktop Google Chrome**.
2. Paste your free **Gemini API key** right into the welcome popup (or **Settings**).
3. Click **Start Translating**, pick your **Entire Screen** or **WeChat window**, and check **"Also share system audio"**.
4. *(First time on macOS only: enable **System Settings → Privacy & Security → Screen & System Audio Recording** for Google Chrome if the green **AUDIO** meter stays flat.)*
5. Optional: click **Pop Out Subtitles** for an always-on-top floating caption bar, enable **Show Original** to display the original spoken transcript above the translation, or enable **Speak Translated Voice → 🎧 Pick Bluetooth** to send translated audio strictly to Bluetooth headphones while keeping WeChat on your computer speakers.
