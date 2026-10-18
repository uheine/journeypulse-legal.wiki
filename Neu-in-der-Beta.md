# Neu in der Beta

Diese Seite listet, was sich in der aktuellen Beta gegenüber der letzten veröffentlichten Version geändert hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.91 |
| **Aktuelle Beta (TestFlight)** | 4.94 (Build 3) |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht im Fahrzeug ausgiebig erprobt. Sie können sich bis zur Veröffentlichung ändern.

## Neue Funktionen

- **Termin-Erinnerungen aus dem Kalender:** Termine mit Ortsangabe in den nächsten 48 Stunden bekommen eine Abfahrtserinnerung. Die Fahrzeit schätzt die App vom aktuellen Standort mit Verkehrsprognose, dazu kommt ein wählbarer Zeitpuffer. Die Mitteilung kommt 5 bis 60 Minuten vor der berechneten Abfahrt, nennt Termin, Fahrzeit und Abfahrtszeit und öffnet beim Antippen die Routenübersicht zum Terminort. Sie wird als zeitkritisch zugestellt und kommt deshalb auch bei aktivem Fokus durch.
  - Ganztägige, abgesagte und reine Online-Termine (Teams, Zoom, Links, Einwahlnummern) werden übersprungen.
  - Der Kalenderzugriff ist optional: im Intro oder unter *Einstellungen → Navigation*. Die Termine bleiben auf dem Gerät, Apple Karten erhält für die Fahrzeit nur Start und Ziel.
- **Parkmodus:** Läuft die Aufzeichnung und das iPhone steht seit fünf Minuten, ortet die App nur noch über WLAN und Mobilfunk. Das GPS ist dann aus, und das Display darf trotz „Display aktiv halten“ wieder sperren. Sobald du losgehst oder losfährst oder sich der Standort deutlich ändert, gilt sofort wieder die volle Genauigkeit, ohne dass die Fahrt unterbrochen wird.
  - Während einer Zielführung gibt es keinen Parkmodus. Abschalten lässt er sich zusammen mit „Automatische Genauigkeit“.
- **Arbeitszeit direkt aus der Mitteilung:** Langes Drücken auf „Arbeitszeit starten?“ oder „Arbeitszeit beenden?“ bietet „Jetzt starten/beenden“, „Ankunft/Abfahrt übernehmen“ und „Ignorieren“. Kurzes Antippen öffnet die Abfrage wie bisher in der App.

## Korrekturen

- **Live Activity:** Nach einer Nacht im Aufenthalt zeigte die Fahrtdauer beim Losfahren die Zeit seit Mitternacht (etwa „7 h 44 min“ statt einer Viertelstunde). Das ist behoben.
- **Tunnel:** Die Koppelnavigation springt beim Abbremsen ohne Tunnel nicht mehr kurz an. Die längere Wartezeit von 8 Sekunden gilt jetzt, sobald OBD oder GPS unter etwa 20 km/h liegt.
- **Siri und Fahrzeug-Beacon:** „Gefahr melden“ per Siri und das Merken des Parkplatzes beim Verlassen des Fahrzeugs bekommen wieder einen frischen Standort, statt nach einigen Sekunden ohne Ergebnis abzubrechen.

## Englische Oberfläche

- Das Intro mit allen Berechtigungen und die Berechtigungsübersicht in den Einstellungen gibt es jetzt auf Englisch.
- Die Termin-Erinnerung ist auch auf Englisch verfügbar.
- Die Schaltfläche „Weiter“ heißt auf Englisch „Next“ statt „Further“.

Was in 4.91 neu war, steht in den Versionshinweisen im App Store.
