# Neu in der Beta

🇬🇧 [English version](New-in-the-Beta)

Diese Seite listet, was sich gegenüber der letzten veröffentlichten Version geändert hat: zuerst, woran gerade gearbeitet wird, dann, was die letzte Beta gebracht hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.91 |
| **Letzte veröffentlichte Beta (TestFlight)** | 4.95 (Build 9) |
| **Zur Prüfung bei Apple** | 4.94 (Build 7), erscheint nach der Freigabe im App Store |
| **Aktuell in Arbeit** | 4.961 (Build 3) |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht ausgiebig im Fahrzeug erprobt. Sie können sich bis zur Veröffentlichung ändern.

## Aktuell in Arbeit

Für 4.96 (Build 1):

> ℹ️ **Ohne E-Auto entwickelt:** Ich besitze selbst kein Elektroauto und kann die Elektro-Funktionen deshalb nicht live testen. Ich bin auf dein Feedback angewiesen: Bitte melde Auffälligkeiten und schicke die Debug-Logs mit (Einstellungen → Wartung & Debug, „Verbose Debug-Logs“ einschalten, Fahrt machen, Log per Mail senden).

- **Elektroauto:** Unter *Einstellungen → E-Auto & Laden* das Fahrzeug als Elektroauto einstellen und aus 38 Modellen wählen (Akku, Verbrauch, Ladekurve) oder ein eigenes Profil anlegen. Neu in der Liste: Mercedes CLA 250+ EQ. Die Werte sind Richtwerte; ein Verbrauchsfaktor gleicht Winter oder Anhänger aus.
- **Ladesäulensuche:** Liste oder Karte mit Steckern, Leistung und geschätzter Ladezeit für dein Auto, auch in CarPlay. Grundlage ist das Ladesäulenregister der Bundesnetzagentur (einmalig ca. 25 MB), fürs Ausland optional OpenChargeMap mit eigenem kostenlosem Key. Die Belegung (frei/besetzt) gibt es noch nicht.
- **Ladeplanung:** Beim Navigationsstart fragt die App nach dem Akkustand und schlägt einen oder mehrere Ladestopps vor, so dass Fahren und Laden zusammen möglichst kurz sind und an Säule und Ziel der eingestellte Mindest-Akkustand bleibt. „Übernehmen“ macht die Säulen zu Zwischenzielen. Unterwegs wird der Akkustand hochgerechnet; weicht er spürbar ab, kommt ein neuer Vorschlag.
- **Ankunftszeit bis zum Endziel:** Bei Zwischenzielen zählen Folgeetappen und Ladezeiten mit, im Banner, in CarPlay und in der Live-Aktivität.
- **CarPlay:** Mit Elektroauto ersetzt der Ladesäulen-Knopf den Knopf „Auf iPhone öffnen“; der Tankstopp-Planer ist dann aus.

Für 4.96 (Build 2):

- **Ladesäulenliste bleibt stehen:** Liste und Karte springen bei GPS-Updates nicht mehr an den Anfang bzw. zum Standort. Neu gesucht wird beim Ändern der Filter, beim Herunterziehen der Liste oder wenn du mehr als 2 km weitergefahren bist.
- **Einstellungen „E-Auto & Laden“:** Ein Tipp irgendwo im Bereich öffnet nicht mehr die Fahrzeugauswahl; die Werte neben den Plus/Minus-Knöpfen sind wieder vollständig lesbar.

Für 4.96 (Build 3):

