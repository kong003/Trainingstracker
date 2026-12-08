# Ganzkörper-Training

Eine schlanke Web-App fürs Handy, die einen Ganzkörperplan für Anfänger abbildet: zwei Einheiten (Plan A und B) mit je drei Übungen und einstellbarer Satzzahl, im Wechsel dreimal pro Woche.

## Funktionen

- **Plan A / B im Wechsel**: Die App zeigt an, welcher Plan heute dran ist.
- **Vorausgefüllte Werte**: Das Gewicht vom letzten Mal steht schon drin, die Wiederholungen von damals stehen als „vorher“ daneben.
- **Automatischer Steigerungsvorschlag**: Hast du beim letzten Mal in allen Sätzen die obere Wiederholungszahl geschafft, sind automatisch +2,5 kg eingetragen.
- **Automatischer Pausentimer** direkt in der Übungskarte: Er startet, sobald du einen Satz abhakst, und meldet sich mit Ton und Vibration. Die Pausenzeit stellst du pro Übung ein, mit ±15 s passt du sie spontan an.
- **Satzzahl einstellbar** (Standard 2), dazu „+ Satz“ und „− Satz“ pro Übung.
- **Schnelles Abhaken**: Ein Tipp auf ✓ übernimmt die vorgeschlagenen Wiederholungen. Das Gewicht wandert automatisch in die nächsten Sätze.
- **Aufwärmsätze**: Für die erste Übung werden 50 % und 70 % des Arbeitsgewichts vorgeschlagen, zum Abhaken. Nach dem letzten startet die normale Pause.
- **Übung tauschen**: Für jede Übung gibt es gleichwertige Alternativen, z. B. Kniebeuge statt Beinpresse.
- **Gewicht per − / +** in passenden Schritten (2,5 kg, bei Kurzhanteln 2 kg).
- **Technik-Tipps, Video-Link und eigene Notizen** zu jeder Übung, zum Beispiel für die Sitzeinstellung.
- **Trainingsdauer**, **Wochenziel** (3 Trainings) und **Rekord-Meldung** beim Abschließen.
- **Fortschrittskurve** pro Übung und vollständiger **Verlauf**.
- **Display an lassen** (Wake Lock), damit sich das Handy während des Trainings nicht sperrt.
- **Offline nutzbar** und **zum Home-Bildschirm hinzufügbar** (PWA).
- **Sicherung**: Export als JSON oder CSV und Import, zum Beispiel für ein neues Handy.

## Daten

Alles wird lokal im Browser gespeichert (`localStorage`). Es gibt keinen Server und kein Konto. Wenn du die Browserdaten löschst, sind auch die Trainingsdaten weg. Mach deshalb ab und zu eine Sicherung über „Daten sichern & übertragen“.

## Nutzung

Die App besteht nur aus statischen Dateien. Du kannst `index.html` direkt öffnen oder die Dateien auf einen beliebigen statischen Webspace legen. Offline-Modus und „Zum Home-Bildschirm“ funktionieren nur über HTTPS.
