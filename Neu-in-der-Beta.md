# Neu in der Beta

🇬🇧 [English version](New-in-the-Beta)

Diese Seite listet, was sich gegenüber der App-Store-Version 4.981 geändert hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.981 (Build 12) |
| **Letzte veröffentlichte Beta (TestFlight)** | 4.982 (Build 6) |
| **Beta mitmachen** | [TestFlight-Einladung](https://testflight.apple.com/join/vkbSn8rx) – Link auf dem iPhone öffnen, die App TestFlight installiert die Beta |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht ausgiebig im Fahrzeug erprobt. Sie können sich bis zur Veröffentlichung ändern.

## Beta in TestFlight: 4.982 (Build 6)

- **Schilder in CarPlay:** Während der Navigation sind sie kleiner und stehen enger, damit mehr Platz für die Ankunftszeit bleibt.
- **Kamera bei Wärme:** Ist das iPhone warm oder der Stromsparmodus an, wertet sie seltener aus. Bei kritischer Temperatur schaltet sie sich ab.
- **V2X-Empfänger ohne Verbindung:** Die App sucht seltener und verbraucht dabei weniger Strom.
- **Bluetooth:** Die Berechtigungsübersicht in den Einstellungen zeigt jetzt auch diese Freigabe, die OBD-Adapter und V2X-Empfänger brauchen.
- **Warnungen aus Fahrzeugmeldungen:** Der [V2X-Empfänger](V2X-Empfaenger) warnt jetzt auch vor Stauende, stehenden Fahrzeugen und Einsatzfahrzeugen mit Blaulicht. Noch ohne echte Meldungen geprüft.
- **Schilder ansagen:** „Stopp“, „Überholverbot“ und bei Vorfahrt gewähren „Aufpassen“ werden angesagt, wenn die Ansage der Kameraschilder eingeschaltet ist.
- **Tempolimits besser erkennen:** Die Kamera liefert 1080p und die App wertet vier Bilder pro Sekunde aus. Das kostet mehr Akku und Wärme.

- **Kamera im Stand:** Sie pausiert jetzt auch dann, wenn das GPS kein Tempo liefert.
- **Links beim V2X-Empfänger:** In den Einstellungen führen zwei Links zur Anleitung im Wiki und zur Flash-Seite.

## 4.982 (Build 5)

- **Schilder in CarPlay:** Erkannte Verkehrszeichen stehen neben dem Tempolimit.
- **Hochkant:** Die Erkennung arbeitet auch mit hochkant gehaltenem iPhone, bestätigt Schilder schneller und stellt auf die Ferne scharf.
- **V2X-Empfänger:** Er wird nur noch im Auto gesucht.
- **Mitschnitt:** Die empfangenen Funkdaten lassen sich aufzeichnen und teilen.

## 4.982 (Build 4)

- **V2X-Empfänger (Beta, 4.982 Build 4):** Der Empfänger hat keine eigene Karte mehr. In den Einstellungen siehst du nur noch Verbindung, Stationen und Frames. Gefahrenmeldungen, die er per ITS-G5 aufschnappt (Unfall, Hindernis, Stau, Baustelle, Panne), erscheinen als Warnung im Banner und in der Ansage, wie die anderen Quellen auch. Am Gerät noch nicht geprüft.

## 4.982 (Build 3)

- **Offline-Karten für USA und Thailand (4.982 Build 3):** Beide Regionen stehen in den Offline-Karten-Einstellungen zum Download bereit, die USA mit rund 19 GB, Thailand mit rund 1 GB. Geräte mit Region USA oder Thailand bekommen beim ersten Start die passende Karte vorgeschlagen. Auf dem Gerät sind beide Sätze noch nicht erprobt.

- **Besseres Modell (4.982 Build 2):** Das Erkennungsmodell ist weitertrainiert und findet kleine, ferne Schilder etwas zuverlässiger.
- **Statusleiste (4.982 Build 2):** Ist die Verkehrszeichenerkennung eingeschaltet, zeigt die Statusleiste statt der GPS-Genauigkeit ein Schilder-Symbol. Grün heißt: läuft. Orange: startet. Grau: pausiert. Rot: gestört.
- **Verkehrszeichenerkennung (Beta, 4.981 Build 13):** Du findest sie in den Einstellungen unter „Beta“. Das iPhone wertet das Bild der Rückkamera selbst aus und zeigt erkannte Schilder im Live-Tab. Du wählst, welche Gruppen erscheinen: Tempolimits, Verbot, Warnung, Vorfahrt und Fahrtrichtung. Ist keine Gruppe gewählt, bleibt die Kamera aus.
- **Tempolimit von der Kamera (4.981 Build 13):** Ein erkanntes Tempolimit steht als Schild neben dem Limit aus der Karte, auf Wunsch mit Ansage. Es verschwindet nach einem Ende-Schild oder spätestens nach fünf Minuten.
- **Kleine, ferne Schilder (4.982 Build 1):** Das Erkennungsmodell ist neu trainiert. Jedes zweite Bild zeigt ihm nur die Bildmitte im oberen Bereich, dort sind ferne Schilder größer. Gerechnet wird nicht öfter als vorher. Der Haken: Schilder, die sehr groß im Bild stehen, erkennt die App jetzt schlechter.
- **Akku (4.981 Build 13):** Im Live-Tab wertet die App nur zwei Bilder pro Sekunde aus, pausiert die Kamera im Stand und drosselt bei Wärme und im Stromsparmodus. Auf dem Parkplatz schaltet die Ortung jetzt auch dann nach etwa fünf Minuten in den Parkmodus, wenn das GPS im Hintergrund kein Tempo liefert. Bisher konnte das fast 40 Minuten dauern.

Noch klappt nicht alles. Vorfahrtschilder erkennt die Beta am zuverlässigsten, andere übersieht sie öfter. In der Testansicht siehst du das Kamerabild mit allem, was erkannt wird, auch Personen und Fahrzeuge.

Was in 4.981 neu war, steht in den Versionshinweisen im App Store.