- **Ladesäulenliste beim Scrollen ruhig:** Die Liste wird nicht mehr im Hintergrund neu aufgebaut. Die geschätzte Ladezeit je Säule gilt für den Akkustand zum Zeitpunkt der Suche. Über *Orte → Laden* geöffnet, schließt sich die Ansicht nicht mehr von selbst; auf dem Gerät bestätigt.
- **Weniger Last mit OBD-Adapter:** Statusleiste, Karte und CarPlay werden während der Live-Abfrage nicht mehr mehrmals pro Sekunde neu gezeichnet. Das Adapter-Protokoll aktualisiert nur noch die Diagnoseansicht. Im Fahrzeug noch nicht erprobt.
- **Gespeicherte Orte:** Die Liste sortiert erst nach 50 m Bewegung neu nach Entfernung und springt nicht mehr bei jedem GPS-Update.
- **Persönliches Routing:** Die Auswertung im Hintergrund wird nicht mehr bei jedem Öffnen der App verschoben und läuft dadurch wieder regelmäßig.
- **Aufgeräumt:** rund 1.200 Zeilen ungenutzter Code entfernt.

Für 4.96 (Build 4):

- **„Display im Tracking aktiv halten“ wirkt wieder:** Nach längerem Stand schaltete der Parkmodus die Display-Sperre ab, sodass das Display zu Hause trotzdem ausging.
- **Weniger Ausreißer zu Hause:** Der grobe WLAN-/Funkzellen-Standort, der den Parkmodus beendet, gelangt nicht mehr in die Aufzeichnung. Keine Sprünge von 100 m und mehr und keine Schein-Fahrten mehr am Zuhause-Ort. Auf dem Gerät noch nicht bestätigt.
- **Keine Kilometer im Aufenthalt:** Im Stand zählt GPS-Rauschen innerhalb der Ortungsungenauigkeit nicht mehr als Strecke; ein Aufenthalt zu Hause zeigt nur noch wenige Meter statt Kilometer. Gehen und Fahren werden weiter vollständig gezählt. Bereits gespeicherte Fahrten bleiben unverändert.
- **HealthKit-Status ehrlich:** *Einstellungen → HealthKit* zeigt Gesperrt / Nicht angefragt / Eingeschränkt statt pauschal „Aktiviert“.

Für 4.96 (Build 5):

- **Verlauf übersichtlicher:** Jede Zeile zeigt Uhrzeiten und Dauer statt zweimal das volle Datum, Strecke, Verkehrsmittel und Zweck stehen in einer Zeile. Fahrten heißen nach Start und Ziel (z. B. „Zuhause → Büro“), wenn beide Enden an gespeicherten Orten liegen; Aufenthalte zeigen kein Verkehrsmittel mehr.
- **Dezimalkomma:** Strecken erscheinen auf Deutsch mit Komma (21,83 km), auch in CarPlay und Navigation.
- **Einstellungen:** Suche über alle Bereiche, mehrere Abschnitte gleichzeitig offen, neue Reihenfolge mit dem Bereich *Wartung* ganz unten. „Einstellungen zurücksetzen“ fragt nach, die Sprachausgabe hat einen eigenen Bildschirm, der Display-Schalter ist direkt sichtbar.
- **Barrierefreiheit:** Schriften in Intro, Sprachstart und Sprachwahl wachsen mit der Textgröße.

Für 4.961 (Build 1):

- **Fremdes Fahrzeug:** Neuer Schalter unter *Mehr → Tanken*. Solange er an ist, zählen neue und die laufende Fahrt nicht in Kilometerstand und Verbrauch. Einzelne Fahrten lassen sich im Fahrtdetail unter „Fahrtenbuch“ nachträglich umstellen.
- **Display während der Navigation:** „Display aktiv halten“ gilt jetzt während der ganzen Navigation, auch mit CarPlay. Bei reiner Aufzeichnung mit CarPlay darf das iPhone-Display weiterhin ausgehen.
- **Hazards direkt melden:** Der orange Warnknopf unten links in der Live-Karte meldet Blitzer, Stau, Baustelle, Sperrung und andere Gefahren an der aktuellen Position. Blitzer lassen sich jetzt auch im Orte-Tab unter „Hazard melden“ melden.

Für 4.961 (Build 2):

