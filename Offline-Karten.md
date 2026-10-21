# Offline-Karten

🇬🇧 [English version](Offline-Maps)

JourneyPulse kann Routen **ohne Mobilfunk** berechnen. Dafür lädst du einmalig einen Kartendatensatz (einen sogenannten **Kachelsatz**) auf dein iPhone. Dieselben Offline-Daten nutzen auch das Tempolimit-Schild, die Spurempfehlung und der Streckenabgleich.

## Was du dafür brauchst

- Freier Speicher: Der Deutschland-Satz belegt **rund 4,6 GB**. Die App zeigt den freien Speicher an und warnt, wenn er knapp wird (unter 6 GB).
- Eine stabile WLAN-Verbindung für den Download.
- Platz im Gerätespeicher, nicht in iCloud: Der Kachelsatz wird nicht ins Backup aufgenommen.

## Kartendaten laden

Du findest alles unter **Einstellungen → Navigation & Ansagen → Routing & Offline-Karten**.

1. Die Download-Adresse für den öffentlich bereitgestellten **Deutschland-Kachelsatz** ist bereits eingetragen. Tippe auf **Von URL laden**.
2. Ein Balken zeigt Fortschritt, Prozentwert und Datenmenge. Du kannst jederzeit **Abbrechen**; abgebrochene Downloads geben ihren Platz wieder frei.
3. Danach wird der Satz installiert. Bei mehreren Gigabyte dauert das einen Moment.

**Wichtig:** Der Download läuft **nur im Vordergrund**. Wechselst du die App, bricht er ab. Lass die App geöffnet und das Display an.

### Alternative: Archiv aus Dateien importieren
Mit **Archiv aus Dateien importieren** wählst du ein Tar-Archiv (erzeugt mit `valhalla_build_extract`). Die Datei wird dabei in den App-Speicher **verschoben** und ist danach am Ursprungsort nicht mehr vorhanden. Das ist vor allem für eigene Kartenextrakte gedacht.

### Status und Verwalten
Die Seite zeigt Region, Größe, Datenstand und Installationszeitpunkt. **Kachelsatz löschen** entfernt die Daten nach Rückfrage; danach musst du sie neu beschaffen.

## Regionen

Derzeit gibt es **einen** Kachelsatz für ganz Deutschland.

**In Arbeit (ab 4.95):** Offline-Karten für **DACH** (Deutschland, Österreich, Schweiz) und **Tunesien**. Jede Region wird einzeln geladen und gelöscht, die App wählt den passenden Satz nach Standort und Ziel. Siehe [Neu in der Beta](Neu-in-der-Beta).

Die Kartendaten stammen aus OpenStreetMap (Lizenz ODbL) und werden mit dem Routing-System Valhalla berechnet. Sie haben einen **Datenstand**, der nicht automatisch aktualisiert wird.

## Routing-Engine wählen

Am selben Ort wählst du, womit JourneyPulse Routen berechnet:

| Auswahl | Verhalten |
|---|---|
| **Apple Maps** | Mit Verkehrslage, braucht Mobilfunk. Fahrradrouten laufen über das Fußgängerprofil. |
| **Offline** | Routet ohne Netz gegen die installierten Kacheln, mit eigenem Fahrradprofil. Keine Verkehrslage. |
| **Hybrid** | Plant mit der Verkehrslage von Apple Maps und rechnet unterwegs offline neu. Braucht Kacheln, hängt aber im Funkloch nicht fest. |

Ohne installierten Kachelsatz läuft die Navigation **immer über Apple Maps weiter**, auch wenn du „Offline“ oder „Hybrid“ gewählt hast. Die App weist an dieser Stelle darauf hin.

## Was noch von den Offline-Daten abhängt

- **Tempolimit:** Zeigt beim Fahren das Limit der aktuellen Straße als Schild, auch in CarPlay. Über Limit plus Toleranz (voreingestellt +5 km/h) wird das Schild rot.
- **Spurempfehlung:** Vor Kreuzungen und Ausfahrten werden die Fahrspuren angezeigt.
- **Persönliches Routing:** Die Ankunftszeit lernt aus deinen eigenen Fahrten, getrennt nach Richtung und Tageszeit.

Details zu Navigation und Ansagen: [Navigation](Navigation). Wenn etwas nicht klappt: [FAQ](FAQ) und [Bekannte Einschränkungen](Bekannte-Einschränkungen).
