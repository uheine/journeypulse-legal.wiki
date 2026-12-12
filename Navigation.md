# Navigation

🇬🇧 [English version](Navigation-Guide)

JourneyPulse navigiert dich Schritt für Schritt zum Ziel – mit Sprachansagen, Abbiegehinweisen, Tempolimit-Anzeige und (optional) komplett offline. Die Navigation läuft im **Live**-Tab und in [CarPlay](CarPlay).

## Navigation starten

Ein Ziel wählst du aus:

- Suchtreffern (Apple Maps),
- gespeicherten Orten, Home/Arbeit-Schnellzielen und zuletzt genutzten Zielen (siehe [Orte und POIs](Orte-und-POIs)),
- Sprachbefehl über den Mikrofon-Knopf im Live-Tab („Wohin soll ich dich navigieren?“),
- Siri und Kurzbefehle (z. B. „nach Hause“ oder „zur Arbeit“ navigieren), auf Deutsch und Englisch. Siri antwortet erst, wenn die Route steht, und nennt Strecke und Dauer.

Nach dem Start wechselt die App automatisch in den Live-Tab. Dort siehst du Route, nächste Anweisung, Reststrecke, Restzeit und Ankunftszeit. Während der Navigation hält die App die Ortung auf hoher Genauigkeit – auch im Hintergrund. Das kostet Akku, siehe [Energie und Akku](Energie-und-Akku). Die Navigation endet am Ziel von selbst – auch wenn du bis zu 300 m davor parkst: Sobald die App das Fahrtende erkennt, gilt das Ziel als erreicht.

**Anzeige während der Zielführung.** Damit Karte und Abbiegehinweis möglichst viel Platz bekommen, räumt der Live-Tab auf, solange eine Navigation läuft:

- Die **Statuskarte** oben schrumpft auf eine Zeile mit Tempo, Strecke und Dauer. Steht eine Gefahr an, ersetzt ihr Hinweis (z. B. „Stau in 400 m“) Strecke und Dauer.
- Das **Navigationsbanner** unten zeigt Pfeil und Entfernung links, daneben groß die nächste Anweisung und darunter die Folgeanweisung. Die Fußzeile nennt Reststrecke, Restzeit und Ankunft; eine Verzögerungszeile erscheint nur, wenn eine Verzögerung bekannt ist.
- Die **Tab-Leiste** blendet sich im Live-Tab aus. Der runde Knopf unten rechts auf der Karte holt sie für einige Sekunden zurück, damit du in einen anderen Tab wechseln kannst. In den anderen Tabs bleibt sie sichtbar, sodass du jederzeit zur Live-Ansicht zurückkommst.

In der Routenübersicht und ohne Navigation sieht der Live-Tab aus wie gewohnt.

**Zwischenziele:** Die Route kann über mehrere Zwischenstopps führen. Nach der Ankunft an einem geht es automatisch zum nächsten und zuletzt zum Endziel weiter.

- **Während der Navigation hinzufügen:** Wählst du einen weiteren Ort (etwa aus der Suche oder unter *Orte*), fragt die App: **Neues Ziel** ersetzt die laufende Navigation, **Zwischenziel hinzufügen** nimmt den Ort vor dem Endziel dazu.
- **Reihenfolge:** Gibt es mehrere Zwischenziele, wählst du **Optimale Route** (kürzeste Gesamtstrecke nach Luftlinie, das Endziel bleibt am Ende) oder **Manuelle Reihenfolge**.
- **Verschieben und löschen:** Der Knopf mit der Anzahl im Navigationsbanner öffnet die Liste. Dort verschiebst du Zwischenziele, löschst sie per Wischen oder sortierst sie mit „Optimal sortieren“ neu. Mit „Fertig“ wird übernommen und bei Bedarf neu geroutet.
- Die Zwischenziele bleiben nach einem Neustart der App erhalten. Bisher nur auf dem iPhone, nicht in CarPlay.

## Routenübersicht

Vor dem Start zeigt die **Routenübersicht** bis zu drei Vorschläge mit Strecke und Fahrzeit.

