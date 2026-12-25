# Bekannte Einschränkungen

🇬🇧 [English version](Known-Limitations)

Diese Seite nennt offen, was in JourneyPulse noch nicht fertig oder nicht im Fahrzeug geprüft ist. Stand: Version 4.982, nach Build 5.

> ⚠️ **Beta:** Einige Funktionen sind noch nicht ausgiebig im Fahrzeug getestet. Sie können sich ändern oder in Einzelfällen falsch liegen.

## Noch nicht im Fahrzeug erprobt

- **Warnungen aus Fahrzeugmeldungen (nach Build 5):** Stauende, stehendes Fahrzeug und Einsatzfahrzeug sind nur mit selbst erzeugten Daten geprüft. Details: [V2X-Empfänger](V2X-Empfaenger).
- **V2X-Empfänger (Beta, 4.982 Build 4):** Die Warnungen aus ITS-G5-Funkmeldungen sind am Gerät noch nicht geprüft. Ein Ereignis gilt erst nach zehn Minuten ohne Wiederholung als erledigt.
- **Verkehrszeichenerkennung (Beta, 4.982 Build 1):** Vorfahrtschilder erkennt die App am zuverlässigsten, andere Schilder übersieht sie öfter; sehr groß im Bild stehende Schilder seit diesem Build schlechter. Ersetzt nicht den Blick auf die Beschilderung. Das neue Modell ist im Fahrzeug noch nicht geprüft.
- **Cockpit-Widget, CarPlay-Zielsuche und neue Kurzbefehle (4.981 Build 8):** Am Gerät noch nicht geprüft.
- **CarPlay-Knopf für den Fahrzeugstatus (4.981 Build 9):** Im Fahrzeug geprüft, der Knopf sitzt richtig.
- **Abbiegeanzeige in CarPlay (4.981 Build 11):** Im Fahrzeug noch nicht geprüft.
- **Aus meinen Fahrten lernen (4.981 Build 12):** Ob die Auswertung mit „Lückenlos aufzeichnen“ gleich nach der Fahrt läuft, ist am Gerät noch nicht geprüft.
- **Fahrtbeginn ohne Beacon (4.981 Build 5):** Unterwegs erkennt die App eine Abfahrt erst nach einigen Sekunden mit genauem GPS. Bei schlechtem Empfang, etwa beim Ausfahren aus einem Parkhaus, beginnt die Fahrt deshalb etwas später. Am Gerät noch nicht geprüft.
- **Navigation endet beim Parken (4.981 Build 3):** Die Zielführung endet erst, wenn die App das Fahrtende erkannt hat (einige Minuten Stillstand). Wer mehr als 300 m vor dem Ziel parkt, beendet die Navigation weiter von Hand. Am Gerät noch nicht geprüft.
- **Warnung vor Durchfahrtsgrenzen (4.981):** Die Daten aus OpenStreetMap sind lückenhaft, gerade bei Breitenangaben. Ohne Netz warnt die App nur in Gegenden, die schon einmal geladen oder als Route vorgeladen wurden; in einer ganz neuen Gegend kommt die erste Warnung erst beim nächsten Durchlauf. Gewarnt wird nur mit Wohnmobil oder Anhänger und eingetragenen Maßen. Ersetzt nicht den Blick auf die Beschilderung. Am Gerät noch nicht geprüft.
- **Ansage an Auffahrten (4.981):** An einer echten Auffahrt noch nicht geprüft.
- **Fahrtdauer in der Live-Aktivität (4.981 Build 2):** Die Dauer zählt jetzt sekundengenau; ob sie in der Dynamic Island und auf dem Sperrbildschirm sauber Platz findet, ist am Gerät noch nicht geprüft. Die Durchschnittsgeschwindigkeit dort aktualisiert sich im Stand erst wieder, wenn du losfährst.
- **Englischer Sprachdialog (4.981 Build 2):** Erkennung und Zielsuche auf Englisch sind am Gerät noch nicht geprüft; Ortsnamen werden mit englischer Aussprache womöglich schlechter erkannt.
- **Wiederherstellen im Onboarding (4.981 Build 1):** Die Suche nach einer iCloud-Sicherung läuft, solange die Begrüßung zu sehen ist. Wer sehr schnell weitertippt oder iCloud Drive noch nicht bereit hat, bekommt die Frage nicht – die Wiederherstellung bleibt dann unter *Einstellungen → Daten & Sicherung* möglich. Es gibt immer nur die zuletzt erstellte Sicherung; sie entsteht nur von Hand. Offlinekarten werden nicht gesichert und nach der Wiederherstellung neu geladen. Am Gerät noch nicht geprüft.
- **Reifen per Foto (4.980 Build 7):** Die Texterkennung liest die erhabene Schrift der Reifenflanke; bei schmutzigen, abgefahrenen oder schräg fotografierten Reifen fehlen Werte oder sind falsch – bitte vor dem Speichern prüfen. Mit echten Reifen noch nicht ausgiebig geprüft.
- **Abfahrtscoach (4.972 Build 3):** Ob iOS den Hintergrundlauf rechtzeitig vor der Abfahrt startet, hängt von iOS ab und ist am Gerät noch nicht geprüft. Die Verspätung vergleicht die Fahrzeit von Apple Karten mit deinen eigenen Fahrten; wer gewöhnlich schneller oder langsamer fährt als Apple rechnet, kann Hinweise bekommen, obwohl kein Stau ist. Meldungen der Autobahn GmbH gibt es nur für Autobahnen.
- **Sparsamere Gefahrenabrufe (4.972 Build 2):** Autobahn- und Mobilithek-Meldungen werden länger zwischengespeichert (Verkehrsmeldungen der Autobahn höchstens 5 Minuten, Mobilithek 10 Minuten). Der größere Abfrageradius von 2,5 km kann die Antwort von OpenStreetMap verlangsamen. Ob Blitzer und Staus weiter rechtzeitig erscheinen, ist im Fahrzeug noch nicht geprüft.
- **Zwischenziele (4.94 Build 8):** Die Sortierung „Optimale Route“ rechnet nach Luftlinie, nicht nach echter Fahrzeit; bei Umwegen durch Flüsse oder Gebirge kann eine andere Reihenfolge schneller sein. Zwischenziele gibt es nur auf dem iPhone, nicht in CarPlay, und sie erscheinen nur in der Liste, nicht auf der Karte. Solange Zwischenziele aktiv sind, macht die App keinen Tankstopp-Vorschlag. Auf dem Gerät nicht getestet.
- **Standort für Siri und Fahrzeug-Beacon (4.94 Build 3):** „Gefahr melden“ und das Merken des Parkplatzes bekommen wieder einen frischen Standort; auf dem Gerät noch nicht bestätigt.
- **Ansagen auf das Nötigste beschränken (4.91 Build 7):** Auf der Autobahn kommt die Ausfahrt damit nur noch einmal kurz vorher; ob das für den Spurwechsel reicht, ist nicht erprobt.
- **Fahrt, Aufenthalt und Parkmodus (4.981 Build 7):** Fahrtpunkte zählen für den Fahrtstart nur noch bis 10 m Genauigkeit, ein Beacon-Verlust kurz nach der letzten Bewegung beendet die Fahrt erst nach zwei Minuten Stillstand, und der Parkmodus übersieht ungenaue Punkte aus dem Haus. Im Fahrzeug ist das noch nicht geprüft; in Häuserschluchten mit schlechtem GPS kann der Fahrtstart ohne Beacon später kommen.
- **Tunnel (4.981 Build 6):** Die Schätzung setzt im Stand nicht mehr ein und wartet bei langsamer Fahrt länger; seit 4.92 (Build 1) entscheidet das langsamere von OBD- und GPS-Tempo. Ohne OBD-Adapter schätzt die App seit 4.981 (Build 6) erst ab etwa 20 km/h. Wer langsamer durch einen Tunnel fährt, etwa im Stau, sieht seine Position stehen bleiben, bis das GPS wieder da ist. Ob das reicht, müssen weitere Fahrten zeigen.
- **Abknickende Vorfahrt:** Der Hinweis bleibt in CarPlay bei kurzen Aussetzern der Erkennung stehen, statt zu flackern; im Fahrzeug ist das noch nicht geprüft.

