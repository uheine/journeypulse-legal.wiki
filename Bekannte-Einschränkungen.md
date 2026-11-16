# Bekannte Einschränkungen

🇬🇧 [English version](Known-Limitations)

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.980 (Build 7).

> ⚠️ **Beta:** Die folgenden Funktionen sind neu und noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Neu und noch nicht erprobt (Beta)

Neu in 4.980 (Build 6 und 7), noch nicht am Gerät erprobt:

- **Reifen per Foto:** Die Texterkennung liest die erhabene Schrift der Reifenflanke; bei schmutzigen, abgefahrenen oder schräg fotografierten Reifen fehlen Werte oder sind falsch – bitte vor dem Speichern prüfen. Mit echten Reifen noch nicht am Gerät geprüft.
- **TÜV-Gebühr getrennt:** Welche Position einer Werkstattrechnung die HU/AU-Gebühr ist, erkennt die App über Stichwörter; ungewöhnliche Bezeichnungen landen womöglich in der falschen Kategorie.

Neu in 4.980 (Build 3 und 4), noch nicht am Gerät erprobt:

- **Übernahme aus Dokumenten:** Wartungspunkte, Reifen, Mängel und Reparaturen werden über Stichwörter in den Rechnungspositionen und im Prüfbericht erkannt; ungewöhnliche Schreibweisen fehlen womöglich. Steht auf der Reifenrechnung keine Saison, nimmt die App Sommerreifen an und kennzeichnet das als „angenommen“. Doppelt erkannt wird ein Mangel nur bei gleichem Dokument, gleicher Einstufung und gleichem Wortlaut. Mit echten Rechnungen und TÜV-Berichten noch nicht am Gerät geprüft.

Neu in 4.980 (Build 2), noch nicht im Fahrzeug erprobt:

- **Parkplatz merken:** Ohne Fahrzeug-Beacon hängt der gemerkte Ort davon ab, wie genau die App das Fahrtende erkennt. Die Parkuhr-Mitteilung kommt nur außerhalb deiner gespeicherten Orte. Auf dem Gerät noch nicht geprüft.
- **Fahrprofile:** Wohnmobil- (Lkw-) und Motorrad-Routing sind mit den Offline-Kartendaten noch nicht auf echten Strecken geprüft.
- **Umweltzonen:** Die Zonen stammen aus OpenStreetMap; in Deutschland fehlen dort einige Städte. Geprüft wird nur die deutsche Plakette – für Zonen im Ausland zeigt die App einen Hinweis statt eines Urteils.
- **Unterwegs im Ausland:** Die Länderregeln sind ohne Gewähr (Stand 2026) und nur auf Deutsch. Die Grenzerkennung arbeitet mit vereinfachten Grenzen und meldet sich erst nach zwei Bestätigungen.
- **Parkhäuser:** Live-Belegung gibt es nur in Städten mit Parkleitsystem in ParkAPI; CarPlay zeigt die Parkhäuser noch nicht.
- **Rückrufe:** Das KBA bietet keine Schnittstelle – die App öffnet die Datenbank, prüft aber nicht selbst.

Neu in 4.972 und 4.980 (Build 1):

- **Fahrzeugakte (4.980 Build 1):** Scan, Auslesen und Einordnung sind mit echten Rechnungen und TÜV-Berichten noch nicht am Gerät erprobt. Ausgelesene Werte sind immer nur ein Vorschlag – bitte vor dem Speichern prüfen; unsichere Felder werden markiert. Ohne Apple Intelligence arbeitet die App mit Stichwörtern und erkennt ungewöhnliche Layouts schlechter. Wartungsintervalle sind Richtwerte; für den Zahnriemen des Audi A3 (AVU) gibt es bewusst keinen Wert, weil die Quellen sich widersprechen – bitte aus dem Serviceheft eintragen. Es wird nur ein Fahrzeug verwaltet. Dokumente liegen nur auf dem Gerät und in der iCloud-Sicherung, nicht in iCloud Drive.
- **Abfahrtscoach (4.972 Build 3):** Ob iOS den Hintergrundlauf rechtzeitig vor der Abfahrt startet, hängt von iOS ab und ist am Gerät noch nicht geprüft. Die Verspätung vergleicht die Fahrzeit von Apple Karten mit deinen eigenen Fahrten; wer gewöhnlich schneller oder langsamer fährt als Apple rechnet, kann Hinweise bekommen, obwohl kein Stau ist. Meldungen der Autobahn GmbH gibt es nur für Autobahnen.
- **Sparsamere Gefahrenabrufe (4.972 Build 2):** Autobahn- und Mobilithek-Meldungen werden länger zwischengespeichert (Verkehrsmeldungen der Autobahn höchstens 5 Minuten, Mobilithek 10 Minuten). Der größere Abfrageradius von 2,5 km kann die Antwort von OpenStreetMap verlangsamen. Ob Blitzer und Staus weiter rechtzeitig erscheinen, ist im Fahrzeug noch nicht geprüft.