- **Kreisverkehr mit Richtung:** Die Ansage nennt Ausfahrt und Richtung („an der zweiten Ausfahrt den Kreisverkehr verlassen Richtung …“). Das Symbol zeigt die Fahrtrichtung gegen den Uhrzeigersinn, passend zum Rechtsverkehr.
- **Verlauf:** Fahrten heißen wieder nach dem richtigen Startort, auch wenn der erste Spurpunkt erst ein Stück hinter dem Zuhause liegt. Längere Fahrten erscheinen nicht mehr fälschlich als „Zu Fuß“.
- **Absturz beim Start behoben:** Betraf „Display aktiv halten“ während der Navigation.
- **Einstellungen:** Es ist immer nur ein Abschnitt gleichzeitig aufgeklappt.
- **Prozentangaben:** Ladestände im E-Auto-Bereich erscheinen in der App-Sprache (Deutsch „80 %“, Englisch „80%“).

Für 4.961 (Build 3):

- **Fahrterkennung ohne Beacon:** Unterwegs trennt die lückenlose Aufzeichnung Fahrt und Aufenthalt jetzt allein aus GPS und Bewegungserkennung. Sobald gefahren wird, endet ein Aufenthalt. Steht das Fahrzeug fünf Minuten und meldet die Bewegungserkennung kein Auto mehr, wird aus der Fahrt ein Aufenthalt; ein Stau trennt die Fahrt nicht. Der Fahrzeug-Beacon ist nur noch eine optionale Verbesserung. Die neue Fahrt beginnt am Parkplatz des Aufenthalts, nicht erst dort, wo das Fahrtempo bemerkt wurde.
- **Fahrzeug-Beacon robuster:** Ein kurzer Funkausfall während der Fahrt beendet sie nicht mehr; erst zwei Minuten Stillstand zählen als Aussteigen. Fährt das Auto nach längerem Stehen los, wird der Beacon wieder scharf geschaltet.
- **Verlauf:** Beginnt oder endet eine Fahrt am Abschnitt „Zuhause“, heißt Start bzw. Ziel jetzt immer Zuhause, auch wenn ein anderer gespeicherter Ort näher am Rand des Zuhause-Bereichs liegt.
- **Lückenlos aufzeichnen ab Werk an:** Bei Neuinstallationen ist der Schalter eingeschaltet, damit Arbeitstage mit Zwischenzielen vollständig als Fahrten und Aufenthalte erscheinen. Eine bestehende Einstellung bleibt unverändert.
- **Live-Karte:** Der Hazard-Knopf sitzt rechts über dem Tab-Knopf, links bleibt Platz für das Tempolimit.

## Letzte veröffentlichte Beta: 4.95 (Build 9)

Gegenüber 4.94 (Build 7) brachten die Betas 4.95 (Build 1 bis 9) Folgendes.

Für 4.95 (Build 1):

- **Offline-Karten für mehrere Regionen:** Statt eines einzigen Deutschland-Kachelsatzes lässt sich jetzt je Region ein eigener Satz laden, aktualisieren und löschen. Verfügbar sind **DACH** (Deutschland, Österreich, Schweiz, als ein Satz für grenzüberschreitende Routen, ca. 6,6 GB) und **Tunesien** (ca. 170 MB); USA folgt. Die App wählt den passenden Satz automatisch nach Standort und Ziel, außerhalb aller Gebiete routet Apple Maps. Ein schon installierter Deutschland-Satz bleibt erhalten und erscheint unter DACH. Details: [Offline-Karten](Offline-Karten). Auf dem Gerät noch nicht erprobt.

Für 4.95 (Build 2):

- **Absturz beim Auswerten behoben:** „Jetzt auswerten“ im persönlichen Routing brachte die App zum Absturz, sobald der DACH-Satz installiert war — die 6,6 GB große Datei passte nicht in den Adressraum, den iOS einer App standardmäßig zugesteht. Die App darf große Kachelsätze jetzt vollständig einbinden; das betraf ebenso Offline-Routing, Spurempfehlung und Tempolimit über DACH. Auf dem Gerät bestätigt.

