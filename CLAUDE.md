# CLAUDE.md – YearInPixels

Single-File-PWA der mvs2-App-Familie unter `/YearInPixels/`: dein Jahr als Pixel-Tracker im Bullet-Journal-Stil (12 × 31-Raster je Ebene).
Erfasst selbst nichts, liest nur eigene Einträge aus DailyMind, MigraLog, PegelTracker und TravelBase. Kein Build, kein npm: reines HTML/CSS/JS, supabase-js per CDN.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (`V=P+"vNN"`, neue Datei in `CORE`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Nur URL + öffentlicher Publishable Key im Code; niemals `service_role`/secret Key.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: CSS (`<style>`, kompakt geschrieben), Markup, Logik |
| `sw.js` | Service Worker |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `manifest.json`, `icon.svg`, `icon.png`, `apple-touch-icon.png`, `icons/` | PWA |
| `README.md`, `PRODUCT.md` | Beschreibung, Entscheidungen |

## Hinweise
- Liest `dailymind_entries`, `migralog_entries`, `pegel_drinks`, RPC `travelbase_my_trips`; eigene Tabelle nur `yearinpixels_settings`; Zugang RPC `yearinpixels_is_member`. Ändert sich ein Schema der Quell-Apps, hier mitziehen.
- Eigene Optik (Papier, Handschrift `--hand`, Farben `--k01…`) statt reinem Dashboard-Stil.

## Supabase
- Gemeinsames Core-Projekt, supabase-js `2.45.4` per CDN. **Schema liegt ausschließlich im Repo `supabase-core`** (Präfix `yearinpixels_`): Schemaänderung = dort neue Migration + Test, eigener Commit dort.

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Raster bis 1200 px (ab 1600 px 1440 px); Hover nur mit Maus, Touch-Block `(pointer:coarse)` vor dem Handy-Block `max-width:767.98px`. Die Pixel-Zellen sind bewusst klein (Raster), alle Knöpfe ≥ 44 px.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
