[tampermonkey-link]: https://www.tampermonkey.net/index.php
[violentmonkey-opera]: https://chrome.google.com/webstore/detail/violent-monkey/jinjaccalgkegednnccohejagnlnfdag
[violentmonkey-link]: https://violentmonkey.github.io
[lemur-browser-link]: https://play.google.com/store/apps/details?id=com.lemurbrowser.exts
[devmode-enable]: https://www.tampermonkey.net/faq.php#Q209
[opera-search-results-access]: https://help.opera.com/en/extensions/content-scripts/
[RFAS-dist]: https://raw.githubusercontent.com/darthalex2014/Remake-For-Ai-Studio/main/Remake_for_AI_Studio.user.js

<div align="center">
  <h1>Remake For AI Studio</h1>
  <p>60-FPS virtualized native chat engine for Google AI Studio with Speech Studio, AI Script Director, Image Studio, Context Manager, Optical PDF, Markdown Export/Import, and Custom Themes.</p>
</div>

> All rights to the original software belong to their respective owners. This userscript is not affiliated with or endorsed by Google.

## Installing the userscript

### Desktop (Tampermonkey / Violentmonkey)

1. Install a userscript manager: **[Tampermonkey][tampermonkey-link]** (or **[Violentmonkey][violentmonkey-opera]** for Opera).
2. Click -> **[Install the script][RFAS-dist]**.

> [!WARNING]
> **Important for Tampermonkey 5.2+ (MV3) users:**
> In **Chromium**-based browsers (Chrome, Edge, Brave, Vivaldi, etc.) you must:
>
> 1. Open the extensions page (`chrome://extensions`) and enable **"Developer mode"** (details in [Tampermonkey documentation][devmode-enable]).
> 2. If you use **Chromium 138+**, open Tampermonkey extension details and enable **"Allow User Scripts"**.

> [!WARNING]
> **For Opera users:**
>
> 1. Use **[Violentmonkey][violentmonkey-opera]** instead of Tampermonkey.
> 2. In the extension settings, enable **"Allow access to search page results"** ([where to find this setting][opera-search-results-access]), otherwise the script will not work.

### Android (Lemur Browser)

1. Install **[Lemur Browser][lemur-browser-link]** from Google Play.
2. Tap the **Extensions icon** (bottom bar) -> **Manage extensions**.
3. Enable **Developer mode** at the bottom, then open **Chrome Web Store** and install **[Tampermonkey][tampermonkey-link]**.
4. Open the **Extensions menu** again and tap **Tampermonkey**.
5. When prompted *"Allow user scripts?"*, tap **Allow**.
6. Download **[Remake_for_AI_Studio.user.js][RFAS-dist]**.
   - If Tampermonkey opens the install screen automatically, tap **Install**.
   - If Tampermonkey does not open automatically, go to **Tampermonkey Dashboard -> Utilities -> Import from file** and select the downloaded file.
7. Tap **Install**, then verify that **Remake for AI Studio** is enabled under **Installed Userscripts** and open [Google AI Studio](https://aistudio.google.com/).

## Features

* **Works on Android!** (via Lemur Browser + Tampermonkey)
* **Rebuilt the chat interface from scratch** with virtualization to get rid of the lag.
* **Overhauled the scrollbar** — now it's actually informative, easy to use, and doesn't lag.
* **Rebuilt the text input box** — you can paste huge walls of text (like, millions of characters) without freezing the tab.
* **Context Manager** — easily hide messages you don't need from the AI's context while keeping them visible in the chat.
* **Accurate token counting** and per-message token display.
* **Chat Export** — export your whole conversation to Markdown in one click.
* **Chat Import** — YOU CAN FINALLY MOVE YOUR CHATS FROM ONE ACCOUNT TO ANOTHER.
* **AI Voice-Over (TTS)** — with an auto-voice mode that reads responses automatically (plus a 2-voice AI Script Director).
* **AI Image Generation** — generate illustrations and wallpapers based on your message context right in the chat.
* **Optical PDF export** — compresses chat history into a PDF that cuts context usage by 3–5x (depending on your language, with \~99–100% recognition accuracy).
* **Download any attached file** directly from the chat.
* **Smart code downloads** — code blocks tagged with `js`, `json`, `py`, etc. now download with the proper file extension instead of `.txt`.
* **2 paste modes for text over 25K chars** — no more cluttering your Google Drive, and you can edit them locally.
* **Download all your prompts.**
* **Modular prompts** (similar to SillyTavern's modular prompts).
* **Auto-collapse code blocks.**
* **Auto-hide AI thoughts** from context.
* **Theme editor** (presets + custom palette builder + layout/font controls).
- **Auto-split PDFs over 50 MB** — automatically splits oversized PDF files into ≤50 MB parts so they upload without hitting AI Studio's limit.
- **Instant response rendering fix** — responses show up immediately as soon as they're ready, with no UI hangs or delayed rendering.
- **Background keep-alive** — generations keep running smoothly even when you switch tabs or minimize the browser (no more Chrome tab freezing).
- **Background notifications** — get a desktop notification as soon as the response finishes generating while you're in another tab or window.
* Plus a ton of smaller fixes and tweaks I built for myself (and probably forgot to list here).

**Are there bugs?** 100% yes, there are probably a few minor visual glitches I missed, but compared to the native AI Studio bugs they're nothing.
