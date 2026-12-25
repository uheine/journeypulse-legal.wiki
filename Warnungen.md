# Warnungen

🇬🇧 [English version](Warnings)

JourneyPulse warnt dich unterwegs vor Gefahrenstellen auf deiner Strecke: Stau, Baustellen, Sperrungen, Unfallhäufungen und mehr. Die Warnungen erscheinen im Live-Tab, in [CarPlay](CarPlay) und auf Wunsch als Ton, Sprachansage oder Mitteilung.

## Warnungen einschalten

Die Warnungen sind **ab Werk ausgeschaltet**. Du aktivierst sie unter **Einstellungen → Warnungen** mit dem Schalter „Warnungen anzeigen (Banner/Dynamic Island)“.

Danach stellst du ein:

| Einstellung | Bedeutung |
|---|---|
| Banner im Vordergrund anzeigen | Blendet oben ein Banner ein. |
| Banner vorlesen | Liest den Hinweis zusätzlich vor. |
| Warnungen als System-Mitteilung | Zeigt die Warnung als iOS-Mitteilung. Sind Mitteilungen nicht erlaubt, nutzt die App automatisch das Banner. |
| Hinweiston | Wahl des Tons; „Nur Ton testen“ spielt ihn ohne Banner ab. |
| Banner automatisch schließen nach | 0,5 bis 12 Sekunden. |
| Radius | Ab welcher Entfernung gewarnt wird (100 bis 1000 m, voreingestellt 400 m). |
| Abkühlzeit | Mindestabstand zwischen wiederholten Warnungen zur selben Stelle (30 bis 600 s, voreingestellt 180 s). |

Mit **„Warnablauf testen“** siehst und hörst du einmal den kompletten Ablauf mit Testwarnung.

## Was gewarnt wird

Jede Kategorie lässt sich einzeln ein- und ausschalten (Einstellungen → Warnungen → **Gefahren-Daten**):

- Stau / stockender Verkehr
- Baustellen
- Sperrungen
- Unfallhäufungen (Stellen, an denen es besonders oft kracht)
- Verkehrsberuhigung (z. B. Schwellen)
- Blitzer (siehe unten)

Während einer Navigation bewertet die App Gefahren entlang deiner Route. Punkte neben oder hinter dir stören so weniger. Sind mehrere Gefahren nah beieinander, wird nur die wichtigste angesagt (nach Art, Quelle, Aktualität und Nähe). Reicht eine Meldung über eine längere Strecke, etwa ein Stau oder eine Baustelle, wird sie als Linie auf der Karte gezeichnet und nach der nächstgelegenen Stelle bewertet. Baustellen, die erst später beginnen oder schon abgelaufen sind, werden nicht angesagt.

**Baustellen sind Hinweise, keine akute Gefahr:** Jede Baustelle wird einmal angesagt, unterbricht keine Abbiegeansage und erscheint als Banner frühestens nach 10 Minuten erneut. Während einer Navigation spricht nur die Navigationsstimme; mit „Ansagen auf das Nötigste beschränken“ bleiben Gefahren entlang der Route stumm und erscheinen nur als Banner. Das Banner nennt die tatsächliche Entfernung zur Meldung, auf 50 m gerundet.

Liegt Stau, eine Sperrung oder eine Baustelle auf deiner Route, zeigt die App einen Hinweis und prüft eine schnellere Umfahrung (siehe [Navigation](Navigation)).

## Woher die Daten kommen

Unter **Gefahren-Daten → Quellen** schaltest du die Datenquellen einzeln:

