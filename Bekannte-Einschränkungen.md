# Bekannte Einschränkungen

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.91 (Build 1).

> ⚠️ **Beta:** Die folgenden Funktionen sind neu und noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Noch nicht im Fahrzeug erprobt

- **Tankstopp-Planer und Zwischenziel:** Vorschlag auf der Route, noch nicht auf dem Gerät geprüft. CarPlay zeigt den Vorschlag nicht.
- **Zielvorhersage mit stiller Route:** nicht auf dem Gerät getestet.
- **Abfahrtszeit-Berater** und Mitteilungen für regelmäßige Fahrten: nicht auf dem Gerät getestet.
- **Siri und Kontrollzentrum:** Kurzbefehle auf Deutsch; der Siri-Test auf dem Gerät steht aus.

## CarPlay

- Eine Autobahnauffahrt wird teils als „links/rechts/links abbiegen“ angesagt statt als „Auffahrt folgen“.
- Die Breite der Abbiegeanzeige bestimmt iOS. Die App kann sie nicht ändern.

Siehe [CarPlay](CarPlay).

## OBD

- Das Profil für **vLinker FS/MS** ist noch nicht mit echter Hardware geprüft.
- Der Zugriff auf weitere Steuergeräte älterer Fahrzeuge (K-Line) ist **in Arbeit** und noch nicht nutzbar.
- Klartexte zu Fehlercodes: Die Datenbank der deutschen Beschreibungen wird noch ergänzt.

Siehe [OBD](OBD).

## Offline-Karten

- Der Kachelsatz für Deutschland ist rund **5 GB** groß. Er muss im Vordergrund geladen werden; wechselst du die App, bricht der Download ab.
- Ohne Kacheln gibt es kein Offline-Routing, kein Tempolimit, keine Spurempfehlung und kein persönliches Routing.
- Es gibt nur Deutschland; weitere Länder sind vorerst nicht geplant.

Siehe [Offline-Karten](Offline-Karten).

## Allgemein

- Hintergrundaufzeichnung braucht „Immer“-Standort. Ein Beenden der App im App-Umschalter oder der iOS-Energiesparmodus kann sie einschränken.
- Die **MCP-Schnittstelle** ist Beta. Sie ist im lokalen Netzwerk erreichbar, beantwortet Anfragen aber nur mit dem Zugriffstoken. Gib das Token nicht weiter.
- Spritpreise erfordern einen eigenen Tankerkönig-Schlüssel; die Umkreissuche ist serverseitig auf 25 km begrenzt.
- In-App-Käufe (Tip Jar) sind in dieser Version deaktiviert.

## Fehler melden

Über *Einstellungen → App → Feedback senden* oder per E-Mail an apps@uheine.com. Siehe auch [FAQ](FAQ).
