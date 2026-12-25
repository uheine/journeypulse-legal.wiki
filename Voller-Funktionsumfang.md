# Alles nutzen: was JourneyPulse braucht

🇬🇧 [English version](Full-Features)

Fahrten aufzeichnen und navigieren kannst du mit dem iPhone allein. Manche Funktionen brauchen zusätzlich eine Freigabe, einen Download, ein Gerät oder ein eigenes Konto. Hier steht alles an einer Stelle.

## Grundlage

| Du brauchst | Wofür |
|---|---|
| iPhone mit **iOS 26** oder neuer | die App überhaupt |
| Standort **„Immer“** und **„Genau“** | Aufzeichnung und Navigation im Hintergrund |
| Bewegung & Fitness | Gehen oder Fahren unterscheiden, Akku schonen |
| Mitteilungen | Warnungen und Erinnerungen |
| Internet | Kartenbild, Verkehrs- und Gefahrendaten, Wetter |
| Strom im Auto (empfohlen) | lange Fahrten; die OBD-Verbindung wird nur am Strom automatisch versucht |

Alle Berechtigungen im Einzelnen stehen unter [Erste Schritte](Erste-Schritte#berechtigungen).

## Kostenlos dazuladen

| Was | Wofür | Wo |
|---|---|---|
| [Offline-Karten](Offline-Karten) | Routen ohne Netz, Tempolimit und Spurempfehlung. Speicherbedarf: DACH rund 6,6 GB, USA 19 GB, Thailand 1 GB, Tunesien 170 MB | in den Offline-Karten-Einstellungen |
| Ladesäulenregister | Ladesäulen in Deutschland | **Einstellungen → E-Auto & Laden** |

## Apple-Geräte und -Dienste

| Was | Wofür |
|---|---|
| Fahrzeug mit [CarPlay](CarPlay) | Karte, Manöver und Warnungen auf dem Display im Auto |
| iPhone mit **Apple Intelligence** (eingeschaltet) | KI-Zusammenfassung von Fahrten, Einrichtung in eigenen Worten, besseres Auslesen von Belegen und Dokumenten. Ohne sie arbeitet die App mit Stichwörtern und Texterkennung. |
| iCloud Drive | [Sicherung und Wiederherstellung](Einstellungen) aller Daten |

## Zusatzgeräte (optional)

| Gerät | Wofür | Worauf achten |
|---|---|---|
| [OBD-Adapter](OBD) (Beta) | Fahrzeugdaten, Verbrauch, Fehlercodes | **Bluetooth LE**, kein WLAN und kein klassisches Bluetooth. Erprobt: Vgate AD10. [Mehr](Hardware-Empfehlungen#obd-adapter) |
| [iBeacons](Hardware-Empfehlungen#ibeacons) | Fahrtbeginn, Fahrtende und Ankunft schneller erkennen | je einer für Auto und Zuhause, UUID einstellbar, Major 5, Minor 6 |
| [V2X-Empfänger](V2X-Empfaenger) (Beta) | Warnungen aus Funkmeldungen von Fahrzeugen und Anlagen | ESP32-C5-Board mit 5-GHz-Antenne, USB-Strom im Auto, Firmware von der [Flash-Seite](https://uheine.github.io/journeypulse-legal/v2x-flasher/) |
| Handyhalter | Verkehrszeichenerkennung (Beta) | die Rückkamera muss freie Sicht auf die Straße haben, dazu die Kamera-Freigabe |

## Eigene Schlüssel (optional)

| Dienst | Wofür | Kosten |
|---|---|---|
| Tankerkönig | Spritpreise in Deutschland, Tankstopp-Vorschläge | kostenlos |
| Open Charge Map | zusätzliche Ladesäulen, auch im Ausland | kostenlos |
| HERE Traffic | zusätzliche Live-Verkehrsmeldungen | Freimenge, Zahlungsdaten nötig |

Anleitung: [Optionale Dienste](Optionale-Dienste).

## Nur in der Beta

Die Verkehrszeichenerkennung und der V2X-Empfänger sind noch nicht in der App-Store-Version 4.981. Du bekommst sie über die [TestFlight-Einladung](https://testflight.apple.com/join/vkbSn8rx). Den aktuellen Stand zeigt [Neu in der Beta](Neu-in-der-Beta).
