# UniMathe Landingpage

Statische Seite (HTML/CSS/Vanilla JS), kein Build-Schritt.

| Pfad | Datei | Zweck |
|---|---|---|
| `/` | `index.html` | Landingpage (Mobile-Layout bis 759 px, Desktop ab 760 px) |
| `/go` | `go/index.html` | Download-Link für Buttons und TikTok-Bio |
| `/go/<name>` | `go/index.html` | Wie `/go`, wird aber getrennt gezählt (siehe Statistik) |
| `/go/hilfe`, `/go?help=1` | `go/index.html` | Zeigt immer die „Im Browser öffnen“-Anleitung, ohne Weiterleitung |

## Store-Links

Nur in `assets/js/store-config.js` pflegen. Für Android später die Google-Play-URL bei `android` eintragen,
dann leitet `/go` Android-Geräte automatisch weiter.

## Ablauf `/go`

- Instagram-In-App-Browser → kompakte Seite mit Button „Im App Store öffnen“ (schlichter Link auf die Store-URL)
- TikTok-/Facebook-In-App-Browser → Anleitung („Tippe oben rechts auf ⋯ …“)

Die Erkennung läuft in `assets/js/go-detect.js` synchron im `<head>` (nur User-Agent, kein Referrer)
und setzt `<html data-go-view>`, damit beim Laden nichts aufblitzt.
- iPhone/iPad/Desktop im normalen Browser → sofortige Weiterleitung in den App Store
- Android → „Android-Version in Vorbereitung“ (bis ein Play-Store-Link eingetragen ist)

## Statistik (Vercel Web Analytics)

Gezählt werden nur Seitenaufrufe (kostenloser Tarif, keine Custom Events). Deshalb hat jeder Button
einen eigenen Pfad, der im Dashboard unter „Pages“ erscheint:

| Pfad | Bedeutung |
|---|---|
| `/go/web-kopf`, `/go/web-hero`, `/go/web-ende` | Buttons im Desktop-Layout |
| `/go/mobil-hero`, `/go/mobil-ende`, `/go/mobil-leiste` | Buttons im Mobile-Layout |
| `/go/support` | Links auf der Support-Seite |
| `/go/android` | „bei Google Play“, leitet immer zu Google Play |
| `/go/hilfe` | „Probleme beim Öffnen?“ |
| `/go/kopiert` | Link aus der Anleitung kopiert und geöffnet |
| `/go/tiktok`, `/go/instagram`, … | Frei wählbar für Bio-Links, keine Änderung am Code nötig |

`/go` wartet vor der Weiterleitung höchstens 600 ms auf die Zählung.

## Lokal testen

```bash
python3 -m http.server 4173
```

## Vercel

Framework Preset „Other“, Build Command leer, Output Directory leer bzw. `.` (Root).
`design/` enthält den Original-Export und wird per `.vercelignore` nicht ausgeliefert.

## Rechtliches

| Pfad | Kurzadresse | Datei |
|---|---|---|
| `/impressum` | `/imprint` | `impressum/index.html` |
| `/datenschutz` | `/privacy` | `datenschutz/index.html` |
| `/agb` | `/terms` | `agb/index.html` |
| `/support` | `/hilfe` | `support/index.html` (FAQ, Kontakt) |
