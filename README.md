# enax-businesscard

Minimalistische, responsive Visitenkarten-Seite für enax GmbH. Reines HTML/CSS, ohne Build-Schritt.

## Übersicht
- Statische Seite unter `src/index.html`
- Lokale Variable-Font-Einbindung (`Kufam`)
- Animierende Slogans
- Kontaktinfos mit klickbaren Mail- und Telefon-Links
- Favicon und Logo-SVGs

## Projektstruktur
```
src/
  index.html        # Hauptseite
  favicon.svg       # Favicon
  logo-light.svg    # Helles Logo (SVG)
  logo-dark.svg     # Dunkles Logo (SVG)
  kufam.woff2       # Variable Font
```

## Lokal ansehen
Option A – Python (kein Build nötig):
```bash
python3 -m http.server 5173 --directory src
# Öffnen: http://localhost:5173
```

Option B – Node (falls installiert):
```bash
npx http-server src -p 5173 -c-1
# Öffnen: http://localhost:5173
```

## Anpassen
- Slogans: In `src/index.html` unter `<div class="slogan-container">…</div>` anpassen/erweitern. Bei mehr Zeilen auch die `@keyframes`/`nth-child`-Animationen ergänzen.
- Kontakt: In `src/index.html` im Block `<div class="contact-info">…</div>` Adresse, Telefon (`tel:`) und E-Mail (`mailto:`) ändern.
- Farben/Branding: Im `<style>`-Block anpassen (Primärakzent: `#F2AF0D`).
- Logo: `src/logo-*.svg` ersetzen oder das eingebettete `<svg>` in `index.html` tauschen.
- Schrift: `kufam.woff2` ersetzen und `@font-face` im `<style>` anpassen.

## Deployment
Da die Seite statisch ist, kann sie auf jedem Static Host bereitgestellt werden:
- Netlify: Neues Projekt, Publish-Directory `src/`.
- Vercel: Neues Projekt, Framework „Other“, Output `src/`.
- GitHub Pages: Pages auf Ordner `/src` konfigurieren.
- Eigenes Hosting: Inhalt aus `src/` auf den Webserver kopieren.

Hinweis: Sicherstellen, dass `index.html` als Default-Index dient und SVG/WOFF2 mit korrekten MIME-Types ausgeliefert werden.

## SEO/Meta
- Seitentitel im `<title>` in `index.html`.
- Favicon: `src/favicon.svg` verlinkt; optional PNG-Varianten ergänzen.
- Sprache: `lang="de"` gesetzt; für Mehrsprachigkeit anpassen.

## Lizenz / Rechte
- Prüfen, ob die verwendete Schrift (`kufam.woff2`) und Logos unter Ihrer Lizenz/Berechtigung stehen.
- Das Markenzeichen/Logo der enax GmbH ist geschützt und darf nur mit Zustimmung genutzt werden.
