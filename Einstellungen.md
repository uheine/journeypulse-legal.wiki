# Einstellungen

🇬🇧 [English version](Settings)

Der Tab **Einstellungen** gliedert sich in acht Gruppen. Jeder Bereich lässt sich aufklappen; es ist immer nur einer gleichzeitig offen.

## Hilfe und Einrichtung

Ganz oben stehen drei Helfer:

- **Assistent fragen:** Beschreibe ein Problem in eigenen Worten, zum Beispiel „Mein Akku geht schnell leer“. Der Assistent nennt die passenden Schritte und öffnet direkt die Einstellung, auch wenn sie sonst ausgeblendet ist.
- **Einrichtung starten:** Wenige Fragen führen zu einem Vorschlag für deine Einstellungen. Mit Apple Intelligence kannst du deine Nutzung auch frei beschreiben und die Fragen vorausfüllen lassen. Übernommen wird nur, was du bestätigst.
- **Einfache Einstellungen:** Blendet technische Bereiche aus der Liste und der Suche aus: Tracking-Profile & Energie, Persönliches Routing, Auto-POI Wartung, OBD-Adapter, MCP-Schnittstelle sowie Wartung & Diagnose. Die Werte bleiben wirksam. Bei Neuinstallationen ist der Schalter an.

## Aufzeichnung und Energie

- **Tracking-Profile & Energie:** Hintergrundprofil, Bewegungserkennung, automatische Genauigkeit, Empfindlichkeit. Details: [Energie und Akku](Energie-und-Akku).
- **Automatik zu Hause:** Die Fahrt startet beim Verlassen des „Zuhause“-Bereichs und endet nach einer einstellbaren Standzeit nach der Rückkehr. Du stellst Radius und Standzeit ein. Der Radius sollte zwischen 100 m und 500 m liegen: Darunter wird der Bereich durch GPS-Rauschen unruhig, darüber startet die Fahrt zu spät. Dafür brauchst du einen Ort mit der Kategorie „Zuhause“ und die Standortfreigabe „Immer“.
- **Arbeitszeit:** optionale Erfassung mit Nachfrage bei Ankunft oder Verlassen, Standardradius und Aufenthaltsdauer. Kommt die Nachfrage als Mitteilung, kannst du sie lange drücken und direkt starten bzw. beenden, die Ankunfts- bzw. Abfahrtszeit übernehmen oder ignorieren.

