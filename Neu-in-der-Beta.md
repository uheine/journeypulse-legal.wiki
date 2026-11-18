# Neu in der Beta

🇬🇧 [English version](New-in-the-Beta)

Diese Seite listet, was sich gegenüber der App-Store-Version 4.971 geändert hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.971 |
| **Letzte veröffentlichte Beta (TestFlight)** | 4.980 (Build 10) |
| **Zur Prüfung bei Apple** | 4.980 (Build 10), erscheint nach der Freigabe im App Store |
| **Aktuell in Arbeit** | 4.981 (Build 1), noch nicht in TestFlight |
| **Beta mitmachen** | [TestFlight-Einladung](https://testflight.apple.com/join/vkbSn8rx) – Link auf dem iPhone öffnen, die App TestFlight installiert die Beta |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht ausgiebig im Fahrzeug erprobt. Sie können sich bis zur Veröffentlichung ändern.

## In Arbeit: 4.981 (Build 1)

- **iCloud-Sicherung für alle Daten:** Parkplatzfotos, Fotos aus Unfallberichten und das OBD-Fehlerprotokoll werden jetzt mitgesichert. Offlinekarten und Ladesäulen-Daten lassen sich jederzeit neu laden und bleiben außen vor. Gesichert wird weiterhin nur, wenn du es in den Einstellungen startest. Eine neue Sicherung ersetzt die vorige.
- **Wiederherstellen beim ersten Start:** Liegt nach einer Neuinstallation eine Sicherung in iCloud, fragt das Onboarding gleich nach der Begrüßung, ob du sie wiederherstellen willst, und zeigt Datum und Anzahl der Fahrten. Danach entfallen die Fragen zu den Funktionen; abgefragt werden nur noch die Freigaben, die auf dem neuen Gerät fehlen (Standort, Mitteilungen, Bewegung, bei Bedarf Bluetooth, Kalender, Sprache und Kontakte), und die Offlinekarten.
- **Repariert:** Nach dem Wiederherstellen sind Einstellungen, Parkplatz, Unfallberichte und Fehlerprotokoll sofort aktuell. Bisher konnte eine spätere Änderung einzelne wiederhergestellte Einstellungen mit dem alten Stand überschreiben.
- **GPX-Export:** Sehr lange Fahrten brauchen beim Export deutlich weniger Speicher.
- **Englische Oberfläche:** fehlende Texte bei Reifenerfassung, Werkstattrechnung und Parkuhr ergänzt.

## Beta in TestFlight und zur Prüfung: 4.980 (Build 10)

Dieser Build enthält alles aus Build 2 bis 9 (Build 6 und 7 nicht einzeln veröffentlicht).

- **Repariert (Build 10):** „Bewegung & Fitness“ und „Bluetooth“ werden nicht mehr direkt beim App-Start abgefragt, sondern erst im passenden Schritt des Onboardings. Die Abfrage „Standort im Hintergrund“ erscheint erst, nachdem du den Erklärschritt mit „Weiter“ bestätigt hast.
- **Repariert (Build 9):** Baustellen und Sperrungen der Autobahn GmbH gelten nur noch in ihren angekündigten Zeitfenstern. Bisher wurde etwa eine Nachtsperrung (19–5 Uhr) auf der A7 bei Hann. Münden rund um die Uhr angesagt.
- **Repariert (Build 8):** Im Reifensatz öffnen „Aus Mediathek“ und „4 Fotos wählen“ die Fotoauswahl wieder genau einmal; bisher öffnete sie sich mehrfach übereinander und stürzte ab.

- **Reifen per Foto:** Im Reifensatz nimmst du für jedes Rad (VL, VR, HL, HR) ein Foto der Reifenflanke auf oder wählst es aus den Fotos – auch alle vier auf einmal. Hersteller, Modell, Größe, DOT-Woche und Saison werden ausgelesen und vorausgefüllt; die Profiltiefe trägst du je Rad selbst ein. Ausführlich: [Fahrzeugakte](Fahrzeugakte#historie).
- **Abweichende Räder:** Weicht ein Rad in Größe, Modell oder DOT vom Rest des Satzes ab, ist es markiert. Warnungen richten sich nach dem ältesten Reifen und der geringsten Profiltiefe.
- **TÜV-Gebühr getrennt (Build 6):** Bei einer Werkstattrechnung mit Hauptuntersuchung zählt nur die HU/AU-Gebühr als TÜV/HU, die übrigen Positionen als Reparatur, Wartung oder Reifen – auch im CSV-Export; die MwSt. wird anteilig aufgeteilt. Bereits abgelegte Rechnungen werden einmalig umsortiert.
- **Belegdatum (Build 6):** Daten in der Zukunft, etwa die nächste HU oder eine Fälligkeit, werden nicht mehr als Belegdatum übernommen.
- **Repariert:** Bei der manuellen Tankungserfassung wird das Feld, in das du gerade tippst, nicht mehr automatisch überschrieben.

## 4.980 (Build 5)

Dieser Build enthält alles aus Build 2 bis 4. Rechnungen werden genauer ausgelesen:

- **Teile und Arbeitslohn getrennt:** Die Abschnitte „Ersatzteile“ und „Arbeitslohn“ einer Werkstattrechnung werden erkannt. Zwischensummen wie „Summe Teile“ oder „Arbeitslohn gesamt“ zählen nicht mehr doppelt, Positions- und Teilenummern fallen aus der Bezeichnung.
- **Art je Position:** Jede Position ist Teile, Arbeitslohn oder Sonstiges – im Formular änderbar; unter den Positionen steht die Aufteilung, z. B. „Teile 166,00 € · Arbeitslohn 212,50 €“.
- **Fotos und Scans:** Bezeichnung und Betrag einer Tabellenzeile werden wieder zusammen erkannt – auch bei leicht schief fotografierten Seiten. Schon abgelegte Dokumente liest die App dafür einmalig im Hintergrund neu.
- **Genauere Beträge:** Teilenummern werden nicht mehr als Betrag übernommen. Die Positionen werden gegen den Nettobetrag geprüft; fehlt die MwSt.-Zeile, berechnet die App sie aus Endbetrag und Netto. Zweizeilige Bezeichnungen werden zusammengeführt.
- **Rechnung statt TÜV-Bericht:** Eine Werkstattrechnung mit der Position „Hauptuntersuchung“ wird nicht mehr als Prüfbericht eingeordnet.
- **Ausgabe-Formular:** Art und Wartungspunkt einer Position stehen in einer eigenen Zeile.
- **Repariert:** Die Arbeitszeit beginnt mit dem Ende der Fahrt statt mit dem ersten GPS-Punkt im Umkreis des Arbeitsorts.

## 4.980 (Build 4)

Dieser Build enthält alles aus Build 2 und 3 und behebt einen Absturz: Das Blatt „Gefunden in diesem Dokument“ konnte beim Öffnen abstürzen, wenn die Fahrzeugakte bereits TÜV-Mängel enthielt.

Aus Build 3: Schwerpunkt: Die Fahrzeugakte übernimmt, was in deinen Dokumenten steht. Ausführlich: [Fahrzeugakte](Fahrzeugakte#aus-dokumenten-übernehmen).

- **„Gefunden in diesem Dokument“:** Nach dem Ablegen einer Rechnung, Reifenrechnung oder eines Prüfberichts zeigt die App, was sie erkannt hat – Ausgabe, erledigte Wartungspunkte, Reifensatz, TÜV-Mängel und Reparaturen. Alles ist vorausgewählt; übernommen wird erst nach deiner Bestätigung. Für schon abgelegte Dokumente: Dokument öffnen → **In die Akte übernehmen**.
- **Wartungsplan:** Bremsbeläge, Bremsscheiben, Kühlmittel, Räderwechsel, Zündkerzen und mehr werden aus den Rechnungspositionen abgehakt, mit deutlich mehr Schreibweisen. Ein bestandener TÜV-Bericht setzt die HU zurück; bei erheblichen Mängeln erinnert die App an die Nachprüfung.
- **Reifen:** Größe, Marke, DOT und Saison aus der Reifenrechnung. Ein vorhandener Satz gleicher Größe und Saison wird ergänzt, sonst neu angelegt; ein Räderwechsel bucht ihn als montiert.
- **Schadenhistorie:** TÜV-Mängel direkt aus dem Bericht, Reparaturen aus Rechnungen als Einträge bei der Baugruppe. Offene Mängel derselben Baugruppe lassen sich dabei als behoben markieren.
- **Keine Dubletten:** Mängel und Reparaturen werden nicht doppelt angelegt; vorhandene doppelte Mängel und völlig gleiche Reifensätze räumt die App beim Start einmal auf.

## 4.980 (Build 2)

Dieser Build enthält alles aus Build 1. Schwerpunkt: alles rund ums Auto im Alltag.

- **Parkplatz merken:** Nach jeder Autofahrt merkt sich die App, wo das Auto steht. Außerhalb deiner gespeicherten Orte fragt eine Mitteilung nach der Parkuhr (30 min, 1 h, 2 h) und erinnert 10 Minuten vor Ablauf. Im Live-Tab zeigt „Dein Auto“ Entfernung, Notiz, Etage und Foto und führt dich zu Fuß hin. Siri: „Wo steht mein Auto mit JourneyPulse“.
- **Ankunftszeit teilen:** Der Papierflieger in der Navigation öffnet eine Nachricht „Bin voraussichtlich um 17:42 in …“ an deinen Favoriten-Kontakt (Einstellungen → Navigation). iOS verschickt Nachrichten nie ohne Bestätigung. Automatisch geht es per Kurzbefehl: Automation „Bei CarPlay-Verbindung“ → „Ankunftszeit“ (JourneyPulse) → „Nachricht senden“.
- **Parken am Ziel:** Der P-Knopf in Routenübersicht und Navigation zeigt Parkhäuser und Tiefgaragen bis 1 km ums Ziel – in 25 deutschen Städten mit freien Plätzen live (ParkAPI), sonst aus OpenStreetMap. Antippen plant die Route zum Parkhaus.
- **Fahrprofile:** Einstellungen → Fahrzeug & Routenoptionen: Pkw, Pkw mit Anhänger, Wohnmobil oder Motorrad. Wohnmobile über 3,5 t werden mit Höhe, Breite, Länge und Gewicht geroutet; mit Anhänger plant und warnt die App mit dem Höchsttempo des Gespanns (80 oder 100 km/h).
- **Routenoptionen:** Maut, Autobahnen und Fähren meiden – dauerhaft in den Einstellungen oder je Fahrt im Optionen-Menü der Routenübersicht.
- **Umweltzonen:** Die Routenübersicht zeigt Umweltzonen auf der Route und ob deine Plakette passt. Dafür in der Fahrzeugakte unter Fahrzeugdaten die Schadstoffklasse eintragen. Auf Wunsch fährt die Route um Zonen herum, in die du nicht darfst; bei Navigation kommt 2 km vorher eine Ansage.
- **Unterwegs im Ausland:** Beim Grenzübertritt sagt die App Tempolimits und Vignette bzw. Maut des neuen Landes an. Mehr → Unterwegs im Ausland listet Regeln, Pflichtausrüstung, Alkoholgrenze und Lichtpflicht für 16 Länder.
- **Rückrufe:** Fahrzeugakte → Fälligkeiten → Rückrufe öffnet die KBA-Rückrufdatenbank, kopiert die FIN und hält das Ergebnis fest. Offene Rückrufe stehen rot in der Akte; alle drei Monate kommt eine Erinnerung.
- **Unfallhilfe:** Mehr → Unfallhilfe oder Siri: Direktwahl 112, Pannenhilfe (Standard ADAC) und Versicherung, dein Standort mit Adresse und Koordinaten, eine Checkliste zum Absichern und ein Unfallbericht mit Unfallgegner, Zeugen und Fotos – als PDF teilbar.
- **Frosthinweis:** Der Abfahrtscoach meldet sich bei Frost oder Reifgefahr zur Abfahrtszeit: „Scheiben kratzen, ca. 5 min früher los“. Vorhersage von Open-Meteo; abschaltbar unter Einstellungen → Navigation.

## Beta in TestFlight: 4.980 (Build 1)

Dieser Build ist als Beta in TestFlight veröffentlicht und enthält alles aus 4.972. Schwerpunkt: die neue **Fahrzeugakte** unter Mehr → Fahrzeugakte. Ausführlich: [Fahrzeugakte](Fahrzeugakte).

- **Dokumentenablage:** Rechnungen, TÜV-Berichte, Fahrzeugschein, Versicherung oder Garantie scannen (auch mehrseitig), aus Fotos übernehmen oder als PDF importieren. Der Text wird auf dem Gerät erkannt und ist durchsuchbar.
- **Automatische Einordnung:** Nach dem Scan erkennt die App die Art des Dokuments – etwa Reifenrechnung oder TÜV-Bericht – und schlägt Titel (Werkstatt, Prüfstelle) und Datum vor. Eine Statuszeile zeigt, wann die Analyse fertig ist und was erkannt wurde. Deine Eingaben haben immer Vorrang.
- **Ausgabenprotokoll und Kosten:** Ausgaben mit Einzelpositionen, Beleg und Gewährleistung. Die Kostenübersicht zeigt je Jahr Summe, Verlauf, Kosten pro Kilometer und Kategorien; Tankungen kommen automatisch dazu. „Ausgabe aus diesem Dokument erfassen“ liest Datum, Werkstatt, km-Stand, Beträge und Positionen aus – mit Apple Intelligence, sonst per Texterkennung – und wählt die passende Kategorie (Räderwechsel → Reifen, Ölwechsel → Wartung).
- **Wartungsplan:** Ölwechsel, Inspektion, Zahnriemen, Bremsflüssigkeit, HU und mehr – fällig ist, was zuerst eintritt, Datum oder Kilometer. Intervalle sind Richtwerte und überschreibbar. Erinnerungen vor Fälligkeiten und vor Ende einer Gewährleistung.
- **Historie:** TÜV-Mängel mit Schadenhistorie je Baugruppe, Reifensätze mit DOT-Alter, Profiltiefe und Kilometern, Reparaturen verknüpft mit OBD-Fehlercodes.
- **Export:** Fahrzeughistorie als PDF (auf Wunsch mit allen Belegen) und Jahreskosten als CSV mit dienstlichem Anteil.
- **Alltag:** Der Abfahrtscoach erwähnt bald fällige Wartung, neues Widget „Nächste Wartung“, Siri: „Wann ist der nächste Service fällig mit JourneyPulse“ und „Was hat das Auto dieses Jahr gekostet mit JourneyPulse“.
- **iCloud-Sicherung:** sichert jetzt auch Dokumente und Tankbeleg-Fotos.
- **Repariert:** „Arbeitszeit starten?“ kommt nur noch einmal pro Aufenthalt. Abfahrtscoach und Abfahrtstipp nennen das Ziel nach deinem gespeicherten Ort.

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
