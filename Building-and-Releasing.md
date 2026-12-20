# Building and Releasing

**English** · [Deutsch](#deutsch)

## Run from source
1. Install Python 3.10 or newer ("Add to PATH").
2. Run `INSTALL.bat`, then `START.bat`. `START_DEMO.bat` starts with sample data, no Valorant needed.
3. Options: `python main.py --browser` opens the app in the browser, `--port 8800` sets a fixed port, `--demo` uses sample data.

## Build the exe locally
`BUILD_EXE.bat` uses **PyInstaller** to pack Python, all libraries, the `web/` folder and the icon into `dist\ValoScope.exe` (`--onefile --noconsole --icon assets/valoscope.ico`) and writes the SHA-256 checksum. Icons are generated from the SVG sources in `assets/` with `python tools/make_icon.py`.

## Publish a release
1. Raise `__version__` in `valoscope/version.py` and write `RELEASE_NOTES.md` (English first, then German).
2. Push both to `main`.

GitHub Actions (`.github/workflows/release.yml`) then builds the exe on Windows, checks the translations (`tools/check_i18n.py`), creates `ValoScope.exe.sha256`, the tag and the release. Installed apps offer the update automatically. Database schema changes need an entry in `MIGRATIONS` in `valoscope/db.py`.

## License
GPL-3.0, because the replay decompressor `pyooz` requires it.

---

## Deutsch

## Aus dem Quellcode starten
1. Python 3.10 oder neuer installieren („Add to PATH“).
2. `INSTALL.bat`, danach `START.bat` ausführen. `START_DEMO.bat` startet mit Beispieldaten, ohne Valorant.
3. Optionen: `python main.py --browser` öffnet die App im Browser, `--port 8800` legt den Port fest, `--demo` nutzt Beispieldaten.

## Exe lokal bauen
`BUILD_EXE.bat` packt mit **PyInstaller** Python, alle Bibliotheken, den Ordner `web/` und das Icon in `dist\ValoScope.exe` (`--onefile --noconsole --icon assets/valoscope.ico`) und schreibt die SHA-256-Prüfsumme. Die Icons erzeugt `python tools/make_icon.py` aus den SVG-Vorlagen in `assets/`.

## Release veröffentlichen
1. `__version__` in `valoscope/version.py` erhöhen und `RELEASE_NOTES.md` schreiben (erst Englisch, dann Deutsch).
2. Beides auf `main` pushen.

GitHub Actions (`.github/workflows/release.yml`) baut dann die Exe unter Windows, prüft die Übersetzungen (`tools/check_i18n.py`) und erstellt `ValoScope.exe.sha256`, Tag und Release. Installierte Apps bieten das Update automatisch an. Änderungen am Datenbankschema brauchen einen Eintrag in `MIGRATIONS` in `valoscope/db.py`.

## Lizenz
GPL-3.0, weil der Replay-Entpacker `pyooz` diese Lizenz verlangt.