| Quelle | Inhalt | Hinweis |
|---|---|---|
| **OpenStreetMap** | Gefahrenstellen wie Verkehrsberuhigung, Baustellen, Unfallhäufungen | Standardmäßig an. |
| **Autobahn GmbH** | Baustellen, Sperrungen und Verkehrsmeldungen auf Bundesautobahnen | Offene Daten, ohne Schlüssel und Anmeldung. Standardmäßig aus; je Dienst einzeln schaltbar. Nur Bundesautobahnen. |
| **Unfallatlas** | Unfallschwerpunkte aus amtlichen Unfalldaten | Standardmäßig aus; die Datenadresse ist voreingestellt. |
| **HERE Traffic** | Live-Verkehrslage | Standardmäßig aus; braucht einen eigenen Schlüssel von HERE, das Konto verlangt Zahlungsdaten. [Anleitung](Optionale-Dienste#here-traffic-live-verkehr). |
| **Mobilithek (DATEX II)** | Amtliche Verkehrsereignisse | Standardmäßig aus; erwartet Feed-Adressen, die du selbst eintragen musst. Eher für Fortgeschrittene. |

Die Daten werden lokal zwischengespeichert. Unter „Deduplizierung & Cache“ stellst du ein, wie lange (z. B. Mobilithek 6–72 Stunden, Unfallatlas 7–60 Tage) und ab welchem Abstand doppelte Meldungen zusammengefasst werden (50 bis 300 m). Verkehrsmeldungen der Autobahn GmbH gelten nur kurz (Minuten), Baustellen mehrere Stunden. Baustellen und Sperrungen mit angekündigten Zeitfenstern (etwa nachts 19–5 Uhr) warnen nur innerhalb dieser Fenster.

Die Quellen werden gleichzeitig abgefragt. Antwortet OpenStreetMap langsam, erscheinen die übrigen Meldungen nach spätestens 6 Sekunden; der Rest wird nachgereicht.

## Banner und Sprachansage

- Ein **Banner** oben zeigt Art und Entfernung der Gefahr.
- Der **Hinweiston** ist wählbar; die **Sprachansage** ist optional („Banner vorlesen“).
- Bei aktiver **Dynamic Island** erscheint die Warnung dort.
- Eine Gefahrenliste zeigt Stellen im Umkreis, farbcodiert: Rot = Hoch, Orange = Mittel, Gelb = Niedrig.

## Warnungen nur im Fahrzeug

Streckenwarnungen ergeben nur im Auto Sinn. Deshalb bleiben Banner, Mitteilungen und Hinweise an Orten in der Nähe **stumm**, wenn du wahrscheinlich nicht im Fahrzeug sitzt. Als „im Fahrzeug“ gilt, wenn mindestens eines zutrifft:

- eine Navigation läuft,
- CarPlay ist verbunden,
- dein Fahrzeug wurde per Beacon erkannt,
- du bewegst dich mit mindestens 20 km/h.

So bekommst du am Schreibtisch oder zu Fuß keine Autowarnungen.

## Gefahr selbst melden

Im Tab **Orte** im Bereich **Hazards** meldest du mit „Hazard melden“ (Menü oben rechts) eine Stelle an deinem aktuellen Standort, ebenso über den orangen Warnknopf unten links in der Live-Karte:

- Blitzer
- Stau
- Verkehrsberuhigung
- Baustelle
- Sperrung
- Unfallhäufung
- Andere Gefahr

Dafür braucht die App deinen Standort. Ein Banner bestätigt die Meldung. Auch per Siri/Kurzbefehl („Gefahr melden“) und in CarPlay (Dashboard-Schaltfläche, wenn aktiviert) geht es.

Eigene Meldungen werden auf dem Gerät gespeichert und lösen später Warnungen aus wie Meldungen anderer Quellen; an derselben Stelle hat die eigene Meldung Vorrang. Unter *Einstellungen › Warnungen › Eigene Meldungen* siehst du alle Meldungen, schaltest einzelne aus, änderst Art und Notiz oder löschst sie. Ein gemeldeter Stau läuft nach zwei Stunden ab, alles andere bleibt, bis du es löschst. Direkt nach dem Melden warnt die eigene Meldung fünf Minuten lang nicht. Eigene Blitzer warnen nur, wenn Blitzerwarnungen eingeschaltet sind. Die Meldungen sind in iCloud-Sicherung und JSON-Export enthalten.

## Blitzer (optional)

Blitzerwarnungen haben einen **eigenen Hauptschalter**. Beim Einschalten erscheint ein Hinweis: Nutze sie nur dort, wo es rechtlich zulässig ist. JourneyPulse liefert Hinweise; die Verantwortung für die Nutzung liegt bei dir.

## Weitere Warnungen

- **Scharfe Kurven** außerorts, geschwindigkeitsabhängig (siehe [Navigation](Navigation)).
- **Tempolimit-Überschreitung** (Schild wird rot, kurzer Ton).
- **Wetterwarnungen** des Deutschen Wetterdienstes entlang der Route: einmal als Banner mit Ereignis, Entfernung, Warnstufe und Gültigkeit, das sich nach einigen Sekunden von selbst ausblendet, und einmal als Ansage.

## Keine Warnungen?

Prüfe der Reihe nach:

1. Hauptschalter „Warnungen anzeigen“ an?
2. Kategorien und Datenquellen unter Gefahren-Daten aktiv?
3. Radius nicht zu klein? Abkühlzeit nicht zu lang?
4. Mitteilungen für die App in iOS erlaubt?
5. Bist du „im Fahrzeug“ (siehe oben)?

Mehr dazu in der [FAQ](FAQ). Hinweise zu Akku und Hintergrundbetrieb: [Energie und Akku](Energie-und-Akku). Alle Schalter im Überblick: [Einstellungen](Einstellungen).

## V2X-Funkmeldungen (Beta)

Mit einem eigenen Empfänger warnt die App auch aus Funkmeldungen der Umgebung. Anleitung: [V2X-Empfänger](V2X-Empfaenger).
