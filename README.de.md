**🇩🇪 Deutsch** | [🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md)

# ★ Dizionario

![Dizionario: snap an object, learn the word](docs/screenshot-dizionario-de.png)

![Dizionario demo: snap, label, quiz, step by step](docs/demo-dizionario-de.gif)

Web-App, dein **lokales Bildwörterbuch**: Objekte fotografieren, in 5 Sprachen beschriften, mit Fotos abfragen, druckbare Listen exportieren. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 📸 Objekt fotografieren + Wort auf Italienisch, Englisch, Spanisch, Französisch, Deutsch schreiben
- 🗂️ 8 Kategorien (Zuhause, Essen, Tiere, Kleidung, Körper, Reise, Arbeit, Sonstiges), Diagramm pro Kategorie
- 🎯 Foto-Quiz mit 4 Optionen, Sitzungspunkte + Rekord
- 🔍 Suche in jeder Sprache, CSV/TXT-Export, 100% offline, 🌐 5 Sprachen

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Dizionario.git
cd BoduareLabs-NEW-Dizionario
```

1. `index.html` öffnen (oder `python3 server.py`).
2. + Neu: Objekt fotografieren, 5 Wörter schreiben, Kategorie wählen, Speichern.
3. Quiz: Foto ansehen, richtiges Wort tippen.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Docs sind auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Geschrieben für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern Xeon, 64 GB RAM, dual AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für diese Maschine. Catalina wird weiter unterstützt: unten extra Hinweise für Monterey.

- **Browser**: auf Monterey aktuellen Chrome oder Firefox nutzen (Safari 16 reicht für Basics; Mikro und Diktat am besten auf Chrome). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: im Browser freigeben unter Systemeinstellungen → Datenschutz & Sicherheit; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: auf iPhone/Android Teilen → Zum Homebildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: bei belegtem Port wechseln (`python3 server.py 8085`) oder andere App beenden — das Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
