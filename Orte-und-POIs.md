# Orte und POIs

🇬🇧 [English version](Places-and-POIs)

**POI** steht für „Point of Interest“, also ein Ort, der für dich wichtig ist: Zuhause, Arbeit, ein Kunde, ein Parkplatz. JourneyPulse kennt eigene Orte, findet Orte in deiner Umgebung und kann Orte, an denen du dich länger aufhältst, selbst vorschlagen.

**Auf dieser Seite:** [Gespeicherte Orte](#gespeicherte-orte) · [Suche und Schnellziele](#suche-und-schnellziele) · [Radar](#radar-umgebung) · [Filter](#filter-und-sichtbarkeit) · [Auto-POIs](#auto-pois) · [Beacon-Erkennung](#beacon-erkennung-beta)

## Gespeicherte Orte

Der Tab **Orte** ist die Zentrale für deine Orte.

- **Neuen Ort anlegen:** Tippe oben rechts auf **+**. Vergib einen Namen und eine **Kategorie**, und nutze entweder die aktuelle Position oder trage Koordinaten ein.
- **Umbenennen und löschen:** Öffne den Ort und nutze *Ort umbenennen* bzw. *Löschen*.
- **Als Ziel nutzen:** Gespeicherte Orte lassen sich direkt als Navigationsziel verwenden ([Navigation](Navigation)). Alternativ öffnest du die Route in Apple Karten.
- **Suchtreffer speichern:** Treffer aus der Suche kannst du mit *Als Ort speichern* übernehmen.
- **Kunde markieren:** Markierst du einen Ort als Kunden (optional mit Kundennummer und Erkennungsradius), kann JourneyPulse bei Ankunft Arbeitszeiten erfassen und die Fahrt im [Fahrtenbuch](Fahrten-aufzeichnen#fahrtenbuch) als dienstlich vorbelegen.

Zwei Kategorien haben besondere Bedeutung: **Zuhause** (für die Fahrtautomatik und Arbeitswege) und **Arbeit**.

## Suche und Schnellziele

- Oben im Tab **Orte** stehen vier **Schnellziele**: *Home*, *Arbeit*, *Tanken* und *Parken*. Home und Arbeit erscheinen als fertige Ziele, sobald passende Orte gespeichert sind; fehlt einer, tippt der Knopf die passende Suche vor. Mit einem **langen Druck** auf *Home*, *Arbeit* oder *Parken* wählst du selbst, welcher gespeicherte Ort hinterlegt ist; *Automatisch wählen* stellt den Standard wieder her.
- **Tanken** fragt, ob du die *günstigste* oder die *nächste* Tankstelle möchtest, und sucht offene Tankstellen im Umkreis von 10 km.
- Die Suche zeigt *Eigene Orte*, *Vorschläge (POIs)* und *Vorschläge (Adressen)* (Apple Maps). Unter *Letzte Suchen* steht das zuletzt verwendete Ziel oben; ein erneut angetippter Eintrag rückt nach vorn. Der Verlauf lässt sich über *Verlauf löschen* entfernen.
- Für Treffer stehen *Navigation starten*, *Route in Karten* und *Als Ort speichern* bereit.

Das Symbol oben rechts führt zur Liste der nächsten Gefahrenpunkte, siehe [Warnungen](Warnungen).

## Radar (Umgebung)

Unter **Mehr → Radar** siehst du eine Karte mit Orten in deiner Nähe. Eigene Orte erscheinen mit blauer Nadel, vom Radar gefundene Orte mit orangem Stern. Ein Tipp auf einen Marker zeigt Name und Kategorie. Der Suchradius richtet sich nach dem sichtbaren Kartenausschnitt (beliebig zoombar); die Anzahl gefundener Orte steht unten auf der Karte.

In den Radar-Einstellungen:
- *Nur eigene POIs anzeigen*
- *Verkehr auf Karten anzeigen*
- *Kategorien filtern*

## Filter und Sichtbarkeit

Unter **Einstellungen → Sichtbarkeit & Kategorien** bestimmst du, welche Orte auf Karte, Radar und in Listen erscheinen:

- **Nur Favoriten anzeigen:** Nur als Favorit markierte Orte werden gezeigt.
- **Sichtbare Kategorien:** Du schaltest einzelne Kategorien an oder ab, darunter Tankstelle, Ladesäule, Parkplatz, Restaurant, Café, Apotheke, Krankenhaus, Hotel, Museum, Park und viele weitere. *Alle aktivieren* bzw. *Alle deaktivieren* setzt die Auswahl schnell zurück.

## Auto-POIs

Mit **Einstellungen → Auto-POI → Orte automatisch erkennen** legt JourneyPulse Orte selbst an, an denen du dich länger aufhältst. Das funktioniert auch in Gebäuden und aus Aufenthalten im Hintergrund.

| Einstellung | Bedeutung |
|---|---|
| Mindestdauer am Ort | Wie lange du bleiben musst, damit ein Ort erkannt wird |
| Radius | Bereich, in dem der Aufenthalt zählt |
| Mindestabstand zwischen Auto-POIs | Verhindert Dubletten |
| Keine Auto-POIs während Fahrt auf Landstraße/Autobahn | Verhindert Fehl-Orte im Stau (standardmäßig an) |

Unter **Auto-POI Wartung** schlägt die App zu erkannten Orten Namen aus der Umgebung vor. Du übernimmst sie einzeln oder mit *Alle Vorschläge übernehmen*.

## Beacon-Erkennung

Diese Funktion ist standardmäßig aus und nur für Nutzer gedacht, die eigene Bluetooth-Beacons einsetzen.

Mit zwei kleinen iBeacon-Sendern (einer im Fahrzeug, einer in der Wohnung) kann JourneyPulse Fahrtbeginn und -ende sowie die Fortbewegungsart zuverlässiger erkennen. Du findest die Schalter unter **Einstellungen → Automatik zu Hause**:

- **Fahrzeug-Beacon:** Im Auto erkannt gilt die Fahrt sicher als Autofahrt, sie startet beim Losfahren und endet beim Aussteigen; der Parkplatz wird gemerkt. Ein kurzer Funkausfall während der Fahrt beendet sie nicht. Ohne Beacon erkennt die App Fahrten aus GPS und Bewegungsdaten, der Beacon macht es nur schneller und sicherer.
- **Heim-Beacon:** Zweiter Auslöser neben dem Bereich um „Zuhause“, meldet die Ankunft meist schneller und ohne Standzeit.
- **Beacon-UUIDs:** Die Kennung trägst du im Feld „UUID“ direkt unter dem jeweiligen Beacon-Schalter ein; es erscheint, sobald der Schalter an ist. Beide Beacons müssen auf **Major 5 und Minor 6** eingestellt sein.

Welche Beacons sich eignen, steht unter [Hardware-Empfehlungen](Hardware-Empfehlungen#ibeacons).

Voraussetzungen: Bluetooth und die Standortfreigabe **Immer**. Ohne sie bleiben die Beacons stumm und die bisherige Erkennung arbeitet allein weiter. Wird der Fahrzeug-Beacon bei mehreren Autofahrten nicht gesehen, erscheint der Hinweis, die Beacon-Batterie zu prüfen.

Siehe auch: [Fahrten aufzeichnen](Fahrten-aufzeichnen) · [Einstellungen](Einstellungen)
