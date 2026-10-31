# Bekannte Einschränkungen

🇬🇧 [English version](Known-Limitations)

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.971 (Build 1).

> ⚠️ **Beta:** Die folgenden Funktionen sind neu und noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Noch nicht im Fahrzeug erprobt

Neu in 4.91 (Build 7) und 4.92 (Build 1), noch nicht vollständig im Fahrzeug erprobt:

- **Ansagen auf das Nötigste beschränken:** Der Schalter ist neu. Auf der Autobahn kommt die Ausfahrt damit nur noch einmal kurz vorher; ob das für den Spurwechsel reicht, ist nicht erprobt.
- **Tunnel:** Die Schätzung setzt im Stand nicht mehr ein und wartet bei langsamer Fahrt länger. Auf einer Fahrt mit Build 7 sprang sie beim Abbremsen im Gewerbegebiet noch einmal kurz an, weil das OBD-Tempo dem GPS hinterherhinkt; seit 4.92 (Build 1) entscheidet das langsamere der beiden. Ob das reicht, muss eine Fahrt zeigen.
- **Abknickende Vorfahrt:** Der Hinweis flackerte in CarPlay im Sekundentakt. Er bleibt jetzt bei kurzen Aussetzern der Erkennung stehen; im Fahrzeug ist das noch nicht geprüft.
- **Tab-Leiste, Statuskarte und Live Activity:** Die Tab-Leiste bleibt außerhalb des Live-Tabs sichtbar, die Statuskarte kürzt die Strecke nicht mehr, und die Live Activity zeigt wieder die Fahrtdauer. Nach einer Nacht im Aufenthalt stand dort beim Losfahren noch die Zeit seit Mitternacht; das ist in 4.92 (Build 1) behoben, auf dem Gerät aber noch nicht bestätigt.

Neu in 4.94 (Build 3), noch nicht im Fahrzeug erprobt:

- **Parkmodus:** Nach fünf Minuten Stand während einer Aufzeichnung schaltet die App das GPS ab und weckt es über die Bewegungserkennung wieder. Wie schnell das beim Losfahren greift und ob am Fahrtbeginn ein Stück Strecke fehlt, muss eine Fahrt zeigen.
- **Standort für Siri und Fahrzeug-Beacon:** „Gefahr melden“ und das Merken des Parkplatzes bekommen wieder einen frischen Standort; auf dem Gerät noch nicht bestätigt.
Neu in 4.94 (Build 4 bis 7), noch nicht im Fahrzeug erprobt:

- **CarPlay-Sparmodus:** Seit 4.95 (Build 9) schaltet er nur noch auf die flache Karte; die Einblendungen werden in beiden Modi nur bei Änderungen neu gezeichnet. Ob Tacho, Tempolimit und Anweisungen dabei im Fahrzeug sofort erscheinen, ist noch offen.
- **CarPlay-Kartenleiste:** „Ort merken“ und der gemeinsame Start-/Stopp-Knopf sind nur im Simulator geprüft.
- **Nachholen des Standorts bei Lücken:** Die App holt nach 60 bzw. 90 Sekunden ohne Standort gezielt einen neuen; auf einer echten Fahrt noch nicht beobachtet.
- **Auto-POI im Parkmodus:** Durch automatische Tests abgedeckt; ob der Ort bei einem echten Halt mit laufender Aufzeichnung entsteht, muss eine Fahrt zeigen.

Neu in 4.95 (Build 1 bis 3), noch nicht im Fahrzeug erprobt:

- **Offline-Karten DACH und Tunesien:** Laden, Aktualisieren und automatische Wahl des Satzes sind auf dem Gerät noch nicht vollständig erprobt; der Tunesien-Satz ist noch nicht vor Ort gefahren.
- **Overpass-Ausfälle und beschädigte Kachelarchive:** durch automatische Tests abgedeckt, im Alltag noch nicht beobachtet.

Neu in 4.95 (Build 4), noch nicht auf dem Gerät erprobt:

- **Sicherung in iCloud und Wiederherstellung:** durch automatische Tests abgedeckt, mit echtem iCloud Drive und einer Neuinstallation noch nicht geprüft. Nach dem Wiederherstellen muss die App einmal neu gestartet werden.

