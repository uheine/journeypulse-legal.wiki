# Bekannte Einschränkungen

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.91 (Build 2).

> ⚠️ **Beta:** Die folgenden Funktionen sind neu und noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Noch nicht im Fahrzeug erprobt

Die vier folgenden Funktionen wurden in Build 2 überarbeitet. Die Änderungen sind durch automatische Tests abgedeckt, im Fahrzeug aber noch nicht gefahren.

- **Tankstopp-Planer und Zwischenziel:** Vorschlag auf der Route, jetzt auch in CarPlay (Hinweis mit „Hinzufügen“ und „Ignorieren“). Noch nicht auf dem Gerät geprüft.
- **Zielvorhersage mit stiller Route:** nicht auf dem Gerät getestet.
- **Abfahrtszeit-Berater** und Mitteilungen für regelmäßige Fahrten: nicht auf dem Gerät getestet. Die Mitteilung beruht auf deinen bisherigen Fahrten, nicht auf der aktuellen Verkehrslage.
- **Siri und Kontrollzentrum:** Kurzbefehle auf Deutsch und Englisch; der Test auf dem Gerät steht aus. Der Umschalter im Kontrollzentrum ersetzt die beiden bisherigen Schalter und muss neu hinzugefügt werden.
- **Ortung im Stand und nach Fahrtende:** Die App senkt die Genauigkeit im Stand und beendet die Ortung nach einem Fahrtende im Hintergrund. Ob die Spur dabei lückenlos bleibt, ist noch nicht im Fahrzeug geprüft.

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

- Hintergrundaufzeichnung braucht „Immer“-Standort. Ein Beenden der App im App-Umschalter kann sie einschränken. Im Stromsparmodus von iOS zeichnet die App mit etwas geringerer Genauigkeit auf und fragt Warnungen und OBD-Werte seltener ab.
- Die **MCP-Schnittstelle** ist Beta. Sie ist im lokalen Netzwerk erreichbar, beantwortet Anfragen aber nur mit dem Zugriffstoken. Gib das Token nicht weiter.
- Spritpreise erfordern einen eigenen Tankerkönig-Schlüssel; die Umkreissuche ist serverseitig auf 25 km begrenzt.
- In-App-Käufe (Tip Jar) über Apple sind vorerst deaktiviert. Spenden sind über SumUp möglich, unter *Einstellungen → App → Anleitung & Info → App unterstützen*.

## Fehler melden

Über *Einstellungen → App → Feedback senden* oder per E-Mail an apps@uheine.com. Siehe auch [FAQ](FAQ).
