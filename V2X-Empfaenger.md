# V2X-Empfänger (Beta)

🇬🇧 [English version](V2X-Receiver)

Viele neuere Fahrzeuge und einige Ampeln, Baustellen und Schilderbrücken senden kurze Funkmeldungen nach dem Standard ITS-G5 (802.11p, 5,9 GHz). Ein kleiner Empfänger mit ESP32-C5 hört sie mit und reicht sie per Bluetooth an JourneyPulse weiter. Er empfängt nur und sendet selbst keine V2X-Meldungen.

> ⚠️ **Beta:** Die Warnungen sind noch nicht im Fahrzeug bestätigt. Verlass dich nicht darauf.

## Was du brauchst

- ein Entwicklungsboard mit **ESP32-C5** (4 MB Flash oder mehr) und 5-GHz-Antenne
- eine USB-Stromversorgung im Auto
- ein iPhone mit JourneyPulse ab 4.982 (Build 4)
- die Empfänger-Firmware „ITS-G5-RX“ von der [Flash-Seite](https://uheine.github.io/journeypulse-legal/v2x-flasher/)

## Firmware aufspielen

Du brauchst nur einen Rechner mit Chrome oder Edge und ein USB-Datenkabel.

1. Board anstecken.
2. [Flash-Seite](https://uheine.github.io/journeypulse-legal/v2x-flasher/) öffnen und auf „Firmware installieren“ tippen.
3. Den seriellen Port wählen und warten, bis der Vorgang fertig ist.

Danach meldet sich das Board per Bluetooth als **ITS**. Koppeln musst du es nicht in den iPhone-Einstellungen.

## In der App einrichten

1. Den Empfänger im Auto an Strom anschließen.
2. In JourneyPulse unter **Einstellungen → Beta → V2X-Empfänger** auf **Aktiviert** schalten.
3. Den Bluetooth-Zugriff erlauben.
4. Unter den Warnungs-Einstellungen müssen die Gefahrenwarnungen eingeschaltet sein.

Die App sucht den Empfänger nur im Auto. Vorher steht bei „Verbindung“ der Text „Wartet auf Autofahrt“. Sobald er verbunden ist, zählen **Stationen** und **Frames** hoch.

## Was gewarnt wird

| Warnung | Wann | Ab |
|---|---|---|
| Gefahrenmeldung (Unfall, Hindernis, Stau, Baustelle, Panne) | ein Fahrzeug oder eine Anlage sendet sie | 4.982 (Build 4) |
| Stauende | mindestens zwei Fahrzeuge bis 600 m voraus in deiner Richtung fahren unter 40 km/h | nächster Beta-Build |
| Stehendes Fahrzeug | ein Sender bis 600 m voraus steht | nächster Beta-Build |
| Einsatzfahrzeug | Blaulicht oder Martinshorn wird gemeldet, bis 500 m in jeder Richtung | nächster Beta-Build |

Stauende und stehendes Fahrzeug meldet die App nur, wenn du mindestens 60 km/h fährst. Jede Warnung wird höchstens einmal pro Minute wiederholt.

## Was du erwarten kannst

In Deutschland senden bisher wenige Fahrzeuge, meist neuere. Gefahrenmeldungen sind selten, häufiger kommen reine Positionsmeldungen an. Die Reichweite beträgt oft nur einige hundert Meter. Keine Warnung heißt deshalb nicht, dass die Strecke frei ist.

## Probleme

- **Keine Verbindung:** Hat das Board Strom? Ist Bluetooth an und für JourneyPulse erlaubt?
- **Verbunden, aber 0 Frames:** Wahrscheinlich sendet niemand in der Nähe. Prüfe auch die Antenne und ihren Platz, am besten nahe der Frontscheibe.
- **Musik setzt aus:** Der Empfänger teilt sich im iPhone das Bluetooth mit der Musik. Spiele die aktuelle Firmware auf. Hilft das nicht, schalte den Empfänger in der App aus.

## Mitschnitt und Datenschutz

Unter dem Schalter kannst du einen Mitschnitt aufzeichnen und teilen. Er enthält die empfangenen Rohdaten samt den Kennungen der Sender und deine Position. Er bleibt auf dem iPhone, bis du ihn selbst teilst.
