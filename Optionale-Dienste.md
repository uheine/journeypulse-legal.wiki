# Optionale Dienste

🇬🇧 [English version](Optional-Services)

JourneyPulse funktioniert ohne eigene Schlüssel. Drei Dienste kannst du zusätzlich einbinden. Dafür brauchst du jeweils ein eigenes Konto beim Anbieter und einen persönlichen Schlüssel (API-Key), den du in die App einträgst.

| Dienst | Was du damit bekommst | Kosten | Schlüssel beantragen |
|---|---|---|---|
| [Tankerkönig](#tankerkönig-spritpreise) | Spritpreise, Tankstellen in der Nähe, Tankstopp-Vorschläge | Kostenlos | [Registrierung](https://onboarding.tankerkoenig.de) |
| [Open Charge Map](#open-charge-map-ladesäulen-im-ausland) | Ladesäulen auch außerhalb Deutschlands | Kostenlos | [Konto anlegen](https://openchargemap.org/loginprovider/register) |
| [HERE Traffic](#here-traffic-live-verkehr) | Live-Verkehrsmeldungen als zusätzliche Warnquelle | Freimenge, darüber kostenpflichtig; **Zahlungsdaten nötig** | [Konto anlegen](https://platform.here.com/sign-up) |

Gut zu wissen:

- Die Konten und Bedingungen laufen direkt zwischen dir und dem Anbieter. JourneyPulse ist daran nicht beteiligt.
- Der Anbieter erhält bei jeder Abfrage deinen Schlüssel und deinen Standort oder den abgefragten Kartenausschnitt. Siehe [Datenschutz](Datenschutz).
- Gib deinen Schlüssel nicht weiter und veröffentliche ihn nicht.
- Beim Einfügen darauf achten, dass kein Leerzeichen mitkopiert wird.
- Zum Abschalten löschst du den Schlüssel einfach wieder aus dem Feld in der App.

Die Anleitungen geben den Stand der Anbieterseiten von Oktober 2026 wieder. Menüs und Bedingungen können sich dort ändern.

## Tankerkönig (Spritpreise)

**Das bringt es:** Die App belegt bei einer neuen Tankung den aktuellen Preis vor, zeigt [Tankstellen in der Nähe](Fahrten-aufzeichnen) mit Preisen und kann auf der Route günstige Tankstopps vorschlagen. Ohne Schlüssel trägst du Preise von Hand ein. Die Preise gelten für Tankstellen in Deutschland.

1. Öffne die **[Tankerkönig-Registrierung](https://onboarding.tankerkoenig.de)**.
2. Trage Vorname, Nachname und E-Mail-Adresse ein. Tankerkönig bittet um echte Namen.
3. Wähle als Kategorie **Smartphone-App**. Bei der Beschreibung kannst du „JourneyPulse“ angeben.
4. Stimme den Nutzungsbedingungen und der Datenschutzerklärung zu und sende das Formular ab.
5. Tankerkönig prüft die Anmeldung von Hand und schickt den Schlüssel danach **per E-Mail**. Das kann etwas dauern.
6. Öffne in JourneyPulse **Mehr → Tanken**, gehe zum Abschnitt **Tankerkönig-Preisabruf** und füge den Schlüssel bei **API-Key (optional)** ein.

**Zum Prüfen:** Öffne **Mehr → Tanken → Tankstellen in der Nähe**. Dort sollten nun Preise erscheinen.

Das solltest du wissen:

- Die Anmeldung ist für Beschäftigte der Mineralölbranche und deren Dienstleister nicht erlaubt.
- Falls die Anmeldung wegen Wartungsarbeiten nicht klappt, versuche es später noch einmal.
- Schlüssel verloren? Auf der **[Tankerkönig-API-Seite](https://creativecommons.tankerkoenig.de)** kannst du ihn dir unter „API-Key vergessen“ erneut zusenden lassen. Beantrage keinen zweiten Schlüssel, ohne vorher mit Tankerkönig zu sprechen.
- Die Umkreissuche ist beim Anbieter auf 25 km begrenzt.

## Open Charge Map (Ladesäulen im Ausland)

**Das bringt es:** Für Deutschland nutzt die App das Ladesäulenregister der Bundesnetzagentur, das du ohne Schlüssel herunterladen kannst. Mit dem Schlüssel ergänzt die App die Umkreissuche um Ladesäulen aus Open Charge Map und findet bei der Routenplanung auch Ladesäulen im Ausland.

1. **[Lege ein Konto bei Open Charge Map an](https://openchargemap.org/loginprovider/register)**. Falls du schon eines hast, **[melde dich an](https://openchargemap.org/profile)**.
2. Wähle im Profilmenü **my apps**.
3. Wähle **Register An Application** und gib einen Namen an, zum Beispiel „JourneyPulse privat“.
4. Kopiere den angezeigten API-Key.
5. Öffne in JourneyPulse **Einstellungen → E-Auto & Laden**, gehe zu **Ladesäulen-Daten** und füge den Schlüssel bei **OpenChargeMap-API-Key (optional)** ein.

**Zum Prüfen:** Öffne **Mehr → Tanken → Ladesäulen in der Nähe**. Dort sollten nun auch Einträge aus Open Charge Map erscheinen.

Die Angaben stammen aus der Community oder werden von anderen Anbietern importiert. Ab 4.971 (Build 2) nennt die Detailansicht einer Säule unter „Datenquelle“ den Anbieter und die Lizenz. Ob eine Säule gerade frei oder belegt ist, zeigt die App noch nicht an. Mehr dazu in der **[API-Dokumentation](https://openchargemap.org/develop/api)** von Open Charge Map.

## HERE Traffic (Live-Verkehr)

**Das bringt es:** HERE liefert Live-Verkehrsmeldungen als zusätzliche Quelle für deine [Warnungen](Warnungen).

> **Vor der Anmeldung lesen:** HERE verlangt für das Konto Zahlungsdaten. Innerhalb der monatlichen Freimenge fallen laut HERE keine Kosten an, darüber schon. Die aktuelle Freimenge steht in der **[HERE-Preisübersicht](https://platform.here.com/pricing)**. Die App begrenzt deine Kosten nicht. Behalte den Verbrauch deshalb im HERE-Konto im Blick. Wer keine Zahlungsdaten hinterlegen möchte, lässt diesen Dienst aus: Die Autobahn GmbH liefert Baustellen, Sperrungen und Verkehrsmeldungen auf Bundesautobahnen ohne Schlüssel.

1. **[Lege ein Konto auf der HERE-Plattform an](https://platform.here.com/sign-up)** und hinterlege dort deine Rechnungs- und Zahlungsdaten.
2. Öffne den **[Access Manager](https://platform.here.com/access/apps)**.
3. Wähle im Tab **Apps** den Punkt **Register new app**, gib einen Namen an und bestätige mit **Register**.
4. Wähle die neue App aus und öffne den Tab **Credentials**.
5. Wähle **API Keys → Create API key** und kopiere den Schlüssel.
6. Öffne in JourneyPulse **Einstellungen → Warnungen & Töne → Datenquellen & Filter**.
7. Schalte unter **Quellen** die Option **HERE Traffic (Live) aktiv** ein und füge den Schlüssel in das Feld darunter ein.

**Zum Prüfen:** Die App zeigt bei einem falschen Schlüssel **keine Fehlermeldung**. Es kommen dann einfach keine Meldungen von HERE. Bleiben sie aus, prüfe den Schlüssel und ob im HERE-Konto Abfragen ankommen.

Falls dein Schlüssel einmal in falsche Hände gerät, erstelle im selben Tab einen neuen, trage ihn in der App ein und lösche den alten. Mehr dazu in der **[HERE-Dokumentation zu API-Keys](https://docs.here.com/identity-and-access-management/docs/plat-using-apikeys)**.

## Und die anderen Datenquellen?

Overpass, Unfallatlas und Autobahn GmbH brauchen keinen Schlüssel. Die Mobilithek arbeitet nicht mit einem Schlüssel, sondern mit Feed-Adressen, die du selbst eintragen musst. Siehe [Warnungen](Warnungen).