## Grenzen erprobter Funktionen

Diese Funktionen sind am Gerät bzw. im Fahrzeug geprüft, haben aber bekannte Grenzen:

- **Fahrzeugakte:** Ausgelesene Werte sind immer nur ein Vorschlag – bitte vor dem Speichern prüfen; unsichere Felder werden markiert. Ohne Apple Intelligence arbeitet die App mit Stichwörtern und erkennt ungewöhnliche Layouts schlechter. Wartungsintervalle sind Richtwerte; für den Zahnriemen des Audi A3 (AVU) gibt es bewusst keinen Wert, weil die Quellen sich widersprechen – bitte aus dem Serviceheft eintragen. Es wird nur ein Fahrzeug verwaltet. Dokumente liegen nur auf dem Gerät und in der iCloud-Sicherung, nicht in iCloud Drive.
- **Übernahme aus Dokumenten:** Wartungspunkte, Reifen, Mängel und Reparaturen werden über Stichwörter erkannt; ungewöhnliche Schreibweisen fehlen womöglich. Steht auf der Reifenrechnung keine Saison, nimmt die App Sommerreifen an und kennzeichnet das als „angenommen“. Doppelt erkannt wird ein Mangel nur bei gleichem Dokument, gleicher Einstufung und gleichem Wortlaut. Auch die HU/AU-Gebühr einer Werkstattrechnung erkennt die App über Stichwörter; ungewöhnliche Bezeichnungen landen womöglich in der falschen Kategorie.
- **Parkplatz merken:** Ohne Fahrzeug-Beacon hängt der gemerkte Ort davon ab, wie genau die App das Fahrtende erkennt. Die Parkuhr-Mitteilung kommt nur außerhalb deiner gespeicherten Orte.
- **Umweltzonen:** Die Zonen stammen aus OpenStreetMap; in Deutschland fehlen dort einige Städte. Geprüft wird nur die deutsche Plakette – für Zonen im Ausland zeigt die App einen Hinweis statt eines Urteils.
- **Unterwegs im Ausland:** Die Länderregeln sind ohne Gewähr (Stand 2026); die englischen Texte erscheinen nach einem Wechsel der App-Sprache erst nach einem Neustart der App. Die Grenzerkennung arbeitet mit vereinfachten Grenzen und meldet sich erst nach zwei Bestätigungen.
- **Parkhäuser:** Live-Belegung gibt es nur in Städten mit Parkleitsystem in ParkAPI; CarPlay zeigt die Parkhäuser noch nicht.
- **Rückrufe:** Das KBA bietet keine Schnittstelle – die App öffnet die Datenbank, prüft aber nicht selbst.
- **Fahrt und Aufenthalt ohne Beacon:** Die Schwellen liegen bei 15 km/h und fünf Minuten ohne Fahrttempo. Wer mit dem Fahrrad zügig fährt, bekommt womöglich eine „Fahrt“; ein langer Stillstand mit abgeschaltetem Motor im Stau kann die Fahrt teilen.
- **Tageszusammenfassung:** Die Texte der Tagesansicht sind nur auf Deutsch. Die Strecke je Fortbewegungsart folgt der Fortbewegungsart, die der Verlauf für die ganze Fahrt anzeigt; gemischte Fahrten zählen ganz zu dieser.
- **Assistent und Einrichtung:** Die Zuordnung per Apple Intelligence kann danebenliegen und ist deshalb als Vermutung gekennzeichnet. Ohne Apple Intelligence erkennt der Assistent nur bekannte Stichwörter, und die Einrichtung beginnt direkt bei den Fragen.
- **Audioausgabe-Profile:** Wie gut „iPhone-Lautsprecher“ bei verbundenem CarPlay greift, welche Pause die eigene Freisprechanlage braucht und ob sie die Verbindung mit abgespielter Stille offen hält, ist fahrzeugabhängig. Wird der Anfang einer Ansage abgeschnitten, die Pause verlängern.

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
- Verfügbar sind DACH, USA, Thailand und Tunesien; außerhalb dieser Gebiete routet Apple Maps. Die Sätze für USA (rund 19 GB) und Thailand (rund 1 GB) sind am Gerät noch nicht erprobt, in Thailand auch der Linksverkehr nicht.

Siehe [Offline-Karten](Offline-Karten).

## Allgemein

- Hintergrundaufzeichnung braucht „Immer“-Standort. Ein Beenden der App im App-Umschalter kann sie einschränken. Im Stromsparmodus von iOS zeichnet die App mit etwas geringerer Genauigkeit auf und fragt Warnungen und OBD-Werte seltener ab.
- Die **MCP-Schnittstelle** ist Beta. Sie ist im lokalen Netzwerk erreichbar, beantwortet Anfragen aber nur mit dem Zugriffstoken. Gib das Token nicht weiter.
- Spritpreise erfordern einen eigenen [Tankerkönig-Schlüssel](Optionale-Dienste#tankerkönig-spritpreise); die Umkreissuche ist serverseitig auf 25 km begrenzt.

## Fehler melden

Über *Einstellungen → App → Feedback senden* oder per E-Mail an apps@uheine.com. Siehe auch [FAQ](FAQ).
