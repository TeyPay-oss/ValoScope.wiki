# Replays and Utility

**English** · [Deutsch](#deutsch)

## Getting replays
In Valorant, open **Career → Match** and download the replay. Replays (`.vrf`) are saved in `%LOCALAPPDATA%\VALORANT\Saved\Demos` by default; the folder can be changed in the settings. ValoScope analyses each new file once in the background (a few seconds) and links it to the match via the match ID in the file, also for replays you download days later.

## What is detected
Every ability with time, position, duration, caster and its real name from the game data, including buy-phase setups: smokes, walls, flashes and concussions, recon, mollies, traps, heals, ultimates. For flashes and drones the replay often only knows where they were thrown from; the tooltip says so.

## How it's rated
- **Smokes:** between the teams, too close to your own team, or deep in enemy space; blocked sightlines, kills through the smoke, duels won nearby, timing, post-plant
- **Flash, concuss, recon, traps, damage:** did your team get a kill nearby shortly after?
- The page adapts to the agent; with a single match selected, stats and tips apply to that match only.

## Agent coverage
Checked against real replays: Breach, Brimstone, Chamber, Clove, Cypher, Fade, Gekko, Harbor, Hush, Iso, Jett, Killjoy, Miks, Neon, Omen, Phoenix, Raze, Reyna, Sage, Skye, Sova, Tejo, Vyse, Waylay, Yoru.
Not yet checked (general rules): Astra, Deadlock, KAY/O, Veto, Viper. Known gap: Neon's ultimate isn't recorded. Replays with these agents help improve the analysis.

Test without the app: `python -m valoscope.utility <file.vrf>`

---

## Deutsch

## Replays besorgen
In Valorant **Karriere → Match** öffnen und das Replay herunterladen. Replays (`.vrf`) landen standardmäßig in `%LOCALAPPDATA%\VALORANT\Saved\Demos`; der Ordner lässt sich in den Einstellungen ändern. ValoScope wertet jede neue Datei einmal im Hintergrund aus (wenige Sekunden) und ordnet sie über die Match-ID in der Datei dem Match zu, auch bei Replays, die du erst Tage später lädst.

## Was erkannt wird
Jede Fähigkeit mit Zeit, Position, Dauer, Werfer und echtem Namen aus den Spieldaten, auch Setups in der Kaufphase: Smokes, Wände, Flashes und Concuss, Aufklärung, Molotovs, Fallen, Heilung, Ultimates. Bei Flashes und Drohnen kennt das Replay oft nur den Wurfort; der Tooltip sagt das dann.

## Wie bewertet wird
- **Smokes:** zwischen den Teams, zu nah am eigenen Team oder tief im Gegnerraum; blockierte Sichtlinien, Kills durch den Smoke, gewonnene Duelle in der Nähe, Timing, Post-Plant
- **Flash, Concuss, Aufklärung, Fallen, Schaden:** Hat dein Team kurz danach in der Nähe einen Kill gemacht?
- Die Seite passt sich dem Agenten an; bei einem einzelnen Match gelten Werte und Tipps nur für dieses Match.

## Abgedeckte Agents
An echten Replays geprüft: Breach, Brimstone, Chamber, Clove, Cypher, Fade, Gekko, Harbor, Hush, Iso, Jett, Killjoy, Miks, Neon, Omen, Phoenix, Raze, Reyna, Sage, Skye, Sova, Tejo, Vyse, Waylay, Yoru.
Noch nicht geprüft (allgemeine Regeln): Astra, Deadlock, KAY/O, Veto, Viper. Bekannte Lücke: Neons Ultimate wird nicht erfasst. Replays mit diesen Agents helfen, die Auswertung zu verbessern.

Ohne App testen: `python -m valoscope.utility <datei.vrf>`
