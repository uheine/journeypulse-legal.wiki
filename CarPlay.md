# CarPlay

JourneyPulse läuft auf dem Display deines Fahrzeugs: mit Karte, Routenführung, Warnungen und einem Verbrauchs-/Tempolimit-Overlay. Die App braucht dafür nur eine normale CarPlay-Verbindung (Kabel oder drahtlos), keine zusätzliche Einrichtung im Auto.

## Einrichten

Die Einstellungen findest du in der App unter **Einstellungen › CarPlay**:

| Einstellung | Bedeutung |
|---|---|
| **CarPlay aktivieren** | Aus: CarPlay bleibt verbunden, zeigt aber nur einen Hinweisbildschirm. |
| **Beim Verbinden Modus auswählen** | Fragt bei jeder Verbindung, ob Karte oder Widget gezeigt werden soll. |
| **Modus** (Karte / Widget) | *Karte* zeigt Route, aktuellen Track, Warnungen und Status-Overlay. *Widget* zeigt das kompakte JourneyPulse-Widget. Bei aktivierter Nachfrage gilt der Modus als Standard. |
| **Trip Start/Stop** | Schaltflächen zum Starten und Beenden einer Aufzeichnung in CarPlay. |
| **POI speichern** | Erlaubt das Speichern eines Ortes aus CarPlay. |
| **Hazard melden** | Erlaubt das Melden einer Gefahrenstelle aus CarPlay. |
| **Manöver-Vorschau** | Zeigt zusätzlich zur aktuellen Abbiegeanweisung die übernächsten Manöver. |
| **Verbrauchsanzeige** | Blendet den Ø-Verbrauch der laufenden Fahrt ein (nur mit verbundenem [OBD-Adapter](OBD)). |

## Karte

- Die Karte zoomt stufenlos mit deiner Geschwindigkeit und fährt mit animierter Kamera mit.
- Der Positionspfeil rastet auf der Route ein, statt bei ungenauem GPS daneben zu springen. Erst bei echter Abweichung zeigt die Karte wieder die rohe Position.
- Bei aktiver Routenführung verschiebt sich die Kamera so, dass das Manöver-Panel nichts verdeckt.
- Fällt im Tunnel das GPS aus, rechnet die Navigation mit dem OBD-Tempo weiter; ein orangefarbener Pfeil zeigt die geschätzte Position.

## Overlays und Banner

- **Status-Leiste** mit Abstand zur nächsten Gefahr und – bei OBD-Verbindung – dem Ø-Verbrauch.
- **Tempolimit** als Verkehrszeichen auch ohne Navigation. Bei Überschreitung (Limit plus einstellbare Toleranz, voreingestellt +5 km/h) wird das Schild rot. Es braucht die installierten [Offline-Karten](Offline-Karten).
- **Abbiegebanner** mit den Manöver-Symbolen des iPhone-Banners; Kreuzungen und abknickende Vorfahrt werden wie echte Abbiegungen behandelt.
- **Spurempfehlung** vor Kreuzungen und Ausfahrten (Autobahn ab 1,5 km, sonst ab 500 m). Sie erscheint als Spurleiste unten auf der Karte; die Anzeige im Kombiinstrument gibt es nur, wo das Fahrzeug sie unterstützt. Auch hier sind Offline-Kartendaten nötig.
- **Warnbanner** zu Gefahren auf der Strecke, siehe [Warnungen](Warnungen).

## Gefahr melden

Tippe in der Kartenansicht auf das Warndreieck. Es öffnet eine Liste mit diesen Typen: Blitzer, Stau, Verkehrsberuhigung, Baustelle, Sperrung, Unfallhäufung, Sonstiges. Der zuletzt gemeldete Typ steht oben, weil oft dasselbe mehrfach gemeldet wird. Im Widget-Modus heißt die Schaltfläche **Hazard melden**.

Weitere Schaltflächen der Karte: Tracking starten, Tracking stoppen, App öffnen (nur wenn in den Einstellungen aktiviert).

## Navigation in CarPlay

Die Routenführung nutzt die native CarPlay-Manöveranzeige und Sprachansagen der App (Details unter [Navigation](Navigation)). Die Position und Breite der nativen Anzeige bestimmt CarPlay selbst; die App kann sie nicht beeinflussen, sehr lange Straßennamen können daher gekürzt werden.

> ⚠️ **Beta:** Der Stand der CarPlay-Optimierung ist noch nicht vollständig im Fahrzeug erprobt. Insbesondere gilt:
> - Verbrauchs- und Tempolimit-Overlay können in CarPlay spürbar verspätet aktualisieren (auf dem iPhone nicht). Daran wird gearbeitet.
> - Spurhinweise erscheinen in CarPlay derzeit teils gar nicht.
> - Bei Autobahnauffahrten kommt mitunter eine Abbiege-Ansage statt „Auffahrt folgen“.

## Hinweise

- Bedien die App im Fahrzeug nur im Stand.
- Automatisches Verbinden des OBD-Adapters wird beim Start der Navigation oder bei CarPlay-Verbindung versucht, sofern das iPhone am Strom hängt.

Siehe auch: [Navigation](Navigation), [Warnungen](Warnungen), [OBD](OBD), [Einstellungen](Einstellungen), [Bekannte Einschränkungen](Bekannte-Einschränkungen).