Für 4.95 (Build 3):

- **Schnellere Gefahrenabrufe:** Fallen die Overpass-Server aus, probiert die App nicht mehr bei jedem Abruf alle nacheinander bis in die Zeitüberschreitung; gleichzeitige Abrufe für dasselbe Gebiet teilen sich eine Anfrage.
- **Robustere Offline-Karten:** Ein beschädigtes oder unvollständig geladenes Kachelarchiv wird vor dem Öffnen erkannt, statt die App abstürzen zu lassen.
- **Persönliches Routing:** Fahrten unter 300 m werden bei der Auswertung übersprungen.

Für 4.95 (Build 4):

- **Sicherung in iCloud und Wiederherstellung:** Unter *Einstellungen* sichert „In iCloud sichern“ Fahrten mit allen Punkten, Orte, Fahrtenbuch, Arbeitszeiten, OBD-Daten und alle Einstellungen in deinem iCloud Drive; eine neue Sicherung ersetzt die vorherige. „Aus iCloud wiederherstellen“ holt alles nach einer Neuinstallation oder auf einem neuen iPhone zurück, danach die App einmal neu starten. Die bisherige iCloud-Synchronisierung entfällt. Durch automatische Tests abgedeckt, auf dem Gerät noch nicht erprobt.
- **Einstellungen:** Stehen zwei Schaltflächen in einer Zeile, löst ein Tipp nur noch die getippte aus. Bisher konnte etwa „Aktualisieren“ bei den Offline-Karten die Löschabfrage öffnen oder „In iCloud sichern“ die Wiederherstellung.

Für 4.95 (Build 5):

- **Ruhigere Aufzeichnung zuhause:** Mit *Lückenlos aufzeichnen* entsteht keine Mini-„Fahrt“ mit 0 m mehr zwischen den „Zuhause“-Abschnitten, wenn Geofence oder Heim-Beacon kurz ein Verlassen melden, obwohl das iPhone liegen bleibt. Eine Fahrt beginnt erst, wenn eine genaue Position klar außerhalb des Heim-Radius liegt. Auf dem Gerät noch nicht erprobt.
- **KI-Zusammenfassung einer Fahrt:** sachlicher Stil, Zahlen werden unverändert übernommen, keine erfundenen Angaben mehr. Kurze Fußwege zählen als Aufenthalt, besuchte Orte erscheinen mit Dauer.
- **Neue Logo-Animation** beim Start; bei „Bewegung reduzieren“ nur ruhiges Ein- und Ausblenden. *Einstellungen › Über › Logo ansehen* spielt sie ab und lässt sie wiederholen.
- **Beacon-UUIDs:** Die UUID steht jetzt direkt unter *Fahrzeug-Beacon* bzw. *Heim-Beacon* und erscheint nur, solange der Schalter an ist.

Für 4.95 (Build 6):

- **CarPlay-Neuverbindung:** Trennt sich CarPlay zwischendurch und verbindet sich wieder, laufen Ansagen und Musik danach normal weiter. Bisher konnte die Wiedergabe nach der ersten Ansage stehen bleiben.
- **Audioausgabe-Profile:** Unter *Einstellungen › Sprachausgabe › Audioausgabe* stehen neben „Automatisch“ (wie bisher) zwei neue Profile: **iPhone-Lautsprecher** spielt Ansagen immer über das iPhone, auch bei verbundenem Auto oder Kopfhörer, mit eigener Ansagelautstärke. **Freisprecheinrichtung** nutzt den Sprachkanal der Freisprechanlage wie ein Telefonat; eine einstellbare Pause (0–5 s) vor jeder Ansage gibt der Verbindung Zeit, damit der Anfang nicht verloren geht.

Für 4.95 (Build 7):

