# Energie und Akku

🇬🇧 [English version](Energy-and-Battery)

JourneyPulse passt die Genauigkeit der Ortung an das an, was du gerade tust. Im Stillstand spart die App Strom, beim Fahren oder Navigieren wird die Ortung automatisch genauer.

## Ortungsmodi

Die App wechselt selbstständig zwischen vier Modi, je nach Geschwindigkeit und Bewegung:

| Modus | Charakter |
|---|---|
| **Standby** | Minimaler Verbrauch, etwa im Stillstand |
| **Energiesparen** | Sparsamer Betrieb mit reduzierter Ortung |
| **Standard** | Normale Ortung |
| **Präzise** | Höchste Genauigkeit, etwa bei schneller Fahrt oder Navigation |

Der aktuelle Modus wird in der Live Activity angezeigt. Bei Navigationsfahrten hat Genauigkeit Vorrang vor dem Akku, damit Anweisungen, Neuberechnung und CarPlay zuverlässig bleiben. Beim Laden legt die App noch mehr Wert auf Präzision.

## Tracking-Profile

Unter *Einstellungen → Aufzeichnung & Energie → Tracking-Profile & Energie* wählst du, wie die App im Hintergrund arbeitet:

- **Hintergrund mit Tripaufzeichnung:** saubere Strecken auch bei gesperrtem Display, mit automatischer Genauigkeit.
- **Hintergrund nur wichtige Orte:** spart mehr Akku und eignet sich eher für Orts- und Aufenthaltserkennung als für detaillierte Strecken.
- **Nur Vordergrund:** Beim Schließen der App stoppt das Tracking vollständig. Keine Dynamic Island, keine Widgets, kein Verbrauch im Hintergrund.

Weitere Regler im selben Bereich:

- **Bewegungserkennung für Energiesparen:** nutzt die Bewegungssensoren, um die Ortung bei Stillstand zu drosseln.
- **Automatische Genauigkeit:** fährt GPS bei Bewegung hoch und bei Stillstand herunter. Steht das Fahrzeug während einer Aufzeichnung länger als eine Minute, verzichtet die App auf die stromhungrige Navigationsgenauigkeit, bis es wieder rollt. Während einer Navigation bleibt die volle Genauigkeit.
  - **Ohne Fahrt (ab 4.981 Build 2):** Ist die App offen, aber keine Fahrt läuft, genügt eine Ortung auf etwa 10 m – für Karte, Warnungen und den automatischen Fahrtstart reicht das. Im Stand meldet sie neue Positionen erst nach 25 m.
  - **Parkmodus:** Steht das iPhone während einer Aufzeichnung fünf Minuten, ortet die App nur noch über WLAN und Mobilfunk – das GPS ist dann aus. Die Fahrt läuft weiter, Karte und Strecke bekommen in dieser Zeit keine groben Punkte. Sobald das iPhone Gehen, Radfahren oder Autofahren erkennt oder der Standort sich um mehr als etwa 100 m ändert, gilt sofort wieder die volle Genauigkeit. Fährst du los, ohne vorher zu gehen (iPhone liegt schon im Auto), kann der Anfang der Strecke für einige Sekunden fehlen. Bei Navigation gibt es keinen Parkmodus; er endet mit dem Schalter „Automatische Genauigkeit“.
- **Hohe Präzision auch zu Fuß / auf dem Rad:** sauberere Linie auf Wander- und Radtouren, dafür höherer Akkuverbrauch.
- **Empfindlichkeit:** bestimmt, wie früh die App bei Bewegung aufwacht (Sehr früh bis Spät). Darunter zeigt die App die aktuelle Aufwach-Geschwindigkeit und die Wartezeit nach einem Stopp an.
- **Display im Tracking aktiv halten** (*Anzeige & Karte → Display im Tracking*): verhindert den automatischen Standby, solange die App im Vordergrund ist und ein Trip läuft. Das kostet Akku. Im Parkmodus darf das Display trotzdem sperren.

## Schutz bei niedrigem Akku und Hitze

Die App beobachtet Akkustand und Gerätetemperatur. Die Prüfung läuft häufiger, je niedriger der Akkustand ist. Bei niedrigem Akkustand (Voreinstellung 15 %) oder starker Erwärmung erscheint die Meldung **„Energiesparmodus empfohlen“** mit drei Auswahlmöglichkeiten:

- **Energiesparmodus aktivieren:** Die App drosselt Nebenläufer: Das Display-Dauerlicht während der Aufzeichnung wird ausgeschaltet, Warnungen werden außerhalb einer Navigation seltener abgefragt, und die Live Activity aktualisiert sich seltener.
- **Später erinnern:** Die Meldung kommt nach 30 Minuten erneut, falls der Zustand weiter kritisch ist.
- **Ignorieren:** Die Meldung bleibt still, bis sich der Zustand erholt hat und später erneut kritisch wird.

Der **Stromsparmodus von iOS** wirkt ohne Rückfrage genauso und senkt zusätzlich die Aufzeichnungsgenauigkeit leicht; auch OBD-Werte werden dann seltener abgefragt. Eine laufende Navigation bleibt davon unberührt.

Endet eine Fahrt, während die App im Hintergrund ist, beendet die App nach etwa 30 Sekunden auch die Ortung.

**Im Energiesparmodus der App laufen Aufzeichnung und Navigation unverändert weiter:** Die GPS-Genauigkeit wird nicht reduziert. Der Energiesparmodus endet automatisch, wenn der Akku wieder ausreichend geladen (mindestens 10 Prozentpunkte über der Schwelle) und das iPhone nicht mehr heiß ist.

## Live Activity und Dynamic Island

Nur während einer Aufzeichnung oder Navigation zeigt JourneyPulse eine **Live Activity** auf dem Sperrbildschirm und in der **Dynamic Island**; sie endet mit der Fahrt bzw. der Navigation. Dort erscheinen je nach Situation:

- Ortungsmodus, Geschwindigkeit, Distanz und Dauer der Fahrt
- Ob das iPhone lädt
- Bei Navigation: nächste Anweisung, Abbiegesymbol, Restdistanz, Restzeit und Ankunftszeit sowie Hinweise bei Neuberechnung oder Abweichung von der Route
- Die nächste Gefahrenstelle mit Entfernung
- Die GPS-Genauigkeit

Einstellungen unter *Anzeige & Karte → Live-Activity & Dynamic Island*:

- **Agentenmodus (keine Island/Widget):** schaltet Live Activities und Widgets ganz ab.
- **Minimalmodus**, **Interaktionen sperren**, **Keyline ausblenden:** reduzieren die Darstellung.
- **Live-Activity nach Agentenmodus automatisch starten:** startet sie wieder, sobald du den Agentenmodus beendest.
- **Widget-Repair:** beendet alle Widgets und Live Activities und startet sie frisch. Hilft, wenn die Anzeige hängt.

## Spartipps

- „Hintergrund nur wichtige Orte“ wählen, wenn dir Orte wichtiger sind als genaue Strecken.
- Die Abfrage von Warnquellen und Orten im Hintergrund verursacht ebenfalls Energie und Datenverkehr. Deaktiviere nicht benötigte Datenquellen unter *Warnungen*.
- Der iOS-Energiesparmodus kann die Hintergrundortung einschränken.
- Ohne die Berechtigung „Immer“ kann iOS die Aufzeichnung im Hintergrund beenden.

Siehe auch: [Einstellungen](Einstellungen) · [Fahrten aufzeichnen](Fahrten-aufzeichnen) · [FAQ](FAQ)
