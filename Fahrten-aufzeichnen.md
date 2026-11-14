# Fahrten aufzeichnen

🇬🇧 [English version](Recording-Trips)

JourneyPulse zeichnet deine Strecken als **Fahrten** (in der App auch „Trips“ oder „Aufzeichnungen“) auf. Du startest sie selbst, lässt sie automatisch starten oder nutzt Siri und das Kontrollzentrum. Gespeichert wird alles lokal auf deinem iPhone (siehe [Datenschutz](Datenschutz)).

**Auf dieser Seite:** [Starten und Stoppen](#starten-und-stoppen) · [Automatik](#automatik) · [Verlauf und Fahrtdetails](#verlauf-und-fahrtdetails) · [Fahrtenbuch](#fahrtenbuch) · [Parkplatz](#parkplatz-merken-beta) · [Export](#export-und-teilen) · [Tanken und Verbrauch](#tanken-und-verbrauch)

> Tipp: Für saubere Aufzeichnungen im Hintergrund brauchst du die Standortfreigabe **Immer** und **Genau**. Mehr dazu in [Erste Schritte](Erste-Schritte) und [Energie und Akku](Energie-und-Akku).

## Starten und Stoppen

- **Manuell:** Im Tab **Live** startest und stoppst du die Aufzeichnung mit den Steuerungselementen der Live-Ansicht. Während der Aufnahme siehst du Dauer und Strecke. Ein rotes **REC**-Symbol in der Statusleiste zeigt, dass aufgezeichnet wird.
- **Speichern und neu beginnen:** Ein langer Druck auf **REC** öffnet einen Dialog, mit dem du die Fahrt beenden bzw. zurücksetzen kannst.
- **Siri und Kurzbefehle:** „Starte eine Fahrt mit JourneyPulse“ und entsprechend zum Beenden.
- **Kontrollzentrum:** Ein Umschalter „Fahrtaufzeichnung“, der anzeigt, ob gerade aufgezeichnet wird, und die Aufzeichnung startet oder beendet.
- **CarPlay:** Start/Stopp ist auch von dort möglich, siehe [CarPlay](CarPlay).

### Aufzeichnung stoppt automatisch
Steht das Fahrzeug längere Zeit still (nach einer kurzen Schonfrist zu Beginn), beendet JourneyPulse die Fahrt von selbst. Stillstände ab etwa einer Minute werden in der Fahrt als **Halt** markiert.

### Wiederaufnahme
Wird die App beendet oder neu gestartet, während eine Fahrt läuft, setzt JourneyPulse die offene Fahrt beim nächsten Start fort. Fahrten, die über Mitternacht gehen, werden am Tageswechsel geteilt.

> Beende die App nicht manuell im App-Umschalter, solange du aufzeichnest: Ein erzwungenes Beenden stoppt die Hintergrundortung durch iOS unzuverlässig.

## Automatik

Unter **Einstellungen → Tracking-Profile & Energie** wählst du, wie aktiv aufgezeichnet wird:

| Profil | Verhalten |
|---|---|
| **Nur Vordergrund** | Aufzeichnung stoppt, sobald du die App schließt. Keine Dynamic Island, keine Widgets, kein Hintergrundverbrauch. |
| **Hintergrund – mit Tripaufzeichnung** | Saubere Strecken im Hintergrund, mit automatischer Genauigkeit und energiesparendem Stillstand. |
| **Hintergrund – nur wichtige Orte** | Erfasst nur Orte, an denen du länger bleibst. Spart Akku, zeichnet aber keine detaillierten Strecken auf. |

Weitere Schalter: *Bewegungserkennung für Energiesparen*, *Automatische Genauigkeit* und *Hohe Präzision auch zu Fuß / auf dem Rad*. Details zum Akku: [Energie und Akku](Energie-und-Akku).

### Fahrt automatisch bei Zuhause
Unter **Einstellungen → Automatik zu Hause**: Verlässt du den Bereich um deinen Ort „Zuhause“, startet die Aufzeichnung; kommst du zurück und bleibst stehen, endet sie. Voraussetzungen:
- Ein gespeicherter Ort mit der Kategorie **Zuhause** (siehe [Orte und POIs](Orte-und-POIs)).
- Standortfreigabe **Immer**.

Einstellbar sind **Radius** (unter 100 m wird der Bereich durch GPS-Rauschen unruhig, über 500 m startet die Fahrt zu spät) und **Standzeit bis Fahrtende**. Mit **Lückenlos aufzeichnen** (ab Werk an) läuft immer eine Aufzeichnung: Zuhause beginnt ein Abschnitt „Zuhause“, beim Losfahren eine neue Fahrt. Getrennt wird erst, wenn eine genaue Position klar außerhalb des Radius liegt; kurze Fehlmeldungen von GPS oder Heim-Beacon erzeugen so keine Mini-Fahrten. Unterwegs wechselt die Aufzeichnung auch ohne Beacon zwischen Fahrt und Aufenthalt: Fahrtempo beendet einen Aufenthalt, fünf Minuten ohne Fahrtempo (und ohne „Auto“ in der Bewegungserkennung) beenden eine Fahrt. Die nächste Fahrt beginnt am Parkplatz des Aufenthalts, nicht erst dort, wo das Fahrtempo bemerkt wurde.

Die optionale Erkennung per Bluetooth-Beacon (Fahrzeug- und Heim-Beacon) ist in [Orte und POIs](Orte-und-POIs#beacon-erkennung) beschrieben.

## Verlauf und Fahrtdetails

Im Tab **Verlauf** stehen alle Fahrten, nach Tagen gruppiert. Jede Zeile zeigt Name, Zeitraum, Strecke, Fortbewegungsart und – falls gesetzt – den Zweck. Zum Löschen wischst du eine Zeile nach links; **Alle löschen** steht oben rechts.

### Tageszusammenfassung
Oben in jedem Tag steht die Zeile **Tageszusammenfassung** mit Anzahl der Fahrten, Strecke und Fahrzeit. Ein Tipp öffnet die Tagesansicht: Sie nennt Aufenthalte, den Zeitraum, in dem du unterwegs warst, und die Strecke je Fortbewegungsart. Die **ECO-Tagesbewertung** fasst die ECO-Analysen der Autofahrten zu einer Punktzahl zusammen; längere Fahrten zählen stärker. Dazu kommen starke Beschleunigungen, abrupte Bremsungen und mit OBD-Adapter der Ø-Verbrauch. Darunter folgt die Zusammenfassung jeder Fahrt des Tages mit denselben Optionen wie in den Fahrtdetails. Die Fahrten werden nacheinander zusammengefasst; das dauert je Fahrt einige Sekunden. Den Text kannst du teilen oder kopieren.

### Fortbewegungsart
JourneyPulse erkennt aus GPS und Bewegungsdaten automatisch, ob du **zu Fuß**, mit dem **Fahrrad**, im **Fahrzeug** unterwegs warst oder dich **aufgehalten** hast. Bei Fahrzeugen kann der Hinweis „vermutlich Zug“ erscheinen. Bei langen Aufzeichnungen wird der Aufenthalt zu Hause herausgerechnet.

### Was die Fahrtdetails zeigen
- Name (umbenennbar per Stift-Symbol), Zeitraum, Strecke, Fortbewegungsart
- Aufenthalt außerhalb von Zuhause, Anzahl und Dauer der Halte
- Durchschnittsgeschwindigkeit je Fortbewegungsart
- **ECO-Analyse** für Autofahrten: Punktzahl (0–100), Anteil ruhiger Fahrt, starke Beschleunigungen, abrupte Bremsungen
- **Karte** mit Start, Ende und Wegpunkten; Tipp auf einen Wegpunkt zeigt Details
- **Wegpunkte**-Liste mit Tempo, Kurs und GPS-Genauigkeit
- **Zusammenfassung**: lesbare Beschreibung der Strecke. Optional mit L-/E-Straßen, öffentlichen Orten aus Apple Maps, „menschlichem Stil“ oder – auf Geräten mit Apple Intelligence – KI-Text. Du kannst sie teilen oder kopieren.

Die Streckenaufzeichnung ist auch auf langen, geraden Abschnitten (z. B. Autobahn) lückenlos.

## Fahrtenbuch

Jede Autofahrt kann einen **Zweck** erhalten: *dienstlich*, *privat* oder *Arbeitsweg*. Fahrten zwischen Zuhause und Arbeit werden als Arbeitsweg vorbelegt, Fahrten zu als Kunde markierten Orten als dienstlich. Nach einer Fahrt fragt auf Wunsch eine Mitteilung nach dem Zweck; ändern kannst du ihn in den Fahrtdetails (Abschnitt *Fahrtenbuch*).

Im **Verlauf → Fahrtenbuch** findest du:
- Zeitraum (Monat, Jahr oder eigener Bereich)
- Summen je Zweck, Tage mit Arbeitsweg (z. B. für die Pendlerpauschale) und Fahrten ohne Zweck
- Export als **CSV** oder **PDF-Bericht**
- Schalter *Nach jeder Fahrt nach dem Zweck fragen*

> Das Fahrtenbuch ist eine private Übersicht und **kein ordnungsgemäßes Fahrtenbuch für das Finanzamt**.

## Parkplatz merken (Beta)

Nach jeder Autofahrt merkt sich die App, wo das Auto steht – mit Fahrzeug-Beacon besonders zuverlässig. Parkst du außerhalb deiner gespeicherten Orte, fragt eine Mitteilung nach der Parkuhr (30 min, 1 h, 2 h) und erinnert 10 Minuten vor Ablauf. Im **Live**-Tab zeigt „Dein Auto“ Entfernung, Notiz, Etage und Foto und führt dich zu Fuß hin. Per Siri: „Wo steht mein Auto mit JourneyPulse“. Der Parkplatz bleibt auf dem Gerät.

## Export und Teilen

| Wo | Was |
|---|---|
| Verlauf, Symbol „Teilen“ | Alle Fahrten als **CSV**, **GPX** oder **PDF** |
| Fahrtdetails, „Exportieren“ | Einzelne Fahrt als **GPX**, **CSV** oder **PDF** |
| Fahrtenbuch | CSV oder PDF-Bericht |
| Einstellungen → Wartung & Diagnose → Datensicherung | Orte und Fahrten als JSON, Fahrten als GPX, vollständige Sicherung, Arbeitszeiten als CSV |

Das Teilen läuft über das normale iOS-Teilen-Menü. GPX-Dateien lassen sich in vielen Karten- und Sport-Apps öffnen.

## Speicherung

Fahrten liegen in einer lokalen Datenbank auf dem Gerät. Eine optionale iCloud-Synchronisation (Fahrten und Orte) findest du unter **Einstellungen → iCloud-Sync**. Es gibt keine automatische Löschfrist: Fahrten bleiben, bis du sie selbst löschst.

## Tanken und Verbrauch

Unter **Mehr → Tanken** führst du ein Tankprotokoll:
- **Tankung erfassen** mit Liter, Preis pro Liter und Gesamtbetrag (zwei Werte genügen, der dritte wird berechnet), Kilometerstand, *Volltank*, Datum, Tankstelle, Kraftstoffart und Notiz. Ein Beleg kann eingelesen werden.
- **Kilometerstand:** Der erste eingetragene Stand ist der Bezugspunkt; danach schreibt die App ihn aus deinen Fahrten fort. Bitte gelegentlich gegen den Tacho prüfen.
- Kennzahlen: Ø-Verbrauch, Restreichweite, Strecke seit letzter Tankung, Kosten pro 100 km. Nur Volltankungen dienen als Bezugspunkt der Verbrauchsrechnung.
- **Tankstellen in der Nähe** (Umkreis 5/10/25/50 km, sortierbar nach Preis oder Entfernung) über den Dienst Tankerkönig.
- **Tankstrategie:** Verbrauch je Straßentyp aus OBD-Fahrten, günstigste Tankzeit. Optional *Lohnende Tankstopps vorschlagen* und automatische Tankstellenerkennung bei einem Halt.
- Der Tankstopp-Planer der Navigation schlägt bei zu geringer Reichweite die günstigste Tankstelle entlang der Route vor, siehe [Navigation](Navigation).

Für automatisch vorbelegte Preise brauchst du einen kostenlosen [Tankerkönig-Schlüssel](Optionale-Dienste#tankerkönig-spritpreise) (optional). Verbrauch aus dem Fahrzeug setzt einen OBD-Adapter voraus, siehe [OBD](OBD).

Weitere Fragen: [FAQ](FAQ) · [Bekannte Einschränkungen](Bekannte-Einschränkungen)
