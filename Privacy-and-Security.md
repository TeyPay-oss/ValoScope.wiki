# Privacy and Security

**English** · [Deutsch](#deutsch)

## Privacy
- **No server, no tracking.** ValoScope has no server of its own and sends no usage data. The developer never sees your data.
- **What is stored:** your matches and those of the players in them (Riot IDs, ranks, stats), your settings and a log, all only on your PC in `%APPDATA%\ValoScope`.
- **Connections:** the Riot Client and Riot's game servers (with your own login, like the game itself), valorant-api.com for names and images, GitHub for the update check. These services see your IP address, as with any website.
- **Streamer mode is respected:** for hidden players no name, peak or history is loaded, they aren't scouted and get no party detection.
- **Delete everything:** close ValoScope and delete `%APPDATA%\ValoScope`.
- **Diagnostics** (Settings → Copy diagnostics) contain no names, IDs or user paths.

## Security
- ValoScope never reads game memory and changes nothing in the game.
- The local server only listens on `127.0.0.1`, only answers requests for `127.0.0.1`/`localhost` (protection against DNS rebinding) and only accepts changes with the `X-ValoScope` header.
- Updates are only installed if the SHA-256 checksum from the release matches.
- **Fixed in 0.4.4:** before that version, a prepared website open in your browser could have read ValoScope's data and changed settings while the app was running (DNS rebinding). Your Riot login was never exposed. Please update.

---

## Deutsch

## Datenschutz
- **Kein Server, kein Tracking.** ValoScope hat keinen eigenen Server und sendet keine Nutzungsdaten. Der Entwickler sieht deine Daten nie.
- **Was gespeichert wird:** deine Matches und die der Spieler darin (Riot IDs, Ränge, Statistiken), deine Einstellungen und ein Log, alles nur auf deinem PC unter `%APPDATA%\ValoScope`.
- **Verbindungen:** Riot Client und Riots Spielserver (mit deiner eigenen Anmeldung, wie das Spiel selbst), valorant-api.com für Namen und Bilder, GitHub für die Update-Prüfung. Diese Dienste sehen wie bei jeder Webseite deine IP-Adresse.
- **Streamer-Modus wird respektiert:** Bei versteckten Spielern werden kein Name, kein Peak und keine Historie geladen, sie werden nicht gescoutet und bekommen keine Party-Erkennung.
- **Alles löschen:** ValoScope schließen und `%APPDATA%\ValoScope` löschen.
- **Diagnose** (Einstellungen → Diagnose kopieren) enthält keine Namen, IDs oder Benutzerpfade.

## Sicherheit
- ValoScope liest nie den Spielspeicher und verändert nichts am Spiel.
- Der lokale Server lauscht nur auf `127.0.0.1`, antwortet nur auf Anfragen an `127.0.0.1`/`localhost` (Schutz vor DNS-Rebinding) und nimmt Änderungen nur mit dem Header `X-ValoScope` an.
- Updates werden nur installiert, wenn die SHA-256-Prüfsumme aus dem Release passt.
- **Behoben in 0.4.4:** Vor dieser Version hätte eine präparierte Webseite im Browser bei laufender App ValoScopes Daten auslesen und Einstellungen ändern können (DNS-Rebinding). Deine Riot-Anmeldung war nie betroffen. Bitte aktualisieren.