- **Eigene Meldungen bleiben erhalten und warnen:** Selbst gemeldete Blitzer und Gefahren werden auf dem Gerät gespeichert und lösen Warnungen aus wie Meldungen anderer Quellen. Bisher gingen sie nach kurzer Zeit verloren. Verwaltet werden sie unter *Einstellungen › Warnungen › Eigene Meldungen*: ein- und ausschalten, Art und Notiz ändern, löschen. Ein gemeldeter Stau läuft nach zwei Stunden ab; direkt nach dem Melden warnt die eigene Meldung fünf Minuten lang nicht. Die Meldungen sind in iCloud-Sicherung und JSON-Export enthalten.
- **Neue Hinweistöne** für Gefahren und Tempolimit: besser hörbar im Auto, einheitlich laut, Warnton kürzer.
- **Freisprecheinrichtung:** In der Pause vor einer Ansage spielt die App jetzt Stille ab. So bleibt die Verbindung offen, statt vor der Ansage wieder getrennt zu werden.
- **Einstellungen › Warnungen & Töne:** Ein Tipp auf „Datenquellen & Filter“, „Eigene Meldungen“ oder „Audio-Diagnose“ öffnet nur noch diese Seite statt alle nacheinander.

Für 4.95 (Build 8):

- **Zwischenziele bei laufender Navigation:** Wählst du während der Navigation einen weiteren Ort, fragt die App, ob er das **neue Ziel** oder ein **Zwischenziel** werden soll. Gibt es mehrere Zwischenziele, wählst du zwischen **optimaler Route** (kürzeste Gesamtstrecke nach Luftlinie, das Endziel bleibt am Ende) und **manueller Reihenfolge**. Über den Knopf mit der Anzahl im Navigationsbanner öffnest du die Liste: Zwischenziele verschieben, per Wischen löschen oder „Optimal sortieren“. Nach einer Änderung wird neu geroutet; die Zwischenziele bleiben nach einem App-Neustart erhalten. Nur auf dem iPhone, noch nicht in CarPlay.

Für 4.95 (Build 9):

- **CarPlay: Tacho und Tempolimit sofort:** Die Einblendungen werden nur noch neu gezeichnet, wenn sich ein angezeigter Wert ändert, statt jede Sekunde. Dadurch reagieren Tacho und Tempolimit auch im Sparmodus ohne Verzögerung. Der *Sparmodus* schaltet jetzt nur noch auf die flache Karte.
- **CarPlay startet immer mit der Karte:** Die Auswahl zwischen Karte und Widget sowie „Beim Verbinden Modus auswählen“ entfallen. Das kompakte Bedienfeld erscheint nur noch, wenn das Fahrzeug die Karte nicht anzeigen kann.
- **Klarere Ansagen:** Ansagen melden sich als Navigationsansage an. Hörbücher und Podcasts pausieren, Musik wird leiser, und das Auto behandelt die Ansage nicht mehr als Nebenton. Gefahrenwarnungen sprechen mit derselben Stimme wie die Navigation. Tipp: unter *iOS-Einstellungen › Bedienungshilfen › Gesprochene Inhalte* die Stimme in „Premium“ oder „Erweitert“ laden. Das Profil „Freisprecheinrichtung“ klingt technisch bedingt wie ein Telefonat; im Auto „Automatisch“ verwenden.
- **Weniger Akkuverbrauch beim Navigieren:** Gefahrenmeldungen werden nach Strecke nachgeladen (etwa alle 1,25 km, spätestens nach einer Minute, im Stand gar nicht) statt alle paar Sekunden. Während der Fahrt pausieren die Suche nach Orten in der Nähe und die Adressabfrage. Mit verbundenem CarPlay darf das iPhone-Display ausgehen, und die iPhone-Karte läuft flach und ruhiger. Das Tempolimit wird beim Wechsel auf den nächsten Straßenabschnitt abgefragt statt alle 3 Sekunden; die Live-Aktivität aktualisiert sich höchstens alle 10 Sekunden.
- **Genauerer OBD-Verbrauch:** Der Luftmassenstrom wird in jeder Abfragerunde gelesen, Drehzahl, Motorlast und Drosselklappe nur noch jede dritte Runde. Die Geschwindigkeit für die Verbrauchsstrecke kommt vom GPS; nur bei schwachem GPS (z. B. Tunnel) fragt die App sie in jeder Runde per OBD ab. So sind die Abfragerunden kürzer und die Verbrauchswerte dichter. Kurze Aussetzer bis 30 Sekunden werden mit dem Mittel der Nachbarwerte überbrückt, statt im Ø-Verbrauch zu fehlen.