- Die erste Route ist als „Empfohlen“ markiert, die anderen als „Alternativroute“.
- Das **Optionen-Menü** (Beta, nur bei Autofahrten) zeigt das Fahrprofil und lässt dich für diese Fahrt Maut, Autobahn, Fähren und Umweltzonen meiden. Führt eine Route trotzdem über Autobahn, steht „mit Autobahn“ daran. Dauerhafte Vorgaben: siehe [Unterwegs mit dem Auto](#unterwegs-mit-dem-auto-beta).
- Liegen Umweltzonen auf der Route, zeigt die Übersicht sie an und ob deine Plakette passt.
- Der **P-Knopf** zeigt Parkhäuser am Ziel (siehe unten).
- **Starten** übernimmt die gewählte Route, **Abbrechen** schließt die Übersicht.
- Die Übersicht bleibt stehen, bis du sie schließt.

Zusätzlich gibt es den **Abfahrtszeit-Berater**: Wenn eine Abfahrt bis zu 90 Minuten früher oder später auf derselben Strecke bisher deutlich schneller war, zeigt ihn die Übersicht. Für regelmäßige Fahrten kommt auf Wunsch vorab eine Mitteilung (Einstellungen → Navigation & Ansagen → „Abfahrtszeit-Tipps“). Sie kommt nur an den Wochentagen, an denen du die Strecke tatsächlich fährst, und entfällt, wenn du schon unterwegs bist oder die Strecke 30 Tage nicht gefahren bist. Ein Tipp auf die Mitteilung öffnet die Routenübersicht zum Ziel. Sind Mitteilungen für JourneyPulse ausgeschaltet, zeigt die Einstellung einen Hinweis.

## Abfahrtscoach

Der Abfahrtscoach (seit 4.972 Build 3) geht einen Schritt weiter als die Abfahrtszeit-Tipps: Etwa 45 Minuten vor einer regelmäßigen Autofahrt prüft die App im Hintergrund die Lage auf der echten Route. Er vergleicht die aktuelle Fahrzeit laut Apple Karten mit deiner typischen Fahrzeit aus bisherigen Fahrten, sucht Stau, Baustellen und Sperrungen der Autobahn GmbH (und von HERE, wenn eingerichtet), die genau auf deiner Route liegen, prüft die erste DWD-Wetterwarnung ab Stufe 2 unterwegs und schaut bei knapper Reichweite nach der günstigsten offenen Tankstelle vor dem Punkt, an dem es eng wird (mit [Tankerkönig-Schlüssel](Optionale-Dienste#tankerkönig-spritpreise)).

Fällt etwas auf – mindestens 5 Minuten Verspätung, eine Sperrung, eine Wetterwarnung, ein nötiger Tankstopp oder eine laut Historie schnellere Abfahrtszeit –, kommt etwa 10 Minuten vor der empfohlenen Abfahrt eine Mitteilung, z. B. „Arbeit: um 7:50 los. Heute 44 statt 30 min – A3 Stau“. Sie ersetzt den Abfahrtszeit-Tipp dieses Tages. Bei freier Fahrt bleibt die App still. Ein Tipp auf die Mitteilung öffnet die Routenübersicht.

iOS bestimmt selbst, wann die App im Hintergrund laufen darf. Kommt sie nicht rechtzeitig zum Zug, bleibt der normale Abfahrtszeit-Tipp. Zusätzlich prüft die App beim Öffnen, ob in den nächsten 90 Minuten eine Routinefahrt ansteht.

Das Widget **Nächste Abfahrt** (Sperr- und Homescreen) zeigt das letzte Ergebnis bis 30 Minuten nach der üblichen Abfahrt. Per Siri fragst du jederzeit: „Wie komme ich zur Arbeit mit JourneyPulse“ oder „… nach Hause …“ – die Antwort gilt ab deinem aktuellen Standort und startet keine Navigation. Ein- und ausschalten: Einstellungen → Navigation & Ansagen → „Live-Lage vor Abfahrt prüfen“.

**Frosthinweis (Beta):** Droht zur Abfahrtszeit Frost oder Reif, meldet sich der Abfahrtscoach auch bei freier Strecke: „Scheiben kratzen, ca. 5 min früher los“. Zum Abrufen der Wetterdaten wird der ungefähre Standort, auf etwa 1 km gerundet, an Open-Meteo übermittelt. Abschaltbar unter Einstellungen → Navigation → „Frosthinweis (Scheiben kratzen)“.

## Termin-Erinnerungen aus dem Kalender

JourneyPulse erinnert dich auf Wunsch rechtzeitig an die Abfahrt zu Terminen aus deinem Kalender und gibt die Route gleich vor (Einstellungen → Navigation & Ansagen → „Termin-Erinnerungen aus dem Kalender“).

- **Welche Termine:** alle Termine mit Ortsangabe in den nächsten 48 Stunden, aus allen Kalendern auf dem Gerät. Übersprungen werden ganztägige und abgesagte Termine, Einladungen, die du abgelehnt hast, sowie reine Online-Termine (Teams, Zoom, Webex, Links, Einwahlnummern). Liegt der Terminort weniger als etwa 800 m von dir entfernt, gibt es keine Erinnerung.
- **Fahrzeit:** vom zuletzt bekannten Standort mit der Verkehrsprognose von Apple Karten für die voraussichtliche Abfahrtszeit. Antwortet Apple Karten nicht, schätzt die App aus der Luftlinie. Auf die Fahrzeit kommt ein wählbarer **Zeitpuffer** (kein Puffer, 5, 10, 15 oder 30 Minuten; voreingestellt 10) für Parkplatzsuche oder Fußweg.
- **Erinnerung:** kommt mit wählbarem **Vorlauf** (5 bis 60 Minuten; voreingestellt 15) vor der berechneten Abfahrt und nennt Termin, Fahrzeit und Abfahrtszeit. Ist der Vorlauf beim Planen schon vorbei, die Abfahrt aber noch nicht, kommt sie sofort. Jede Erinnerung kommt pro Termin nur einmal.
- **Route:** Ein Tipp auf die Mitteilung öffnet die Routenübersicht zum Terminort.
- **Fokus:** Die Erinnerung kommt als zeitkritische Mitteilung („Time Sensitive“) und erreicht dich deshalb auch bei aktivem Fokus wie „Fahren“ oder „Nicht stören“ – sofern Mitteilungen für JourneyPulse erlaubt sind und zeitkritische Mitteilungen in den iOS-Einstellungen nicht abgeschaltet wurden.
- **Aktualisierung:** Die App plant neu beim Start, beim Zurückkehren in die App, wenn sich der Kalender ändert, nach jeder Fahrt und gelegentlich im Hintergrund. So passen Startort und Verkehr möglichst zum Zeitpunkt der Abfahrt.
- Die Einstellung listet die **geplanten Abfahrten** auf. Fehlt der Kalenderzugriff oder sind Mitteilungen ausgeschaltet, zeigt sie einen Hinweis mit Weg in die Systemeinstellungen.

Der Kalenderzugriff ist optional. Du erteilst ihn im Intro oder beim Einschalten der Funktion. JourneyPulse braucht dafür vollen Zugriff, weil iOS das Lesen von Terminen nur so erlaubt; die App schreibt nichts in deinen Kalender.

## Sprachansagen und Abbiegehinweise

- Die Anweisung oben wird fortlaufend anhand deiner Position aktualisiert. Wie lange sie eingeblendet bleibt, stellst du unter „Anweisung oben halten“ ein.
- Ansagen kommen geschwindigkeitsabhängig: Bei höherem Tempo früher, in der Stadt kurz vor dem Manöver. Auf der Autobahn gibt es zusätzliche Hinweise in größerem Abstand (z. B. 2,5 km und 1 km vorher).
- Enge Folge-Manöver werden zusammengefasst („jetzt rechts abbiegen, direkt danach links abbiegen“).
- In der Stadt nennt die App Orientierungspunkte, z. B. „an der Ampel links abbiegen“.
- **Kreisverkehre:** Die Ansage nennt Ausfahrt und Richtung („an der zweiten Ausfahrt den Kreisverkehr verlassen Richtung …“). Das Symbol zeigt die Fahrtrichtung gegen den Uhrzeigersinn, passend zum Rechtsverkehr.
- **Ausfahrten und Autobahnkreuze** nennen Nummer, Straße und Ziel wie auf dem Schild, z. B. „Ausfahrt 102 · A 3 · Nürnberg · München“.
- **Kurvenwarnung:** Vor scharfen Kurven außerorts gibt es eine Warnung („Achtung, scharfe Kurve rechts“). Innerorts, im Kreisverkehr und bei normalen Abbiegungen bleibt sie stumm.
- **Ansagen auf das Nötigste beschränken:** Mit diesem Schalter spricht die App nur noch die Abbiegeanweisung direkt vor dem Manöver und abknickende Vorfahrten. Vorankündigungen, Kurvenwarnungen, Gefahren entlang der Route und der Hinweis auf eine Neuberechnung bleiben stumm; Banner und Anzeige ändern sich nicht. Der Schalter ist standardmäßig aus.
- Stimme, Sprachstil und Kurvenwarnungen stellst du unter **Einstellungen → Navigation & Ansagen → Sprachausgabe** ein. Die Auswahl zeigt alle auf dem iPhone installierten Stimmen und spielt beim Antippen eine Probeansage. Weitere Stimmen installierst du in der iOS-App Einstellungen unter *Bedienungshilfen → Lesen & Sprechen → Stimmen*; Siri-Stimmen stehen Apps nicht zur Verfügung. Wählst du eine englische Stimme, kommen auch die Ansagen auf Englisch – Abbiegehinweise ebenso wie Gefahren-, Tank- und Wetteransagen.
- Die Audio-Verbindung über Bluetooth und CarPlay wird warmgehalten, damit auch die erste Ansage nach längerer Stille hörbar ist. Laufende Musik wird nur kurz während einer Ansage leiser. Unter **Audioausgabe** lassen sich Ansagen fest auf den iPhone-Lautsprecher oder auf die Freisprecheinrichtung legen.

Weichst du dauerhaft von der Route ab, berechnet die App sie neu und sagt das kurz an („Route wird neu berechnet“). Der Positionspfeil bleibt dabei auf der Route, statt bei jedem ungenauen GPS-Punkt daneben zu springen – erst bei echter Abweichung zeigt die Karte wieder deine rohe Position.

## Routing: Apple Maps oder offline

Unter **Einstellungen → Navigation & Ansagen → Routing & Offline-Karten** wählst du, wer die Route berechnet:

| Wahl | Eigenschaften |
|---|---|
| **Apple** (Standard) | Mit Verkehrslage, braucht Mobilfunk. |
| **Offline** | Routet ohne Netz mit den installierten Kartendaten. Keine Verkehrslage. |
| **Hybrid** | Plant mit der Verkehrslage von Apple Maps und rechnet unterwegs offline neu. |

Offline und Hybrid brauchen die **Offline-Kartendaten** (mehrere Gigabyte). Sie werden auf der Seite [Offline-Karten](Offline-Karten) beschrieben. Solange keine Kartendaten installiert sind, läuft die Navigation weiter über Apple Maps.

Mit **„Route automatisch nach Verkehr optimieren“** wechselt die App die Route nur dann, wenn Apple eine deutlich schnellere Alternative liefert. Den Wechsel zeigt ein Banner mit der gesparten Zeit, dazu kommt eine kurze Ansage.

## Tempolimit-Anzeige

Beim Fahren zeigt die Karte das Tempolimit der aktuellen Straße als Verkehrszeichen – auch ohne Navigation und in CarPlay.

- Liegst du über Limit plus Toleranz, wird das Schild rot und ein kurzer Ton erklingt, einmal pro Überschreitung.
- Einstellungen unter Navigation & Ansagen: „Tempolimit anzeigen“, „Warnton bei Überschreitung“ und „Toleranz“ (0 bis 15 km/h, voreingestellt +5 km/h).
- **Voraussetzung:** installierte [Offline-Karten](Offline-Karten). Ohne sie wird kein Limit angezeigt.

## Karte verschieben und Folgemodus

Während der Navigation kannst du die Karte frei verschieben und zoomen. 60 Sekunden nach der letzten Geste folgt die Karte wieder deiner Position; der Standort-Knopf holt sie sofort zurück.

Tippst du auf der Live-Karte oder in der Liste „in der Nähe“ auf einen POI, öffnet sich ein Dialog zum Navigieren. Bei laufender Navigation wählst du **Als nächstes Zwischenziel** oder **Neues Ziel**; die Etappe wird sofort neu berechnet.

## Unterwegs mit dem Auto (Beta)

**Fahrprofil und Routenoptionen.** Unter Einstellungen → Navigation & Ansagen → **Fahrzeug & Routenoptionen** wählst du, womit du unterwegs bist: Pkw, Pkw mit Anhänger, Wohnmobil oder Motorrad. Wohnmobile über 3,5 t werden mit Höhe, Breite, Länge und Gewicht geroutet (Offline-Routing). Mit Anhänger plant und warnt die App mit dem Höchsttempo des Gespanns (80 oder 100 km/h). Dort legst du auch dauerhaft fest, ob Mautstraßen, Autobahnen, Fähren und Umweltzonen ohne passende Plakette gemieden werden; für eine einzelne Fahrt geht das im Optionen-Menü der Routenübersicht. Die Optionen gelten für Offline- und Apple-Routen. Seit 4.981 warnt die App mit Wohnmobil oder Anhänger zusätzlich vor **Durchfahrtsgrenzen**: Überschreitet die eingetragene Höhe, Breite oder das Gewicht die Grenze einer Unterführung, Engstelle oder Brücke vor dir, kommen Banner und Ansage (z. B. „Durchfahrtshöhe 3,0 m – dein Fahrzeug 3,2 m in 400 m“). Mit Navigation zählt nur die Route, ohne Navigation nur die Straße, auf der du fährst. Die Daten stammen aus OpenStreetMap und werden zwischengespeichert; beim Navigationsstart lädt die App die Grenzen entlang der Route vor, damit die Warnung auch im Funkloch kommt. Abschalten lässt sie sich im selben Bereich.

**Umweltzonen.** Die Routenübersicht zeigt Umweltzonen auf der Route und ob dein Auto dort fahren darf. Dafür in der [Fahrzeugakte](Fahrzeugakte#fahrzeug-eintragen) die Schadstoffklasse eintragen. Auf Wunsch fährt die Route um Zonen herum, in die du nicht darfst; während der Navigation kommt 2 km vorher eine Ansage. Die Zonen stammen aus OpenStreetMap und sind in der App enthalten.

**Parken am Ziel.** Der P-Knopf in Routenübersicht und Navigation zeigt Parkhäuser und Tiefgaragen bis 1 km ums Ziel – in 25 deutschen Städten mit freien Plätzen live (ParkAPI), sonst aus OpenStreetMap. Antippen plant die Route zum Parkhaus.

**Ankunftszeit teilen.** Der Papierflieger in der Navigation öffnet eine Nachricht wie „Bin voraussichtlich um 17:42 in …“ an deinen Favoriten-Kontakt (Einstellungen → Navigation → „Ankunftszeit teilen“). iOS verschickt Nachrichten nie ohne deine Bestätigung. Automatisch geht es per Kurzbefehl: Automation „Bei CarPlay-Verbindung“ → „Ankunftszeit“ (JourneyPulse) → „Nachricht senden“.

**Unterwegs im Ausland.** Beim Grenzübertritt sagt die App die Tempolimits und Vignette bzw. Maut des neuen Landes an. **Mehr → Unterwegs im Ausland** listet Regeln, Pflichtausrüstung, Alkoholgrenze und Lichtpflicht für 16 Länder (ohne Gewähr).

**Wo steht mein Auto?** Der gemerkte Parkplatz steht unter [Fahrten aufzeichnen](Fahrten-aufzeichnen#parkplatz-merken-beta).

## Weitere Helfer während der Fahrt

- **Stille Route / Zielvorhersage:** Bei einer Autofahrt ohne Navigation erkennt die App aus deinen bisherigen Fahrten, wohin es vermutlich geht, und lässt still eine Route ohne Ansagen mitlaufen – mit Ziel und Ankunftszeit auf der Karte. Ein Tipp startet die volle Navigation; bei Abweichung verschwindet sie wieder. Solange sie still mitläuft, gibt es keine Abbiegehinweise, und die App verbraucht nicht mehr als bei einer normalen Aufzeichnung. Abschaltbar unter „Ziel automatisch vorhersagen“.
- **Tankstopp-Vorschlag:** Reicht der Tankinhalt nicht bis zum Ziel, schlägt die App die günstigste Tankstelle entlang der Route als Zwischenziel vor – auf langen Strecken erst, wenn der Tank nur noch rund 100 km reicht. Der Vorschlag erscheint als Karte über dem Navigationsbanner und in CarPlay als Hinweis mit „Hinzufügen“ und „Ignorieren“; er verschwindet, sobald du an der Tankstelle vorbei bist. Nach dem Stopp führt die Navigation von selbst weiter zum Ziel. Der angezeigte Preis ist auf die Ankunftszeit hochgerechnet („ca.“). Die Preise stammen von Tankerkönig.
- **Wetterwarnungen:** Alle 10 Minuten prüft die App die amtlichen Warnungen des Deutschen Wetterdienstes entlang der Route – für die Zeit, zu der du dort ankommst – und meldet eine neue Warnung einmal: als Banner oben, das sich nach einigen Sekunden von selbst ausblendet, und als Ansage.
- **Tunnel:** Fällt das GPS aus, rechnet die Navigation mit dem Tempo aus [OBD](OBD) entlang der Route weiter (ohne OBD mit dem letzten GPS-Tempo, höchstens 2 km). Ein orangefarbener Pfeil zeigt die geschätzte Position. Im Stand setzt die Schätzung nicht ein, und bei langsamer Fahrt (unter etwa 20 km/h) wartet sie 8 statt 3 Sekunden auf den nächsten Standort.
- **Gefahren auf der Route:** Erkennt die App Stau, Sperrung oder Baustelle auf deiner Route, zeigt sie einen Hinweis und prüft eine Umfahrung. Mehr dazu unter [Warnungen](Warnungen).

## Weitere Funktionen

**Spurempfehlung und Wegweiser.** Vor Kreuzungen und Autobahnausfahrten zeigt das Banner die Fahrspuren und hebt die richtigen hervor – auf der Autobahn ab 1,5 km, sonst ab 500 m. Auch in CarPlay: als Spurleiste unten auf der Karte und im Kombiinstrument, wo das Fahrzeug es unterstützt. Braucht installierte [Offline-Karten](Offline-Karten) und funktioniert mit Apple- und Offline-Routen.

**Persönliches Routing (Ankunftszeit aus deinen Fahrten).** Die App legt deine aufgezeichneten Fahrten auf das Straßennetz und merkt sich, wie schnell du einzelne Abschnitte wirklich fährst – getrennt nach Richtung und Tageszeit. Daraus entsteht eine Ankunftszeit, die auf deinen Fahrten beruht statt auf Tempolimits; die Empfehlung heißt dann „Empfohlen — nach deinen Fahrten“.
> - Einschalten: Einstellungen → Navigation & Ansagen → „Aus meinen Fahrten lernen“.
> - Gelernt wird nach Fahrtende im Hintergrund, nicht während einer Navigation. Alles bleibt auf deinem Gerät.
> - Zwei Sicherungen: Unter 30 beobachteten Durchfahrten passiert nichts, und die Korrektur ist auf 35 Prozent begrenzt.
> - Braucht installierte [Offline-Karten](Offline-Karten).
> - Der Lernstand lässt sich zurücksetzen oder neu aufbauen; deine aufgezeichneten Fahrten bleiben dabei erhalten.

**Positionspfeil auf der Route und Offline-Routing.** Der Pfeil rastet auf der Route ein, und die Navigation funktioniert auch komplett offline (siehe [Offline-Karten](Offline-Karten)).

## Probleme?

- **Keine Sprachansage:** Navigationsaudio in den Einstellungen prüfen, Stimme testen und bei CarPlay/Bluetooth die aktive Audioausgabe kontrollieren.
- **Kein Tempolimit, keine Spurhinweise:** Sind die Offline-Karten installiert?
- Weitere Hinweise: [FAQ](FAQ) und [Bekannte Einschränkungen](Bekannte-Einschränkungen).
