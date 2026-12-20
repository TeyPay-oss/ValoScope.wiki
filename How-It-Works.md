# How It Works

**English** · [Deutsch](#deutsch)

ValoScope is a Python backend plus a web interface. Both run locally and are packed into a single `.exe`.

```
Riot Client (local) ──┐
Riot game servers ────┼──► Python backend ──► SQLite (%APPDATA%\ValoScope)
valorant-api.com ─────┤          │
GitHub (updates) ─────┘          ▼
                      HTTP server on 127.0.0.1
                                 │
                                 ▼
                App window (pywebview / WebView2)
```

**Languages and libraries:** Python 3.12 with `requests`, `pywebview` and `pyooz` (Oodle decompressor for replays); JavaScript, HTML and CSS without a framework, charts drawn as SVG; SQLite.

**Backend (`valoscope/`):** `riot.py` (lockfile, login, Riot endpoints), `service.py` (game state, live match, sync), `server.py` (local HTTP server and JSON API), `db.py` (SQLite), `content.py` (game data from valorant-api.com), `analysis.py`, `coach.py`, `deaths.py`, `scout.py`, `prediction.py`, `insights.py` (evaluations), `replay.py` and `ue_replay.py` (Unreal Engine 5 replay stream), `utility.py` (utility detection), `updater.py`, `i18n.py`, `mock.py` (demo mode).

**Frontend (`web/`):** `index.html`, `app.js` (all pages, charts, overlay), `style.css`, `i18n.js`. The interface gets its data via `fetch` from the local API.

**Window:** `pywebview` opens a normal Windows window with Microsoft's WebView2 (Edge engine); the overlay is a second, always-on-top window.

**Building the exe:** see [[Building and Releasing]].

---

## Deutsch

ValoScope besteht aus einem Python-Backend und einer Weboberfläche. Beides läuft lokal und wird zu einer einzigen `.exe` gepackt (Schaubild oben).

**Sprachen und Bibliotheken:** Python 3.12 mit `requests`, `pywebview` und `pyooz` (Oodle-Entpacker für Replays); JavaScript, HTML und CSS ohne Framework, Diagramme als SVG; SQLite.

**Backend (`valoscope/`):** `riot.py` (Lockfile, Anmeldung, Riot-Endpunkte), `service.py` (Spielstatus, Live-Match, Sync), `server.py` (lokaler HTTP-Server und JSON-API), `db.py` (SQLite), `content.py` (Spieldaten von valorant-api.com), `analysis.py`, `coach.py`, `deaths.py`, `scout.py`, `prediction.py`, `insights.py` (Auswertungen), `replay.py` und `ue_replay.py` (Replay-Strom der Unreal Engine 5), `utility.py` (Utility-Erkennung), `updater.py`, `i18n.py`, `mock.py` (Demo-Modus).

**Frontend (`web/`):** `index.html`, `app.js` (alle Seiten, Diagramme, Overlay), `style.css`, `i18n.js`. Die Oberfläche holt ihre Daten per `fetch` von der lokalen API.

**Fenster:** `pywebview` öffnet ein normales Windows-Fenster mit Microsofts WebView2 (Edge-Engine); das Overlay ist ein zweites Fenster im Vordergrund.

**Bau der Exe:** siehe [[Building and Releasing]].