Im Fahrzeug noch nicht erprobt.

## Zur Prüfung bei Apple: 4.94 (Build 7)

Dieser Build ist bei Apple zur Prüfung eingereicht und wird nach der Freigabe die neue App-Store-Version.

Gegenüber der App-Store-Version 4.91 brachten die Betas 4.92 bis 4.94 Folgendes:

### Neue Funktionen

- **CarPlay: „Ort merken“:** Der oberste Knopf in der rechten Kartenleiste speichert den aktuellen Standort als Ort. Ein kurzer Hinweis bestätigt das Speichern oder meldet, dass gerade kein Standort vorliegt.
- **CarPlay: ein Knopf für Start und Stopp:** Das Symbol zeigt, was ein Tippen bewirkt: Navigation beenden, Aufnahme stoppen oder Aufnahme starten. Die Abbiegeanweisung steht wieder am oberen Bildrand.
- **CarPlay: Sparmodus (im Test):** Ein neuer Schalter unter *Einstellungen → CarPlay* senkt die Last auf iPhone und CarPlay. Die Karte ist dann flach statt 3D, und die Einblendungen werden nicht mehr jede Sekunde neu gezeichnet, sondern nur bei Änderungen. Standardmäßig ist er aus. Noch offen ist, ob Warnungen und Anweisungen im Sparmodus im Fahrzeug genauso schnell erscheinen.
- **Termin-Erinnerungen aus dem Kalender:** Termine mit Ortsangabe in den nächsten 48 Stunden bekommen eine Abfahrtserinnerung. Die Fahrzeit schätzt die App vom aktuellen Standort mit Verkehrsprognose, dazu kommt ein wählbarer Zeitpuffer. Die Mitteilung kommt 5 bis 60 Minuten vor der berechneten Abfahrt, nennt Termin, Fahrzeit und Abfahrtszeit und öffnet beim Antippen die Routenübersicht zum Terminort. Sie wird als zeitkritisch zugestellt und kommt deshalb auch bei aktivem Fokus durch.
  - Ganztägige, abgesagte und reine Online-Termine (Teams, Zoom, Links, Einwahlnummern) werden übersprungen.
  - Der Kalenderzugriff ist optional: im Intro oder unter *Einstellungen → Navigation*. Die Termine bleiben auf dem Gerät, Apple Karten erhält für die Fahrzeit nur Start und Ziel.
- **Parkmodus:** Läuft die Aufzeichnung und das iPhone steht seit fünf Minuten, ortet die App nur noch über WLAN und Mobilfunk. Das GPS ist dann aus, und das Display darf trotz „Display aktiv halten“ wieder sperren. Sobald du losgehst oder losfährst oder sich der Standort deutlich ändert, gilt sofort wieder die volle Genauigkeit, ohne dass die Fahrt unterbrochen wird.
  - Während einer Zielführung gibt es keinen Parkmodus. Abschalten lässt er sich zusammen mit „Automatische Genauigkeit“.
- **Arbeitszeit direkt aus der Mitteilung:** Langes Drücken auf „Arbeitszeit starten?“ oder „Arbeitszeit beenden?“ bietet „Jetzt starten/beenden“, „Ankunft/Abfahrt übernehmen“ und „Ignorieren“. Kurzes Antippen öffnet die Abfrage wie bisher in der App.

### Bedienung