Neu in 4.95 (Build 5), noch nicht auf dem Gerät erprobt:

- **Lückenlose Aufzeichnung zuhause:** Ein Verlassen des Heim-Bereichs gilt erst, wenn eine genaue Position klar außerhalb des Radius liegt. Dadurch beginnt eine echte Fahrt etwas später, meist wenige Sekunden nach dem Verlassen. Bereits gespeicherte Mini-Fahrten bleiben erhalten und lassen sich per Wischen löschen.

Neu in 4.95 (Build 6), noch nicht im Fahrzeug erprobt:

- **CarPlay-Neuverbindung:** Die Behebung des Wiedergabe-Stopps nach der ersten Ansage ist durch automatische Tests nicht nachstellbar und muss sich auf einer Fahrt mit Verbindungsabbruch zeigen.
- **Audioausgabe-Profile:** Wie gut „iPhone-Lautsprecher“ bei verbundenem CarPlay greift und welche Pause die eigene Freisprechanlage braucht, ist fahrzeugabhängig. Wird der Anfang einer Ansage abgeschnitten, die Pause verlängern.

Neu in 4.95 (Build 7 und 8), noch nicht im Fahrzeug erprobt:

- **Eigene Meldungen:** Speichern, Verwaltung und Einbindung in die Warnungen sind durch automatische Tests abgedeckt. Ob die Warnung vor einer eigenen Meldung auf der nächsten Fahrt rechtzeitig kommt, muss sich im Fahrzeug zeigen.
- **Stille in der Freisprech-Pause:** Ob die eigene Freisprechanlage die Verbindung mit abgespielter Stille offen hält, ist fahrzeugabhängig und muss sich auf einer Fahrt zeigen.
- **Zwischenziele (Build 8):** Die Sortierung „Optimale Route“ rechnet nach Luftlinie, nicht nach echter Fahrzeit; bei Umwegen durch Flüsse oder Gebirge kann eine andere Reihenfolge schneller sein. Zwischenziele gibt es nur auf dem iPhone, nicht in CarPlay, und sie erscheinen nur in der Liste, nicht auf der Karte. Solange Zwischenziele aktiv sind, macht die App keinen Tankstopp-Vorschlag. Auf dem Gerät nicht getestet.

Neu in 4.95 (Build 9), noch nicht im Fahrzeug erprobt:

- **Akkuverbrauch beim Navigieren:** Ob die gedrosselten Abfragen (Gefahrenmeldungen nach Strecke, Tempolimit je Straßenabschnitt, Display aus bei CarPlay) den Akku beim Laden spürbar entlasten, muss eine längere Fahrt zeigen. Eine Gefahrenmeldung, die erst nach dem letzten Nachladen auftaucht, erscheint jetzt bis zu etwa 1,25 km bzw. eine Minute später.
- **Ansageklang:** Die Anmeldung als Navigationsansage ist fahrzeugabhängig. Ob Ansagen in CarPlay und über Bluetooth-Audio klarer klingen, muss sich im Auto zeigen.

Neu in 4.96 (Build 1), noch nicht im Fahrzeug erprobt:

> ℹ️ **Ohne E-Auto entwickelt:** Ich besitze selbst kein Elektroauto und kann die Elektro-Funktionen deshalb nicht live testen. Ich bin auf dein Feedback angewiesen: Bitte melde Auffälligkeiten und schicke die Debug-Logs mit (Einstellungen → Wartung & Debug, „Verbose Debug-Logs“ einschalten, Fahrt machen, Log per Mail senden).

- **Elektroauto und Ladeplanung:** Planer, Ladezeit und Suche sind durch automatische Tests abgedeckt, mit einem echten E-Auto aber noch nicht gefahren. Verbrauch und Ladekurven der Modellliste sind Richtwerte. Die Belegung der Säulen (frei/besetzt) fehlt noch. Während du an einer Säule lädst, zählt die restliche Ladezeit nicht mehr in die Ankunftszeit. Der Akkustand per OBD (PID 5B) melden nur wenige Fahrzeuge.

Aus früheren Builds, durch automatische Tests abgedeckt, im Fahrzeug aber noch nicht gefahren:

