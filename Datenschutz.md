# Datenschutz

🇬🇧 [English version](Privacy)

Kurzfassung für Anwender: **Deine Fahrten, Orte und Bewegungsdaten liegen lokal auf deinem Gerät.** JourneyPulse hat kein Nutzerkonto und gibt keine Tracking-, Standort- oder Bewegungsdaten an Dritte weiter.



Die verbindliche Erklärung steht in der [Datenschutzerklärung](https://uheine.github.io/journeypulse-legal/datenschutz.html). Du erreichst sie auch in der App unter *Einstellungen → App → Anleitung & Info → Über JourneyPulse → Datenschutz*. Diese Seite fasst nur zusammen.

## Was liegt wo?

| Daten | Ort |
|---|---|
| Fahrten, Streckenpunkte, Halte | Lokale Datenbank (SQLite) auf dem iPhone |
| Gespeicherte und automatisch erkannte Orte | Lokal auf dem iPhone |
| Gelernte Fahrzeiten („Persönliches Routing“) | Lokal; keine Bewegungsspur verlässt das Gerät |
| Fahrtenbuch, Tankungen, Arbeitszeiten, OBD-Daten | Lokal auf dem iPhone |
| Fahrzeugakte: Dokumente, Ausgaben, Wartung, Reifen, Mängel | Lokal auf dem iPhone; Texterkennung und Apple Intelligence laufen auf dem Gerät |
| Gemerkter Parkplatz, Unfallberichte | Lokal auf dem iPhone |
| Einstellungen | Lokal auf dem iPhone |
| Backup und Export | Nur, wenn du sie bewusst startest |
| iCloud-Sicherung (alle Daten, in deinem iCloud Drive) | Nur, wenn du sicherst |
| Feedback und Meldungen | Per E-Mail an den Entwickler, nur wenn du sie selbst absendest. Die Feedback-Mail enthält iOS-Version und Gerätemodell. |
| Debug-Protokoll | Lokal; an den Entwickler nur, wenn du es selbst per E-Mail sendest. Es kann Koordinaten und Ortsnamen enthalten. Der Entwickler bewahrt es auf, bis der gemeldete Fehler behoben ist. |

Die Kamera dient nur dazu, Tankbelege und Dokumente der Fahrzeugakte zu scannen und auf dem Gerät auszulesen sowie Parkplatz- und Unfallfotos aufzunehmen. Die Sprachfunktion verarbeitet deine Ansage nur während des Sprachstarts. Kontakte werden nur für Namensziele und den Favoriten-Kontakt für „Ankunftszeit teilen“ herangezogen; die Nachricht verschickt iOS erst nach deiner Bestätigung, Kalendertermine nur für Termin-Erinnerungen und nur auf dem Gerät.

## Externe Dienste

Für einige Funktionen fragt die App externe Dienste ab. Dabei werden Kartenausschnitte bzw. Koordinaten der Umgebung übermittelt, die für die Anfrage nötig sind:

| Funktion | Dienst |
|---|---|
| Routen und Kartenansicht | Apple Karten (MapKit) |
| Fahrzeit für Termin-Erinnerungen (optional) | Apple Karten (MapKit), nur Start- und Zielkoordinate bzw. der Ortstext des Termins – nie Titel oder andere Termindaten |
| Gefahrenstellen und Orte in der Nähe aus OpenStreetMap-Daten | Overpass-API (OpenStreetMap): overpass-api.de sowie die Spiegelserver kumi.systems und private.coffee |
| Verkehrsmeldungen Autobahn | Autobahn GmbH des Bundes (offene Daten) |
| Baustellen und Ereignisse | Mobilithek (DATEX II) |
| Unfallhäufungen | Unfallatlas (ArcGIS) |
| Wetterwarnungen auf der Route | Deutscher Wetterdienst |
| Frosthinweis im Abfahrtscoach (Beta) | Open-Meteo, mit einer auf etwa 1 km gerundeten Koordinate |
| Freie Plätze in Parkhäusern am Ziel (Beta) | ParkAPI (ParkenDD), nur wenn du den P-Knopf antippst; abgefragt werden die Parkhäuser der Stadt, nicht dein Standort. Parkhäuser ohne Live-Daten kommen über die Overpass-API |
| Rückrufe (Beta) | Rückrufdatenbank des Kraftfahrt-Bundesamts, nur wenn du sie öffnest; sie öffnet sich im Browser, die FIN kopiert die App nur in die Zwischenablage |
| Live-Verkehr (optional) | HERE Traffic, nur mit deinem [eigenen Schlüssel](Optionale-Dienste) |
| Spritpreise und Tankstellen (optional) | Tankerkönig, nur mit deinem [eigenen Schlüssel](Optionale-Dienste) |
| Ladesäulen, auch im Ausland (optional) | Open Charge Map, nur mit deinem [eigenen Schlüssel](Optionale-Dienste); übermittelt wird der Kartenausschnitt |
| Offline-Kartendaten | Download von der in den Einstellungen eingetragenen Adresse (voreingestellt: öffentliches Hugging-Face-Dataset) |
| Websuche zu einem OBD-Fehlercode | Google, nur wenn du die Suche antippst; übermittelt werden Fehlercode und Fahrzeugbezeichnung, die Suche öffnet sich im Browser |
| Spende außerhalb des App Stores | SumUp, nur wenn du im Wiki oder auf der Webseite einen Spendenlink öffnest; die App selbst ruft SumUp nicht auf |

Google, ParkAPI und die KBA-Datenbank nutzt die App nur auf dein Antippen; Open-Meteo entfällt mit dem Frosthinweis. Jede andere dieser Quellen lässt sich unter *Einstellungen → Warnungen* bzw. durch Verzicht auf Schlüssel und Download abschalten. Mit installierten Offline-Kartendaten berechnet die App Routen, Tempolimit und Spurempfehlung auf dem Gerät.



## Was du selbst steuerst

- **Berechtigungen** kannst du jederzeit in iOS entziehen. Siehe [Erste Schritte](Erste-Schritte).
- **Persönliches Routing:** „Gelerntes löschen“ entfernt die gelernten Zeiten; die aufgezeichneten Fahrten bleiben erhalten.
- **Export:** Fahrten, Orte und alle Daten lassen sich als Datei sichern (siehe [Einstellungen](Einstellungen)).
- **MCP-Schnittstelle (Beta):** Nur aktivieren, wenn du sie brauchst. Sie ist im lokalen Netzwerk erreichbar und beantwortet Anfragen nur mit dem Zugriffstoken, das im Schlüsselbund liegt. Gib das Token nicht weiter; unter *Einstellungen* kannst du es erneuern.

## Hinweis zu Blitzer-Warnungen

Bitte nutze Warnungen vor Geschwindigkeitskontrollen nur, wo es rechtlich zulässig ist. Du bist selbst dafür verantwortlich.
