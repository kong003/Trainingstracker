# CLAUDE.md – Trainingstracker

Diese Datei hält fest, was in diesem Projekt passiert ist und warum. Wer hier weiterarbeitet (Mensch oder Agent), liest sie zuerst und **trägt neue Entscheidungen unten im Entscheidungslog nach**.

## Worum es geht

Eine mobile Web-App für den Ganzkörper-Trainingsplan des Nutzers (Anfänger). Sie wird auf dem Handy im Gym benutzt: Sätze eintragen und abhaken, Pausentimer, Fortschritt.

## Trainingsplan (vom Nutzer so festgelegt)

- 3 Einheiten pro Woche, Plan A und B im Wechsel (A–B–A, dann B–A–B)
- **Maximal 3 Übungen pro Training** (ausdrücklicher Wunsch des Nutzers)
- Satzzahl einstellbar (Einstellungen → „Sätze pro Übung“, 1–5, Standard **2**). Ursprünglich 4 Sätze. Zum Wiedereinstieg möchte der Nutzer derzeit nur 2 Sätze pro Übung. Pro Übung kann man mit „+ Satz“ / „− Satz“ in der laufenden Einheit abweichen.
- Jede der 3 Übungen ist ein **Slot mit Alternativen**. Die erste ist der Standard, tauschen geht unter „Technik, Notizen & Übung tauschen“. Die Wahl liegt in `cfg.choice` (`'A0'` → id).
- Plan A: [Beinpresse `lp` | Kniebeuge LH `sq` | Goblet Squat `gs`], [Brustpresse `cp` | Bankdrücken LH `bb` | Bankdrücken KH `db`], [Latzug `lat` | Latzug eng `lng`]
- Plan B: [Rumänisches Kreuzheben KH `rdl` | Kreuzheben LH `dl` | Hip Thrust `hip`], [Schulterdrücken Maschine `sp` | Schulterdrücken KH `sds`], [Rudern Kabel `row` | Rudern Maschine `rm` | Einarmiges KH-Rudern `dbr`]
- RDL ist bewusst der Standard statt klassischem Kreuzheben, weil es für Anfänger leichter zu lernen ist. Klassisches Kreuzheben ist als Alternative wählbar.
- Definitionen in `T` (Name, Wdh.-Bereich `lo`/`hi`, Standardpause `rest`, Gewichtsschritt `step`, Tipps). Kurzhantelübungen haben `step:2`, alle anderen 2,5 kg.
- Pause pro Übung einstellbar: In der Übungskarte öffnet der Knopf „⏱ Pause“ eine Zeitauswahl mit zwei Scroll-Rädern (Minuten 0–9, Sekunden in 5er-Schritten, scroll-snap) und ±15 s. Gespeichert in `cfg.restEx`. Standard: Beinpresse und RDL 120 s, sonst 90 s.
- Steigerung +2,5 kg, sobald in allen Sätzen die obere Wiederholungszahl erreicht ist

## Aufbau

- `index.html`: die komplette App (HTML, CSS und JS in einer Datei, ohne Build-Schritt und ohne Abhängigkeiten außer Google Fonts)
- `manifest.webmanifest` und `icon.svg`: installierbar als PWA („Zum Home-Bildschirm“)
- `sw.js`: Service Worker für die Offline-Nutzung. Er lädt zuerst aus dem Netz und fällt nur ohne Netz auf den Cache zurück. **Bei Änderungen an den Dateien die Konstante `CACHE` hochzählen.**
- `README.md`: Funktionsübersicht für Menschen

### Datenhaltung

- Alles liegt in `localStorage` unter dem Schlüssel `ganzkoerper-v1`. Es gibt keinen Server und kein Konto.
- Struktur: `{ hist: [{date:'YYYY-MM-DD', plan:'A'|'B', dur:Minuten, ex:{<id>:[{kg,r}]}}], draft:{A,B,active,start}, notes:{<id>:text}, cfg:{sets,restEx:{<id>:Sekunden},choice:{<Plan+Slot>:id},snd,vib,auto} }`
- `hist[0]` ist das neueste Training.
- Die Übungs-IDs (Schlüssel in `T`) **nicht umbenennen**, sonst passt der gespeicherte Verlauf nicht mehr. Kommt eine neue Übung dazu, bekommt sie eine neue ID.
- Bei Änderungen am Format müssen alte Daten weiter laden, entweder durch Migration oder durch einen neuen Schlüssel mit Übernahme der alten Daten.
- Export/Import als JSON (Kopieren immer, Datei-Download nur außerhalb des eingebetteten Claude-Artefakts) und Export als CSV.

## Funktionen und woher sie kommen

Abgeleitet aus der Recherche zu Hevy und Strong, App-Store-Bewertungen und Feature-Request-Boards (z. B. Caliber), ausgewählt für Anfänger:

