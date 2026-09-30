# Bekannte Einschränkungen

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.8 (Build 8).

> ⚠️ **Beta:** Die folgenden Funktionen sind neu und noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Noch nicht im Fahrzeug erprobt

- **Tankstopp-Planer und Zwischenziel:** Vorschlag auf der Route, noch nicht auf dem Gerät geprüft. CarPlay zeigt den Vorschlag nicht.
- **Zielvorhersage mit stiller Route:** nicht auf dem Gerät getestet.
- **Wetterwarnungen auf der Route:** Die Auswertung der Warnungen wurde nur gegen Testdaten geprüft, weil bei der Entwicklung keine Warnung aktiv war.
- **Abfahrtszeit-Berater** und Mitteilungen für regelmäßige Fahrten: nicht auf dem Gerät getestet.
- **Navigation im Tunnel:** nicht im Tunnel getestet. Der orangefarbene Pfeil zeigt nur eine geschätzte Position.
- **Fahrtenbuch:** nicht auf dem Gerät getestet.
- **Siri und Kontrollzentrum:** Kurzbefehle auf Deutsch; der Siri-Test auf dem Gerät steht aus.

## CarPlay

- Overlays wie Verbrauch und Tempolimit aktualisieren sich in der CarPlay-Ansicht teils **verspätet**, auf dem iPhone dagegen nicht. Die Ursache wird untersucht.
- **Spurhinweise** erscheinen in CarPlay teils nicht.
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
- Es gibt nur Deutschland; weitere Länder sind nicht geplant.

Siehe [Offline-Karten](Offline-Karten).

## Allgemein

- Hintergrundaufzeichnung braucht „Immer“-Standort. Ein Beenden der App im App-Umschalter oder der iOS-Energiesparmodus kann sie einschränken.
- Die **MCP-Schnittstelle** ist Beta und gibt Daten ohne Zugriffsschutz im lokalen Netzwerk frei.
- Spritpreise erfordern einen eigenen Tankerkönig-Schlüssel; die Umkreissuche ist serverseitig auf 25 km begrenzt.
- In-App-Käufe (Tip Jar) sind in dieser Version deaktiviert.

## Fehler melden

Über *Einstellungen → App → Feedback senden* oder per E-Mail an apps@uheine.com. Siehe auch [FAQ](FAQ).