- **Zielvorhersage mit stiller Route:** nicht auf dem Gerät getestet.
- **Abfahrtszeit-Berater** und Mitteilungen für regelmäßige Fahrten: nicht auf dem Gerät getestet. Die Mitteilung beruht auf deinen bisherigen Fahrten, nicht auf der aktuellen Verkehrslage.
- **Termin-Erinnerungen aus dem Kalender:** nicht auf dem Gerät getestet. Die Fahrzeit gilt für den Standort beim letzten Planen; wie oft iOS die Hintergrundaktualisierung zulässt, entscheidet das System. Wer erst kurz vor der Abfahrt woanders ist, bekommt die Erinnerung womöglich zu früh oder zu spät. Ortstexte, die Apple Karten nicht findet, bekommen keine Erinnerung.
- **Siri und Kontrollzentrum:** Kurzbefehle auf Deutsch und Englisch; der Test auf dem Gerät steht aus. Der Umschalter im Kontrollzentrum ersetzt die beiden bisherigen Schalter und muss neu hinzugefügt werden.
- **Ortung im Stand und nach Fahrtende:** Die App senkt die Genauigkeit im Stand und beendet die Ortung nach einem Fahrtende im Hintergrund. Ob die Spur dabei lückenlos bleibt, ist noch nicht im Fahrzeug geprüft.
- **Fahrt und Aufenthalt unterwegs ohne Beacon (seit 4.961 Build 3):** Die Schwellen (15 km/h, fünf Minuten ohne Fahrttempo) sind aus einem Debug-Log abgeleitet und noch nicht im Fahrzeug erprobt. Wer mit dem Fahrrad zügig fährt, bekommt womöglich eine „Fahrt“; ein langer Stillstand mit abgeschaltetem Motor im Stau kann die Fahrt teilen.

Neu in 4.962 (Build 1), noch nicht auf dem Gerät erprobt:

- **Assistent und Einrichtung:** Die Zuordnung per Apple Intelligence wurde noch nicht auf einem Gerät mit echten Fragen geprüft. Sie kann danebenliegen und ist deshalb als Vermutung gekennzeichnet. Ohne Apple Intelligence erkennt der Assistent nur bekannte Stichwörter, und die Einrichtung beginnt direkt bei den Fragen.

Neu in 4.971 (Build 1), noch nicht auf dem Gerät erprobt:

- **Offline-Karten im Hintergrund:** Ob der Download App-Wechsel, Gerätesperre und ein Zwangsbeenden der App übersteht, ist noch nicht geprüft.
- **POIs auf der Live-Karte:** Ob das Antippen eines POI auf der Karte zuverlässig anspricht, ist noch nicht geprüft.
- **Stimmenauswahl:** Die Auswahl und die Probeansage sind nur durch automatische Tests abgedeckt.
- **Spracherkennung:** Die Behebung des Absturzes ist noch nicht auf einem Gerät bestätigt.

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

- Der Kachelsatz für DACH ist rund **6,6 GB** groß. Der Download läuft im Hintergrund weiter und wartet ohne passendes Netz; über Mobilfunk lädt er nur, wenn du das einschaltest.
- Ohne Kacheln gibt es kein Offline-Routing, kein Tempolimit, keine Spurempfehlung und kein persönliches Routing.
- Verfügbar sind DACH und Tunesien; außerhalb dieser Gebiete routet Apple Maps.

Siehe [Offline-Karten](Offline-Karten).

## Allgemein

- Hintergrundaufzeichnung braucht „Immer“-Standort. Ein Beenden der App im App-Umschalter kann sie einschränken. Im Stromsparmodus von iOS zeichnet die App mit etwas geringerer Genauigkeit auf und fragt Warnungen und OBD-Werte seltener ab.
- Die **MCP-Schnittstelle** ist Beta. Sie ist im lokalen Netzwerk erreichbar, beantwortet Anfragen aber nur mit dem Zugriffstoken. Gib das Token nicht weiter.
- Spritpreise erfordern einen eigenen [Tankerkönig-Schlüssel](Optionale-Dienste#tankerkönig-spritpreise); die Umkreissuche ist serverseitig auf 25 km begrenzt.

## Fehler melden

Über *Einstellungen → App → Feedback senden* oder per E-Mail an apps@uheine.com. Siehe auch [FAQ](FAQ).
