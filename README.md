# Old Guardians – Horde-Gilde auf WoW Forever

Statische Homepage (reines HTML/CSS, kein JavaScript).

## Struktur
- `index.html` – die Seite (läuft über GitHub Pages und Vercel ohne Anpassung)
- `css/style.css` – Gestaltung und Animationen (Schriften eingebettet, keine externen Abhängigkeiten)
- `assets/` – Horde-Banner als Fraktionsmotiv, in feste Querstange und beweglichen Stoff geteilt
- `screenshots/` – echte Browser-Screenshots (Desktop 1440 px, Mobil 390 px)
- `old-guardians-vorschau.html` – eigenständige Vorschau mit allen Ressourcen eingebettet
  (per Doppelklick offline betrachtbar; nicht für den Livegang gedacht)

## Veröffentlichung
- **Vercel:** Projekt mit diesem Ordner verbinden, Framework „Other“, Ausgabeverzeichnis `/` – keine Build-Schritte nötig.
- **GitHub Pages:** Repository → Settings → Pages → Branch `main` / Ordner `/ (root)`.

## Hinweise
- Alle Discord-Einstiege führen zuerst zum sichtbaren Hinweis zum Miteinander; erst der
  Button „Discord-Einladung öffnen“ ruft die Einladung auf.
- `prefers-reduced-motion` wird vollständig respektiert (ruhende, voll gestaltete Szene).
- Gildenwappen und eigene Screenshots werden später nachgereicht; das Horde-Banner wird
  ausschließlich als Fraktionsmotiv verwendet.