In der Automatik gibt es optionale **Beacons** (Fahrzeug und Zuhause), die Fahrtstart und -ende schneller erkennen. Sie brauchen Bluetooth und „Immer“-Standort. Details: [Orte und POIs](Orte-und-POIs#beacon-erkennung).

## Anzeige und Karte

- **Karte:** Norden oben, Verkehrsanzeige, Kartenstil (Straßen, Hybrid, Satellit), 3D-Ansicht, Haptik.
- **Effekte:** Animationen, unter anderem eine Warn-Animation, die nur während einer aktiven Gefahrenwarnung erscheint.
- **Display im Tracking:** Bildschirm während einer Fahrt wach halten.
- **Live-Activity & Dynamic Island:** siehe [Energie und Akku](Energie-und-Akku).

## Navigation und Ansagen

- **Navigation:** Standard-Navigations-App wählen, Dauer der Anweisung oben, automatische Routenoptimierung nach Verkehr, Zielvorhersage, Abfahrtszeit-Tipps, Abfahrtscoach (Live-Lage vor Abfahrt), Frosthinweis (Beta), Ankunftszeit teilen mit Favoriten-Kontakt (Beta), Termin-Erinnerungen aus dem Kalender (Vorlauf, Zeitpuffer, geplante Abfahrten), Wetterwarnungen auf der Route, Tempolimit (Anzeige, Warnton, Toleranz). Details: [Navigation](Navigation).
- **Fahrzeug & Routenoptionen (Beta):** Fahrprofil (Pkw, Anhänger, Wohnmobil, Motorrad) mit Maßen, Gewicht und Höchsttempo; Maut, Autobahnen, Fähren und Umweltzonen dauerhaft meiden. Details: [Navigation](Navigation#unterwegs-mit-dem-auto-beta).
- **Routing & Offline-Karten:** Kartendaten laden und verwalten. Details: [Offline-Karten](Offline-Karten).
- **Persönliches Routing:** Ankunftszeit aus eigenen Fahrten lernen, neu auswerten oder das Gelernte löschen.
- **Sprachausgabe:** Stimme (alle auf dem iPhone installierten Stimmen, mit Probeansage), Ansagen auf das Nötigste beschränken, kurze Anweisungen innerorts, Ansage abknickender Vorfahrt, Kurvenwarnungen (optional nur außerorts), Audioausgabe: Automatisch, iPhone-Lautsprecher (mit eigener Lautstärke) oder Freisprecheinrichtung (mit einstellbarer Pause vor der Ansage, in der Stille läuft, damit die Verbindung offen bleibt). Der Schalter **Stummschalter beachten** (Standard: aus) sorgt dafür, dass bei stummgeschaltetem iPhone keine Ansagen und Warntöne aus dem iPhone-Lautsprecher kommen. Über CarPlay, Bluetooth oder Kopfhörer bleiben sie hörbar, und Musik wird dort wie gewohnt leiser gestellt. Im Profil iPhone-Lautsprecher wird der Ton bei aktivem Schalter nicht mehr am Auto vorbei auf den Lautsprecher gezwungen, sondern folgt der Ausgabe von iOS. Für die Freisprecheinrichtung gibt es den Schalter nicht.
- **Sprachgesteuerter Start:** Ziele per Sprache ansagen; die Erkennung auf dem Gerät lässt sich erzwingen.

## Warnungen

- **Warnungen & Töne:** Hauptschalter, Banner im Vordergrund, Banner vorlesen, System-Mitteilungen, Hinweiston, automatisches Schließen, Radius und Abkühlzeit, Blitzer (optional).
- **Datenquellen und Kategorien:** Overpass, Mobilithek, Unfallatlas, Autobahn GmbH und HERE Traffic ([optional, mit eigenem Schlüssel](Optionale-Dienste)) sowie welche Arten von Meldungen angezeigt werden. Details: [Warnungen](Warnungen).

## Orte und POIs

- **Auto-POI:** Orte automatisch erkennen, Mindestdauer und Radius, Mindestabstand, keine Auto-POIs bei schneller Fahrt.
- **Sichtbarkeit & Kategorien:** welche Orte und Kategorien auf der Karte erscheinen.
- **Auto-POI Wartung:** automatisch angelegte Orte aufräumen.

Details: [Orte und POIs](Orte-und-POIs).

## Daten und Sicherung

- **iCloud-Sicherung (ab 4.95 Build 4):** „In iCloud sichern“ legt eine Sicherung aller Daten (Fahrten mit Punkten, Orte, Fahrtenbuch, Arbeitszeiten, OBD-Daten und Fehlerprotokoll, Fahrzeugakte mit Dokumenten und Belegen, Parkplatz- und Unfallfotos, Einstellungen) in deinem iCloud Drive ab, eine neue ersetzt die vorherige. Gesichert wird nur, wenn du es startest. Offlinekarten und Ladesäulen-Daten werden nicht gesichert, sie lassen sich neu laden. „Aus iCloud wiederherstellen“ holt die Sicherung zurück; seit 4.981 bietet das Onboarding sie nach einer Neuinstallation auch direkt an. Angezeigt wird das Datum der letzten Sicherung. Ersetzt den früheren iCloud-Sync.
- **Daten sichern / Import:** Export und Import von Orten (JSON), Fahrten (JSON, GPX), allen Daten (JSON) und Arbeitszeiten (CSV). Ein Snapshot-Export ist für die Mac-Auswertung „JourneyPulse Analyzer“ gedacht.

## Fahrzeug und Schnittstellen

- **CarPlay:** Aktivieren, Trip Start/Stop, POI speichern, Gefahr melden, Manöver-Vorschau, Verbrauchsanzeige. Details: [CarPlay](CarPlay).
- **OBD-Adapter (Beta):** siehe [OBD](OBD).
- **MCP-Schnittstelle (Beta):** startet einen lokalen Server, über den KI-Werkzeuge Fahrten, Orte und Status abfragen können. Der Server ist im lokalen Netzwerk erreichbar, beantwortet Anfragen aber nur mit einem Zugriffstoken. Das Token siehst du in den Einstellungen verdeckt, kannst es kopieren und erneuern; nach dem Erneuern müssen verbundene Clients das neue Token eintragen. Nur aktivieren, wenn du das willst, und das Token nicht weitergeben.

## App

- **Sprache:** Deutsch oder Englisch, Wechsel sofort.
- **Berechtigungen:** Status und Sprung in die iOS-Einstellungen.
- **Anleitung & Info:**
  - **App-Anleitung:** Kurzanleitung in der App. Am Ende steht [Die Geschichte von JourneyPulse](Die-Geschichte-von-JourneyPulse).
  - **Wiki im Browser:** öffnet dieses Wiki.
  - **Über JourneyPulse:** Version, Changelog, Link zur Datenschutzerklärung.
  - **Quellen & Lizenzen:** Datenquellen der App, unter *Über JourneyPulse*.
  - **App unterstützen:** Freiwillige Spende per In-App-Kauf über Apple; sie schaltet nichts frei. Weitere Wege stehen unter [App unterstützen](App-unterstuetzen).
  - **Intro erneut anzeigen:** zeigt das Intro beim nächsten Start noch einmal.
- **Feedback senden:** E-Mail an die Entwicklung (apps(at)uheine.com).
- **Wartung & Diagnose:** Wartung und Debug, Self-Diagnose für technische Fehlersuche.
- **Einstellungen zurücksetzen:** setzt alles auf Standardwerte zurück.

Weiter: [Energie und Akku](Energie-und-Akku) · [Datenschutz](Datenschutz) · [FAQ](FAQ)
