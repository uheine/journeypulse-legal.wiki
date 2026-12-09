# Neu in der Beta

🇬🇧 [English version](New-in-the-Beta)

Diese Seite listet, was sich gegenüber der App-Store-Version 4.980 geändert hat.

| | Version |
|---|---|
| **Im [App Store](https://apps.apple.com/de/app/journeypulse/id6749818889)** | 4.980 (Build 10) |
| **Letzte veröffentlichte Beta (TestFlight)** | 4.981 (Build 12) |
| **Zur Prüfung bei Apple** | 4.981 (Build 12), erscheint nach der Freigabe im App Store |
| **Aktuell in Arbeit** | – |
| **Beta mitmachen** | [TestFlight-Einladung](https://testflight.apple.com/join/vkbSn8rx) – Link auf dem iPhone öffnen, die App TestFlight installiert die Beta |

> ⚠️ **Beta:** Diese Änderungen sind noch nicht ausgiebig im Fahrzeug erprobt. Sie können sich bis zur Veröffentlichung ändern.

## Beta in TestFlight und zur Prüfung: 4.981 (Build 12)

- **Aus meinen Fahrten lernen (Build 12):** Mit **Lückenlos aufzeichnen** beginnt nach jeder Fahrt sofort der Abschnitt „Aufenthalt“ oder „Zuhause“. Der hat die Auswertung bisher abgebrochen, und die App lernte die Fahrzeiten erst Stunden später im Hintergrund. Jetzt sind sie wenige Sekunden nach dem Ankommen drin.
- **Abbiegeanzeige in CarPlay (Build 11):** Die Leiste mit der Lupe blendet sich nach ein paar Sekunden ohne Bedienung aus. Dann steht die Abbiegeanzeige wieder ganz oben. Ein Tipp auf die Karte holt die Lupe zurück, die Knöpfe rechts bleiben immer stehen.
- **CarPlay-Knöpfe (Build 9):** Das Autosymbol für den Fahrzeugstatus sitzt jetzt unten in der rechten Knopfleiste, wo vorher „Auf iPhone öffnen“ war. Oben links hatte es die Abbiegeanzeige nach unten geschoben. Beim E-Auto öffnet der untere Knopf weiter die Ladesäulensuche, das Autosymbol steht dann oben rechts neben der Lupe.
- **Widget „Cockpit“ (Build 8):** Klein zeigt es einen Wert deiner Wahl: Reichweite, Parkplatz oder die Kilometer dieser Woche. Mittelgroß zeigt es alle drei und hat einen Knopf, der die Aufzeichnung startet oder beendet.
- **Zielsuche in CarPlay (Build 8):** Oben auf der Karte gibt es eine Lupe. Gespeicherte Orte erscheinen schon beim Tippen, über „… suchen“ findet die App auch Adressen. Das Autosymbol zeigt Reichweite, die nächste Wartung und, mit OBD-Adapter, Kühlmitteltemperatur, Bordspannung und Fehlercodes.
- **Fahrstil-Verlauf (Build 8):** Im Tab Fahrten steht der ECO-Wert Woche für Woche, dazu der Vergleich zur Vorwoche und die Orte, die du am häufigsten anfährst.
- **7-Tage-Tief beim Tanken (Build 8):** Unter dem Preis steht, wie viele Cent er über dem Tiefstpreis der Tankstelle aus den letzten sieben Tagen liegt. Dafür braucht die App mindestens drei eigene Abfragen der Tankstelle.
- **Kurzbefehle (Build 8):** „Zu gespeichertem Ort navigieren“ lässt dich einen deiner Orte auswählen. „Zweck der letzten Fahrt festlegen“ trägt die letzte Fahrt als dienstlich, privat oder Arbeitsweg ins Fahrtenbuch ein.
- **Orte (Build 8):** Beim Öffnen holt die App eine frische Position, damit Adresse und Entfernungen stimmen. Die Kategorie-Auswahl springt nicht mehr zurück.
- **Schneller und sparsamer (Build 8):** Lange Fahrten öffnen sich schneller, weil die Karte nur so viele Punkte zeichnet, wie man sieht. Die Tankstellenliste fragt Öffnungszeiten sparsamer ab. Benachrichtigungen erscheinen bei englischer Systemsprache auf Englisch.
- **Keine Scheinfahrt auf dem Parkplatz (Build 7):** Wer auf einem Parkplatz umhergeht, bekommt keine kurze Scheinfahrt mehr eingetragen. Ungenaue GPS-Punkte mit hohem Tempo starten keine Fahrt mehr.
- **Beacon-Aussetzer an der Kreuzung (Build 7):** Verliert das Telefon das Fahrzeug-Beacon kurz an einer Kreuzung, wird die Fahrt nicht mehr in Fahrt, Aufenthalt und Fahrt zerteilt. Die App wartet zwei Minuten Stillstand ab, bevor sie die Fahrt beendet. Die Endzeit stimmt trotzdem.
- **Parkmodus im Haus (Build 7):** Zu Hause und auf dem Parkplatz schaltet die Ortung wieder nach etwa fünf Minuten in den sparsamen Parkmodus. Ungenaue Punkte aus dem Haus hielten sie bisher oft eine halbe Stunde und länger auf voller Genauigkeit.
- **Einparken mit Navigation (Build 6):** Wer langsam einparkt und die Zündung ausschaltet, sieht seine Position nicht mehr ein Stück die Route entlangwandern. Die App hielt das bisher für eine Tunnelfahrt. Ohne OBD-Adapter rechnet sie die Position im Tunnel jetzt erst ab etwa 20 km/h weiter; mit Adapter entscheidet wie bisher das Tempo des Fahrzeugs.
- **Kein Fahrtstart durch GPS-Ausreißer (Build 5):** Springt das GPS beim Verlassen eines Gebäudes kurz auf Autobahntempo, beginnt keine neue Fahrt mehr. Bisher konnte so eine Fahrt auf dem Parkplatz starten, obwohl das Auto noch stand. Jetzt zählen nur genaue Positionen, und sie müssen sich über mehrere Sekunden bestätigen.
- **Termin-Erinnerungen (Build 5):** Findet Apple Karten zu einem Terminort keine Route, fragt die App erst nach drei Stunden wieder nach. Bis dahin rechnet sie mit einer Schätzung. Vorher ging die Anfrage auch nachts etwa stündlich raus.
- **Lückenlose Aufzeichnung (Build 4):** Ein kurzer Halt, etwa an der Tankstelle, beginnt genau dort, wo die Fahrt endete. Bisher gingen die Minuten dazwischen verloren, und der Stopp erschien nur wenige Sekunden lang. Entfernt sich das Handy zu Hause vom Fahrzeug-Beacon, bleibt der Abschnitt „Zuhause“ jetzt in einem Stück.
- **Navigation endet beim Parken (Build 3):** Endet die Fahrt bis zu 300 m vor dem Ziel – etwa auf dem Firmenparkplatz neben dem Zielpunkt –, gilt das Ziel als erreicht und die Zielführung endet. Bisher lief sie weiter, rechnete auf dem Parkplatz neu und versuchte Ansagen.
- **Weniger Akkuverbrauch (Build 2):** Ist die App ohne laufende Fahrt geöffnet, ortet sie nur noch so genau wie nötig. Karte, Warnungen und automatischer Fahrtstart funktionieren wie gewohnt.
- **Fahrtdauer in der Live-Aktivität (Build 2):** Auf dem Sperrbildschirm und in der Dynamic Island läuft die Fahrtdauer jetzt sekundengenau mit (z. B. „0:42:17“), ohne dass die App dafür eigens aufwachen muss.
- **Sprachdialog auf Englisch (Build 2):** Ist die Ansagestimme englisch, fragt die App das Ziel auf Englisch und versteht die Antwort auf Englisch („Take me to …“).
- **Unterwegs im Ausland (Build 2):** Die Länderregeln gibt es jetzt auch auf Englisch.
- **Durchfahrtsgrenzen (Build 2):** Gegenden, die ein Jahr lang nicht befahren wurden, fallen aus dem Zwischenspeicher. Die iCloud-Sicherung lässt den Zwischenspeicher aus, er wird bei Bedarf neu geladen.
- **Umweltzonen (Build 2):** Umrisse aus OpenStreetMap aktualisiert (u. a. Grand Paris, Rouen, Ávila).
- **iCloud-Sicherung für alle Daten:** Parkplatzfotos, Fotos aus Unfallberichten und das OBD-Fehlerprotokoll werden jetzt mitgesichert. Offlinekarten und Ladesäulen-Daten lassen sich jederzeit neu laden und bleiben außen vor. Gesichert wird weiterhin nur, wenn du es in den Einstellungen startest. Eine neue Sicherung ersetzt die vorige.
- **Wiederherstellen beim ersten Start:** Liegt nach einer Neuinstallation eine Sicherung in iCloud, fragt das Onboarding gleich nach der Begrüßung, ob du sie wiederherstellen willst, und zeigt Datum und Anzahl der Fahrten. Danach entfallen die Fragen zu den Funktionen; abgefragt werden nur noch die Freigaben, die auf dem neuen Gerät fehlen (Standort, Mitteilungen, Bewegung, bei Bedarf Bluetooth, Kalender, Sprache und Kontakte), und die Offlinekarten.
- **Repariert:** Nach dem Wiederherstellen sind Einstellungen, Parkplatz, Unfallberichte und Fehlerprotokoll sofort aktuell. Bisher konnte eine spätere Änderung einzelne wiederhergestellte Einstellungen mit dem alten Stand überschreiben.
- **GPX-Export:** Sehr lange Fahrten brauchen beim Export deutlich weniger Speicher.
- **Englische Oberfläche:** fehlende Texte bei Reifenerfassung, Werkstattrechnung und Parkuhr ergänzt.
- **Warnung vor Durchfahrtsgrenzen:** Mit Wohnmobil oder Anhänger und eingetragener Höhe, Breite oder Gewicht warnt die App per Banner und Ansage vor Unterführungen, Engstellen und Brücken, die dein Fahrzeug nicht zulassen – mit und ohne Navigation, auch in CarPlay. Die Daten kommen aus OpenStreetMap; ohne Netz warnt die App aus bereits geladenen Gegenden und aus der beim Navigationsstart vorgeladenen Route. Schalter unter *Einstellungen → Fahrzeug & Routenoptionen*. Details: [Navigation](Navigation#unterwegs-mit-dem-auto-beta).
- **Ansage an Auffahrten:** Beim Auffahren auf Autobahn oder Schnellstraße nennt die Navigation die Straße und die Richtung, z. B. „Auf die A7 Richtung Kassel auffahren“.

Was in 4.980 neu war, steht in den Versionshinweisen im App Store.
