**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Dizionario

![Dizionario: snap an object, learn the word](docs/screenshot-dizionario-en.png)

![Dizionario demo: snap, label, quiz, step by step](docs/demo-dizionario-en.gif)

Web app, your **local visual dictionary**: snap objects, label them in 5 languages, quiz yourself with photos, export printable word lists. All data stays on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 📸 Snap the object + write the word in Italian, English, Spanish, French, German
- 🗂️ 8 categories (home, food, animals, clothes, body, travel, work, other), per-category chart
- 🎯 Photo quiz with 4 options, session score + best record
- 🔍 Search in any language, CSV/TXT export, 100% offline, 🌐 5 UI languages

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Dizionario.git
cd BoduareLabs-NEW-Dizionario
```

1. Open `index.html` (or `python3 server.py`).
2. + New: snap an object, write the 5 words, pick the category, Save.
3. Quiz: look at the photo, tap the right word.

## Privacy

Everything stays on your device (localStorage). Internal docs are in Italian.

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
