# Offline-Karten

🇬🇧 [English version](Offline-Maps)

JourneyPulse kann Routen **ohne Mobilfunk** berechnen. Dafür lädst du einmalig einen Kartendatensatz (einen sogenannten **Kachelsatz**) auf dein iPhone. Dieselben Offline-Daten nutzen auch das Tempolimit-Schild, die Spurempfehlung und der Streckenabgleich.

## Was du dafür brauchst

- Freier Speicher: **DACH** belegt rund **6,6 GB**, **USA** rund **19 GB**, **Thailand** rund **1 GB**, **Tunesien** rund **170 MB**. Die App zeigt den freien Speicher an.
- Eine stabile WLAN-Verbindung für den Download.
- Platz im Gerätespeicher, nicht in iCloud: Kachelsätze werden nicht ins Backup aufgenommen.

## Regionen

Ab 4.95 (Build 1) gibt es einen Kachelsatz **je Region**:

| Region | Umfang | Größe |
|---|---|---|
| **DACH** | Deutschland, Österreich, Schweiz als **ein** Satz, damit Routen über die Grenze funktionieren | ca. 6,6 GB |
| **Tunesien** | ganzes Land | ca. 170 MB |
| **USA** | alle 50 Staaten und Washington D.C. als **ein** Satz (ab 4.982 Build 3, am Gerät noch nicht erprobt) | ca. 19 GB |
| **Thailand** | ganzes Land, Linksverkehr (ab 4.982 Build 3, am Gerät noch nicht erprobt) | ca. 1 GB |

Die App wählt den passenden Satz **automatisch** nach Standort und Ziel. Liegen Start und Ziel in keinem installierten Gebiet oder in zwei verschiedenen, läuft die Route über Apple Maps.

## Kartendaten laden

Du findest alles unter **Einstellungen → Navigation & Ansagen → Routing & Offline-Karten**.

1. Jede Region hat einen eigenen Knopf **Laden**. Die Download-Adresse ist hinterlegt, du musst nichts eintragen.
2. Ein Balken zeigt Fortschritt, Prozentwert und Datenmenge. Du kannst jederzeit **Abbrechen**; abgebrochene Downloads geben ihren Platz wieder frei.
3. Danach wird der Satz installiert. Bei mehreren Gigabyte dauert das einen Moment.

Es läuft immer **nur ein Download gleichzeitig**; die zweite Region lädst du danach.

Der Download läuft **auch weiter, wenn du die App wechselst oder das iPhone sperrst**. Ohne passendes Netz wartet er, bis wieder eines da ist. Über Mobilfunk lädt er nur, wenn du **Auch über Mobilfunk laden** einschaltest. Auf dem Gerät ist das noch nicht erprobt, siehe [Bekannte Einschränkungen](Bekannte-Einschränkungen).

### Umstieg vom Deutschland-Satz
Wer vor 4.95 den Deutschland-Satz geladen hat, behält ihn: Er erscheint unter **DACH** mit dem Namen „Deutschland“. Mit **Aktualisieren** ersetzt du ihn durch den vollständigen DACH-Satz.

### Status und Verwalten
Jede Region zeigt Größe, Datenstand und Installationszeitpunkt. **Aktualisieren** lädt den Satz neu, **Löschen** entfernt ihn nach Rückfrage.

### Eigenes Archiv
Unter **Eigenes Archiv** wählst du zuerst die Zielregion. Dann kannst du ein Tar-Archiv (erzeugt mit `valhalla_build_extract`) **aus Dateien importieren** oder **von einer URL laden**. Beim Import wird die Datei in den App-Speicher **verschoben** und ist danach am Ursprungsort nicht mehr vorhanden.

Die Kartendaten stammen aus OpenStreetMap (Lizenz ODbL) und werden mit dem Routing-System Valhalla berechnet. Sie haben einen **Datenstand**, der nicht automatisch aktualisiert wird.

## Routing-Engine wählen

Am selben Ort wählst du, womit JourneyPulse Routen berechnet:

| Auswahl | Verhalten |
|---|---|
| **Apple Maps** | Mit Verkehrslage, braucht Mobilfunk. Fahrradrouten laufen über das Fußgängerprofil. |
| **Offline** | Routet ohne Netz gegen die installierten Kacheln, mit eigenem Fahrradprofil. Keine Verkehrslage. |
| **Hybrid** | Plant mit der Verkehrslage von Apple Maps und rechnet unterwegs offline neu. Braucht Kacheln, hängt aber im Funkloch nicht fest. |

Ohne passenden Kachelsatz läuft die Navigation **immer über Apple Maps weiter**, auch wenn du „Offline“ oder „Hybrid“ gewählt hast. Die App weist an dieser Stelle darauf hin.

## Was noch von den Offline-Daten abhängt

- **Tempolimit:** Zeigt beim Fahren das Limit der aktuellen Straße als Schild, auch in CarPlay. Über Limit plus Toleranz (voreingestellt +5 km/h) wird das Schild rot.
- **Spurempfehlung:** Vor Kreuzungen und Ausfahrten werden die Fahrspuren angezeigt.
- **Persönliches Routing:** Die Ankunftszeit lernt aus deinen eigenen Fahrten, getrennt nach Richtung und Tageszeit.

Details zu Navigation und Ansagen: [Navigation](Navigation). Wenn etwas nicht klappt: [FAQ](FAQ) und [Bekannte Einschränkungen](Bekannte-Einschränkungen).