- **Statusleiste:** Die kleinen Symbole oben im Live-Tab lassen sich leichter treffen. Navigation beenden, Trip beenden und OBD trennen oder verbinden gehen jetzt auch per Tippen, jeweils mit Rückfrage. Langes Drücken funktioniert weiterhin als Abkürzung.
- **Live-Tab:** Beim Zurückkehren in die App springt sie nur noch dann in den Live-Tab, wenn eine Fahrt läuft oder navigiert wird. Wer zuletzt in den Einstellungen war, bleibt dort.
- **Banner nach Wichtigkeit:** Eine Warnung, etwa vor einem Blitzer, muss nicht mehr hinter einer Info wie „Trip gestartet“ warten. Wichtigere Banner verdrängen weniger wichtige sofort, das verdrängte Banner erscheint danach wieder.
- **Navigation ohne Ziel:** Statt stumm nichts zu tun, wechselt die App in den Tab „Orte“ und weist darauf hin, dass zuerst ein Ziel gewählt werden muss.
- **Bewegungsfreigabe:** Fehlt die Freigabe für „Bewegung & Fitness“, erscheint einmal je Sitzung ein Hinweis mit direktem Sprung in die Einstellungen.
- **Fahrten löschen:** Wischen zum Löschen und „Alle löschen“ fragen jetzt vorher nach.

### Korrekturen

- **Auto-POI:** Bei einem Halt während einer laufenden Aufzeichnung entstand kein Ort mehr automatisch, weil der Parkmodus nach fünf Minuten die Standortmeldungen abschaltet. Jetzt wird der Auto-POI beim Eintritt in den Parkmodus angelegt, sobald die eingestellte Aufenthaltsdauer erreicht ist.
- **CarPlay-Dashboard:** Die Live Activity zeigt dort Tempo und nächste Gefahrenstelle statt eines zweiten Manöverpfeils neben der Navigationsanzeige.

- **Lücken in der Aufzeichnung:** Kamen längere Zeit keine Standorte an (über 60 Sekunden im Hintergrund, über 90 Sekunden im Vordergrund), sollte die App gezielt einen neuen Standort holen. Das passierte nie, jetzt funktioniert es.
- **Zuhause-Automatik:** Der Status der Ortungsfreigabe wird wieder richtig erkannt. Vorher konnte die Zuhause-Automatik nie als bereit gelten.
- **OBD-Diagnose:** Schlägt das Schreiben oder Zurücksetzen eines Werts fehl (Sperre, Expertenmodus, Fahrzeug rollt, Face ID, Prüfung danach), nennt die App jetzt den Grund, statt den Fehler stillschweigend zu übergehen.
- **Live-Karte:** Die Karte rechnet während der Fahrt weniger, weil OBD-Werte und der Gefahren-Filter nicht mehr bei jedem neuen Standort neu ausgewertet werden.
- **Live Activity:** Nach einer Nacht im Aufenthalt zeigte die Fahrtdauer beim Losfahren die Zeit seit Mitternacht (etwa „7 h 44 min“ statt einer Viertelstunde). Das ist behoben.
- **Tunnel:** Die Koppelnavigation springt beim Abbremsen ohne Tunnel nicht mehr kurz an. Die längere Wartezeit von 8 Sekunden gilt jetzt, sobald OBD oder GPS unter etwa 20 km/h liegt.
- **Siri und Fahrzeug-Beacon:** „Gefahr melden“ per Siri und das Merken des Parkplatzes beim Verlassen des Fahrzeugs bekommen wieder einen frischen Standort, statt nach einigen Sekunden ohne Ergebnis abzubrechen.

### Englische Oberfläche

- Das Intro mit allen Berechtigungen und die Berechtigungsübersicht in den Einstellungen gibt es jetzt auf Englisch.
- Die Termin-Erinnerung ist auch auf Englisch verfügbar.
- Die Schaltfläche „Weiter“ heißt auf Englisch „Next“ statt „Further“.

Was in 4.91 neu war, steht in den Versionshinweisen im App Store.
