# Neu in der Beta

🇬🇧 [English version](New-in-the-Beta)

Diese Seite listet, was sich gegenüber der App-Store-Version 4.971 geändert hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.971 |
| **Letzte veröffentlichte Beta (TestFlight)** | 4.972 (Build 3) |
| **Aktuell in Arbeit** | diverse Optimierungen aufgrund von Feedback |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht ausgiebig im Fahrzeug erprobt. Sie können sich bis zur Veröffentlichung ändern.

## Beta in TestFlight: 4.972 (Build 3)

Dieser Build ist als Beta in TestFlight veröffentlicht und enthält alles aus Build 1 und 2. Schwerpunkt: der neue Abfahrtscoach.

- **Abfahrtscoach:** Etwa 45 Minuten vor einer regelmäßigen Autofahrt prüft die App im Hintergrund die Lage auf deiner Route: aktuelle Fahrzeit gegenüber deiner typischen, Stau, Baustellen und Sperrungen (Autobahn GmbH, optional HERE), die erste DWD-Wetterwarnung unterwegs und bei knapper Reichweite die günstigste offene Tankstelle davor (mit Tankerkönig-Schlüssel). Fällt etwas auf, kommt eine Mitteilung mit Empfehlung, etwa „Arbeit: um 7:50 los. Heute 44 statt 30 min – A3 Stau“. Bei freier Fahrt bleibt die App still. Details: [Navigation](Navigation#abfahrtscoach).
- **Widget „Nächste Abfahrt“:** für Sperr- und Homescreen, zeigt Ziel, empfohlene Abfahrt und Lage.
- **Siri:** „Wie komme ich zur Arbeit mit JourneyPulse“ (oder „nach Hause“) nennt die Lage ab deinem Standort, ohne die Navigation zu starten.
- **Einstellung:** Einstellungen → Navigation & Ansagen → „Live-Lage vor Abfahrt prüfen“ (Standard: an).

## Beta in TestFlight: 4.972 (Build 2)

Dieser Build ist als Beta in TestFlight veröffentlicht und enthält alles aus Build 1. Schwerpunkt: weniger Akku- und Datenverbrauch unterwegs, dazu Fehlerbehebungen.

- **Gefahrenmeldungen sparsamer:** Meldungen der Autobahn GmbH werden je Autobahn zwischengespeichert, Mobilithek-Meldungen je Datenquelle. Auf der Autobahn lädt die App dadurch deutlich seltener dieselben Daten neu. Der Abfrageradius beträgt jetzt 2,5 km und passt damit zum Nachladetakt.
- **Akku:** Die Restzeit der Navigation weckt die App im Hintergrund nur noch alle 15 Sekunden. Die Live Activity rechnet erst, wenn ein Update fällig ist. Die Stau-Verzögerung wird alle 500 m bzw. 30 Sekunden neu geschätzt statt bei jedem GPS-Punkt.
- **CarPlay:** Restweg, Manöverabstand und Tempofarbe werden nur bei sichtbarer Änderung aktualisiert. Menü, Gefahrenauswahl und Manöver-Kurztexte gibt es jetzt auch auf Englisch.
- **Offline-Kartendaten:** Beim Import aus der Dateien-App oder iCloud Drive bleibt die Originaldatei erhalten. „Abbrechen“ bricht einen Import jetzt wirklich ab.
- **Fahrterkennung:** Melden Fahrzeug-Beacon und Fahrterkennung fast gleichzeitig den Fahrtbeginn, wird die neue Fahrt nicht mehr sofort wieder beendet.
- **Repariert:** „Arbeitszeiten exportieren (CSV)“ öffnet den Speichern-Dialog, der Link „Gefahr melden“ öffnet direkt den Meldedialog, nach einer iCloud-Wiederherstellung erscheinen Fahrten und Arbeitszeiten sofort, die Live Activity zeigt den Ladezustand.
- **Aufzeichnungen:** Tageszusammenfassung und Fahrtdetails ruckeln bei langen Fahrten nicht mehr.
- **Bedienung:** „Verlauf löschen“ (Orte) und „Debug-Log löschen“ fragen nach. Der Einstellungs-Assistent bleibt nach einem Tab-Wechsel nicht mehr im Ladezustand hängen.

## Beta in TestFlight: 4.972 (Build 1)

Dieser Build ist als Beta in TestFlight veröffentlicht und baut auf der App-Store-Version 4.971 auf. Schwerpunkt: Optimierungen und Reaktionen auf euer Feedback.

- **Suchleisten:** In **Orte** und **Einstellungen** steht die Suchleiste direkt unter dem Titel. Du musst die Liste nicht mehr erst herunterziehen.
- **Stummschalter:** Unter Einstellungen → Audioausgabe legt der neue Schalter „Stummschalter beachten“ fest, ob bei stummgeschaltetem iPhone Ansagen und Warntöne aus dem iPhone-Lautsprecher still bleiben. Über CarPlay, Bluetooth oder Kopfhörer sind sie weiter zu hören, Musik wird dort weiter leiser gestellt. Standard ist aus, wie bisher. Details: [Einstellungen](Einstellungen).

Was in 4.971 neu war, steht in den Versionshinweisen im App Store.
