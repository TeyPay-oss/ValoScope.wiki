# Troubleshooting

**English** · [Deutsch](#deutsch)

- **"No lockfile found":** the Riot Client isn't running. Start it; ValoScope connects automatically.
- **Live table stays empty:** check `%APPDATA%\ValoScope\valoscope.log`. Riot sometimes changes fields after Valorant patches.
- **Rate limit (429):** set "Match details per player" to 0 or 1 in the settings, or turn off scouting.
- **Overlay not visible over the game:** set Valorant to "Windowed fullscreen"; Windows hides other windows in exclusive fullscreen.
- **No utility analysis:** download the replay in Valorant (Career → Match) and check the replay folder in the settings.
- **Old icon in the taskbar:** Windows caches icons; recreate the shortcut or restart the PC.
- **Windows warning on start:** the exe isn't code-signed; "More info → Run anyway".

**Reporting a bug:** Settings → **Copy diagnostics** copies version, status and recent log lines without names, IDs or user paths. Paste it into a GitHub issue: https://github.com/TeyPay-oss/ValoScope/issues

---

## Deutsch

- **„Keine Lockfile gefunden“:** Der Riot Client läuft nicht. Starte ihn; ValoScope verbindet sich automatisch.
- **Live-Tabelle bleibt leer:** `%APPDATA%\ValoScope\valoscope.log` ansehen. Riot ändert nach Valorant-Patches manchmal Felder.
- **Rate-Limit (429):** In den Einstellungen „Match-Details pro Spieler“ auf 0 oder 1 setzen oder das Scouting ausschalten.
- **Overlay über dem Spiel nicht sichtbar:** Valorant auf „Vollbild im Fenster“ stellen; im exklusiven Vollbild blendet Windows andere Fenster aus.
- **Keine Utility-Auswertung:** Replay in Valorant herunterladen (Karriere → Match) und den Replay-Ordner in den Einstellungen prüfen.
- **Altes Icon in der Taskleiste:** Windows speichert Icons zwischen; Verknüpfung neu anlegen oder PC neu starten.
- **Windows-Warnung beim Start:** Die Exe ist nicht signiert; „Weitere Informationen → Trotzdem ausführen“.

**Fehler melden:** Einstellungen → **Diagnose kopieren** kopiert Version, Status und letzte Log-Zeilen ohne Namen, IDs und Benutzerpfade. In ein GitHub-Issue einfügen: https://github.com/TeyPay-oss/ValoScope/issues