Neu in 4.961 bis 4.971, noch nicht vollständig erprobt:

- **Fahrt und Aufenthalt unterwegs ohne Beacon (seit 4.961 Build 3):** Die Schwellen (15 km/h, fünf Minuten ohne Fahrttempo) sind aus einem Debug-Log abgeleitet und noch nicht im Fahrzeug erprobt. Wer mit dem Fahrrad zügig fährt, bekommt womöglich eine „Fahrt“; ein langer Stillstand mit abgeschaltetem Motor im Stau kann die Fahrt teilen.
- **Tageszusammenfassung (4.971 Build 3):** Die Texte der Tagesansicht sind nur auf Deutsch. Die Strecke je Fortbewegungsart folgt der Fortbewegungsart, die der Verlauf für die ganze Fahrt anzeigt; gemischte Fahrten zählen ganz zu dieser. Auf dem Gerät nicht getestet.
- **Assistent und Einrichtung:** Die Zuordnung per Apple Intelligence kann danebenliegen und ist deshalb als Vermutung gekennzeichnet. Ohne Apple Intelligence erkennt der Assistent nur bekannte Stichwörter, und die Einrichtung beginnt direkt bei den Fragen.

Neu in 4.94 (Build 4 bis 7), noch nicht im Fahrzeug erprobt:

- **Audioausgabe-Profile:** Wie gut „iPhone-Lautsprecher“ bei verbundenem CarPlay greift und welche Pause die eigene Freisprechanlage braucht, ist fahrzeugabhängig. Wird der Anfang einer Ansage abgeschnitten, die Pause verlängern.
- **Stille in der Freisprech-Pause:** Ob die eigene Freisprechanlage die Verbindung mit abgespielter Stille offen hält, ist fahrzeugabhängig und muss sich auf einer Fahrt zeigen.
- **Zwischenziele (Build 8):** Die Sortierung „Optimale Route“ rechnet nach Luftlinie, nicht nach echter Fahrzeit; bei Umwegen durch Flüsse oder Gebirge kann eine andere Reihenfolge schneller sein. Zwischenziele gibt es nur auf dem iPhone, nicht in CarPlay, und sie erscheinen nur in der Liste, nicht auf der Karte. Solange Zwischenziele aktiv sind, macht die App keinen Tankstopp-Vorschlag. Auf dem Gerät nicht getestet.

Neu in 4.94 (Build 3), noch nicht im Fahrzeug erprobt:

- **Parkmodus:** Nach fünf Minuten Stand während einer Aufzeichnung schaltet die App das GPS ab und weckt es über die Bewegungserkennung wieder. Wie schnell das beim Losfahren greift und ob am Fahrtbeginn ein Stück Strecke fehlt, muss eine Fahrt zeigen.
- **Standort für Siri und Fahrzeug-Beacon:** „Gefahr melden“ und das Merken des Parkplatzes bekommen wieder einen frischen Standort; auf dem Gerät noch nicht bestätigt.

Neu in 4.91 (Build 7) und 4.92 (Build 1), noch nicht vollständig im Fahrzeug erprobt:

- **Ansagen auf das Nötigste beschränken:** Der Schalter ist neu. Auf der Autobahn kommt die Ausfahrt damit nur noch einmal kurz vorher; ob das für den Spurwechsel reicht, ist nicht erprobt.
- **Tunnel:** Die Schätzung setzt im Stand nicht mehr ein und wartet bei langsamer Fahrt länger. Auf einer Fahrt mit Build 7 sprang sie beim Abbremsen im Gewerbegebiet noch einmal kurz an, weil das OBD-Tempo dem GPS hinterherhinkt; seit 4.92 (Build 1) entscheidet das langsamere der beiden. Ob das reicht, müssen weitere Fahrten zeigen.
- **Abknickende Vorfahrt:** Der Hinweis flackerte in CarPlay im Sekundentakt. Er bleibt jetzt bei kurzen Aussetzern der Erkennung stehen; im Fahrzeug ist das noch nicht geprüft.

> ℹ️ **Ohne E-Auto entwickelt:** Ich besitze selbst kein Elektroauto und kann die Elektro-Funktionen deshalb nicht live testen. Ich bin auf dein Feedback angewiesen: Bitte melde Auffälligkeiten und schicke die Debug-Logs mit (Einstellungen → Wartung & Debug, „Verbose Debug-Logs“ einschalten, Fahrt machen, Log per Mail senden).

- **Elektroauto und Ladeplanung:** Planer, Ladezeit und Suche sind durch automatische Tests abgedeckt, mit einem echten E-Auto aber noch nicht gefahren. Verbrauch und Ladekurven der Modellliste sind Richtwerte. Die Belegung der Säulen (frei/besetzt) fehlt noch. Während du an einer Säule lädst, zählt die restliche Ladezeit nicht mehr in die Ankunftszeit. Der Akkustand per OBD (PID 5B) melden nur wenige Fahrzeuge.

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