- Automatischer Pausentimer beim Abhaken. Er erscheint **direkt in der Karte der Übung**, bei der gerade abgehakt wurde, und nicht als Leiste am unteren Rand (Wunsch des Nutzers). Technisch wird `#timer` nach jedem Render per `placeTimer()` hinter die `.rows` der Übung `tEx` verschoben, vorher wird er in `body` gerettet, weil `innerHTML` die Liste neu aufbaut. Mit Ton (WebAudio, wird beim ersten Tipp freigeschaltet), Vibration und ±15 s. Er rechnet mit einem Endzeitpunkt, damit er im Hintergrund nicht abdriftet.
- Gewicht vom letzten Mal vorausgefüllt, alte Wiederholungen als „vorher“. Beim Abhaken ohne Eingabe wird der Platzhalter übernommen, und das Gewicht wird in die folgenden leeren Sätze kopiert.
- Steigerungsvorschlag: automatisch + `step` kg
- Gewicht per −/+-Knöpfen neben dem Eingabefeld, in Schritten von `step`
- **Aufwärmen pro Übung:** In jeder Übungskarte steht vor Satz 1 eine Zeile „Aufwärmen“ mit Gewichtsvorschlag (10× 50 %, 5× 70 % des ersten Arbeitsgewichts, gerundet auf `step`) und einem ✓. Das Abhaken startet sofort die normale Pause dieser Übung (`restOf`) in ihrer Karte. Status in `draft[plan]._wu[id]`, zählt nicht zum Verlauf. Einen separaten Aufwärmkasten oben gibt es nicht mehr (Wunsch des Nutzers). Ein altes `_warm`-Array wird ignoriert.
- Technik-Tipps, YouTube-Suchlink und eigene Notizen pro Übung
- Trainingsdauer, Wochenziel 3/3, Rekordmeldung, Fortschrittskurve, Verlauf mit Löschen (Bestätigung durch zweiten Tipp)
- Display wach halten (Wake Lock API), schaltet sich beim ersten Satz einer Einheit automatisch ein
- Hinweis „Gewicht halten“, wenn beim letzten Mal ein Satz unter der unteren Wiederholungszahl lag
- „Weiter“ im Timer springt zur nächsten offenen Übung, wenn die aktuelle fertig ist
- **Bewusst weggelassen:** Hantelscheiben-Rechner und eine große Übungsbibliothek (nur wenige kuratierte Alternativen pro Slot). Der Plan läuft fast nur an Maschinen und mit Kurzhanteln, das wäre unnötiger Ballast für Anfänger.

## Hosting

- Das Repo war erst privat. Weil GitHub Pages bei privaten Repos einen kostenpflichtigen Plan braucht, hat der Nutzer es **öffentlich** gemacht. Im Repo liegt nur Code, keine persönlichen Daten.
- Ziel: GitHub Pages aus `main` / root unter `https://kong003.github.io/Trainingstracker/`. Pages muss in den Repo-Einstellungen eingeschaltet werden (Stand 2026-12-08: eingeschaltet, die Seite läuft).
- Es gibt zusätzlich eine Kopie als privates Claude-Artefakt. Darin ist `localStorage` in eingebetteten Frames, besonders in Safari, weniger zuverlässig. Deshalb ist GitHub Pages die Hauptvariante.

## Entscheidungslog

| Datum | Entscheidung |
|---|---|
| 2026-12-08 | Ganzkörperplan A/B, 3×/Woche, max. 3 Übungen, je 4 Sätze |
| 2026-12-08 | Web-App ohne Framework, eine Datei, Daten in `localStorage` (Nutzer: „lokal in Cookies oder so“ ist ok) |
| 2026-12-08 | Funktionen nach Recherche zu Hevy, Strong und Feature-Requests ausgewählt (siehe oben) |
| 2026-12-08 | Repo erst privat, dann öffentlich gemacht, damit GitHub Pages kostenlos läuft |
| 2026-12-08 | PWA mit Service Worker für Offline-Nutzung im Gym |
| 2026-12-08 | Satzzahl einstellbar, Standard 2 Sätze (Wiedereinstieg ins Training), + Satz / − Satz pro Übung |
| 2026-12-08 | Pausentimer aus der festen Leiste unten in die jeweilige Übungskarte verschoben |
| 2026-12-08 | Pausenzeit pro Übung statt einer globalen Zeit, die globale Einstellung entfällt (alter Wert `cfg.rest` wird ignoriert) |
| 2026-12-08 | Dropdown für die Pausenzeit durch Scroll-Räder ersetzt (Nutzer fand das Dropdown merkwürdig) |
| 2026-12-08 | Aufwärmsätze abhakbar mit Pausentimer (Nutzer: man braucht schon nach dem Aufwärmen eine Pause) |
| 2026-12-08 | Korrektur: keine Pause zwischen den Aufwärmsätzen, nach dem letzten die normale Übungspause (vorher fix 60 s nach jedem) |
| 2026-12-08 | Aufwärmkasten oben entfernt, stattdessen eine Zeile „Aufwärmen“ vor Satz 1 in jeder Übung, ✓ startet die normale Übungspause |
| 2026-12-08 | Übungen pro Slot tauschbar, `cp` umbenannt in „Brustpresse (Maschine)“, `sp` in „Schulterdrücken (Maschine)“ (die IDs bleiben) |
| 2026-12-08 | Gewicht per −/+-Knöpfen, Schrittweite pro Übung |
| 2026-12-10 | Geprüft, nicht umgesetzt: Steuerung über die Mitteilungszentrale (nächster Satz, kg/Wdh. eintragen). Grund: iOS-Web-Apps zeigen keine Aktionsknöpfe in Mitteilungen, Texteingabe in Web-Mitteilungen gibt es auch auf Android nur hinter einem Experimentier-Flag, und zeitgesteuerte lokale Mitteilungen (Notification Triggers) wurden nie ausgeliefert. Dafür bräuchte es eine native App (iOS: Live Activity / Mitteilungsaktionen) |
| 2026-12-08 | Eigene Verbesserungen: Wake Lock automatisch, Hinweis bei verfehlten Wdh., Sprung zur nächsten Übung |

## Regeln für die Weiterarbeit

- Diese Datei bei jeder Änderung aktuell halten und neue Entscheidungen ins Log eintragen.
- Die Oberfläche ist auf Deutsch.
- Die App muss auf einem 360 px breiten Handy funktionieren. Bedienelemente sind mindestens 44 px groß, Eingabefelder haben 16 px Schrift, damit iOS nicht zoomt.
