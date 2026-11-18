# Fahrzeugakte

🇬🇧 [English version](Vehicle-File)

Die Fahrzeugakte ist das digitale Scheckheft und der Ordner für dein Auto: Rechnungen, TÜV-Berichte und andere Unterlagen an einem Ort, dazu Ausgaben, Wartungsplan und Kostenübersicht. Du findest sie unter **Mehr → Fahrzeugakte**. Neu seit 4.980 (Build 1), siehe [Neu in der Beta](Neu-in-der-Beta).

> ⚠️ **Beta:** Noch nicht mit echten Rechnungen und Berichten am Gerät erprobt. Siehe [Bekannte Einschränkungen](Bekannte-Einschränkungen).

## Fahrzeug eintragen

Unter **Fahrzeug eintragen** gibst du Marke, Modell, Motorcode, Kraftstoff, Erstzulassung, Kennzeichen und FIN ein. Aus Marke, Modell, Motorcode und Baujahr ergeben sich die Wartungsintervalle. Seit 4.980 (Build 2, Beta) kommen Schadstoffklasse und Umweltplakette (für die [Umweltzonen](Navigation#unterwegs-mit-dem-auto-beta)), Versicherung und die Nummer deiner Pannenhilfe dazu. Die Akte verwaltet **ein** Fahrzeug; Fahrten in fremden Fahrzeugen zählen wie bisher nicht mit.

## Dokumente ablegen

**Dokument hinzufügen** bietet drei Wege: **Dokument scannen** (auch mehrseitig), **Aus Fotos** oder **Datei importieren** (PDF oder Bild).

Danach öffnet sich **Dokument ablegen**. Die App erkennt den Text auf dem Gerät und ordnet das Dokument automatisch ein:

1. „Text wird erkannt …“
2. „Apple Intelligence ordnet das Dokument ein …“ (ohne Apple Intelligence: „Dokument wird eingeordnet …“)
3. **„Analyse abgeschlossen“** mit dem Ergebnis, z. B. *Erkannt: Reifenrechnung · Reifen Muster GmbH · 03.11.2026* – oder der Hinweis, dass nichts Eindeutiges bzw. kein Text erkannt wurde.

Vorgeschlagen werden **Art** (Rechnung, Reifenrechnung, TÜV-/HU-Bericht, Fahrzeugschein, Versicherung, Garantie), **Titel** (Werkstatt, Prüfstelle) und **Datum**. Was du selbst änderst, überschreibt die Einordnung nicht mehr. Der erkannte Text ist danach in der Ablage durchsuchbar.

## Ausgaben und Kosten

Im **Ausgabenprotokoll** steht jede Ausgabe mit Datum, km-Stand, Kategorie, Anbieter, Betrag, Mehrwertsteuer und Einzelpositionen. Bei Reparatur und Reifen ist eine **Gewährleistung** von 24 Monaten vorbelegt.

In einem Dokument erfasst **Ausgabe aus diesem Dokument erfassen** die Ausgabe direkt aus dem Beleg: Datum, Werkstatt, km-Stand, Beträge und Positionen werden ausgelesen – mit Apple Intelligence, sonst per Texterkennung. Ersatzteile und Arbeitslohn werden getrennt erkannt; jede Position trägt ihre Art (Teile, Arbeitslohn, Sonstiges), Zwischensummen zählen nicht als Position. Die Kategorie ergibt sich aus dem Inhalt: Räderwechsel → Reifen, Ölwechsel oder Inspektion → Wartung/Service, HU → TÜV/HU, sonst Reparatur. Enthält eine Werkstattrechnung die Hauptuntersuchung, zählt nur die HU/AU-Gebühr als TÜV/HU, die übrigen Positionen als Reparatur, Wartung oder Reifen. Alles ist nur ein Vorschlag; unsichere Felder werden markiert, gespeichert wird erst nach deiner Prüfung.

Die **Kostenübersicht** zeigt je Jahr Summe, Verlauf pro Monat, Kosten pro Kilometer und die Aufteilung nach Kategorie. Tankungen aus dem Tankbuch kommen automatisch dazu. Der **dienstliche Anteil** ergibt sich aus den Fahrten mit Zweck „Dienstlich“; Parken und Maut zählen nicht zu den Gesamtkosten. Das ist keine Steuerberatung.

## Wartungsplan

Der **Wartungsplan** führt Ölwechsel, Inspektion, Zahnriemen, Bremsflüssigkeit, Kühlmittel, Zündkerzen, Filter, Bremsen, HU/AU, Reifenwechsel und mehr. Fällig ist, was zuerst eintritt – Datum oder Kilometer. Das Datum nach Kilometern wird aus deiner Fahrleistung der letzten Monate hochgerechnet.

Die Intervalle sind **Richtwerte** und jederzeit überschreibbar; im Zweifel gilt das Serviceheft. Eine gespeicherte Rechnungsposition „Ölwechsel“ hakt den Ölwechsel automatisch ab. Mit dem Schalter **Erinnerungen** meldet sich die App 30 Tage vor einer Fälligkeit, nach Fahrten bei knappem km-Rest und vor Ende einer Gewährleistung.

## Aus Dokumenten übernehmen

Nach dem Ablegen einer Rechnung, Reifenrechnung oder eines Prüfberichts öffnet sich **Gefunden in diesem Dokument**. Für ältere Dokumente: Dokument öffnen → **In die Akte übernehmen**. Alles Erkannte ist vorausgewählt; was nicht stimmt, wählst du ab. Gespeichert wird erst mit **Übernehmen**.

- **Ausgabe:** nur, wenn es zum Dokument noch keine gibt.
- **Wartungsplan:** erledigte Punkte aus den Rechnungspositionen (Ölwechsel, Bremsbeläge vorne/hinten, Bremsscheiben, Kühlmittel, Räderwechsel …). Ein TÜV-Bericht ohne erhebliche Mängel setzt die HU zurück.
- **Reifen:** Größe, Marke, DOT und Saison. Ein Satz gleicher Größe und Saison wird ergänzt, sonst neu angelegt; bei einem Räderwechsel wird er als montiert gebucht. Findet die App keine Saison, nimmt sie Sommer an und kennzeichnet das.
- **Schadenhistorie:** TÜV-Mängel aus dem Bericht und Reparaturen aus Rechnungen (blau, „Reparatur“) bei der jeweiligen Baugruppe. Offene Mängel derselben Baugruppe lassen sich als behoben markieren, wenn das Dokument als Ausgabe gespeichert wird.
- Was schon in der Akte steht, wird nicht noch einmal angelegt.

## Historie

- **Schadenhistorie:** TÜV-Mängel und Reparaturen je Baugruppe – automatisch aus Dokumenten (siehe oben) oder mit **Mängel aus dem Bericht übernehmen**. Mängel lassen sich als behoben markieren; wiederkehrende Mängel an derselben Baugruppe werden hervorgehoben.
- **Reifen:** Reifensätze mit DOT-Alter, Profiltiefe, Lagerort und gefahrenen Kilometern. **Montieren** bucht den Radwechsel. Für jedes Rad (VL, VR, HL, HR) kannst du ein Foto der Reifenflanke aufnehmen oder auswählen; Hersteller, Modell, Größe, DOT-Woche und Saison werden ausgelesen, die Profiltiefe trägst du je Rad ein. Abweichende Räder sind markiert. Die App warnt bei alten Reifen und wenig Profil und richtet sich dabei nach dem ältesten Reifen und der geringsten Profiltiefe.
- **Fehlercodes:** Im Ausgabenformular lassen sich OBD-Fehlercodes als „behoben durch diese Reparatur“ verknüpfen.

## Export

- **Fahrzeughistorie (PDF):** Stammdaten, Wartungsstand, Werkstatthistorie, TÜV-Mängel, Kosten je Jahr und Reifen – auf Wunsch mit allen Belegen. Gedacht für Verkauf, Versicherung oder Garantie.
- **Kosten als CSV:** in der Kostenübersicht, mit dienstlichem Anteil; öffnet sich direkt in einem deutschen Excel.

## Rückrufe (Beta)

Unter **Fälligkeiten → Rückrufe** öffnet die App die Rückrufdatenbank des Kraftfahrt-Bundesamts im Browser und kopiert vorher deine FIN in die Zwischenablage. Das Ergebnis trägst du selbst ein; offene Rückrufe stehen rot in der Akte. Alle drei Monate erinnert die App an die nächste Prüfung. Das KBA bietet keine Schnittstelle, die App prüft also nicht selbst.

## Unfallhilfe (Beta)

**Mehr → Unfallhilfe** (oder per Siri) bündelt, was nach einem Unfall gebraucht wird: Direktwahl 112, Pannenhilfe (Standard ADAC) und Versicherung aus der Akte, dein Standort mit Adresse und Koordinaten, eine Checkliste zum Absichern und einen Unfallbericht mit Unfallgegner, Zeugen und Fotos – als PDF teilbar.

## Widget, Siri und Abfahrtscoach

- Widget **Nächste Wartung** für Sperr- und Homescreen.
- Siri: „Wann ist der nächste Service fällig mit JourneyPulse“ und „Was hat das Auto dieses Jahr gekostet mit JourneyPulse“.
- Der [Abfahrtscoach](Navigation#abfahrtscoach) erwähnt Wartung, die bald fällig ist.

## Datenschutz und Sicherung

Dokumente, Texterkennung und Apple Intelligence laufen vollständig auf dem Gerät; nichts wird an einen Server geschickt. Die iCloud-Sicherung der App enthält auch die Dokumente, Tankbeleg-Fotos und Fotos aus Unfallberichten. Siehe [Datenschutz](Datenschutz).
