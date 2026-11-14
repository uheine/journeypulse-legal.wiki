# Privacy

🇩🇪 [Deutsche Version](Datenschutz)

Short version for users: **Your trips, places and movement data are stored locally on your device.** JourneyPulse has no user account and does not pass tracking, location or motion data to third parties.

The binding statement is the [privacy policy](https://uheine.github.io/journeypulse-legal/datenschutz.html) (in German). You can also reach it in the app under *Settings → App → Guide & Info → About JourneyPulse → Privacy*. This page only summarises it.

## What is stored where?

| Data | Location |
|---|---|
| Trips, route points, stops | Local database (SQLite) on the iPhone |
| Saved and automatically detected places | Locally on the iPhone |
| Learned travel times ("personal routing") | Locally; no movement track leaves the device |
| Logbook, refuelling records, working times, OBD data | Locally on the iPhone |
| Vehicle file: documents, expenses, maintenance, tires, defects | Locally on the iPhone; text recognition and Apple Intelligence run on the device |
| Remembered parking spot, accident reports | Locally on the iPhone |
| Settings | Locally on the iPhone |
| Backup and export | Only when you deliberately start them |
| iCloud backup (all data, in your iCloud Drive) | Only when you back up |
| Feedback and reports | By email to the developer, only when you send them yourself. The feedback email includes the iOS version and device model. |
| Debug log | Local; goes to the developer only if you send it by email yourself. It can contain coordinates and place names. The developer keeps it until the reported bug is fixed. |

The camera is only used to scan fuel receipts and vehicle file documents and read them on the device, and to take parking and accident photos. The voice feature only processes what you say during voice start. Contacts are only used for name destinations and the favourite contact for "Share arrival time"; iOS only sends the message after you confirm, calendar events only for appointment reminders and only on the device.

## External services

For some features the app queries external services. The map areas or surrounding coordinates needed for the request are transmitted:

| Feature | Service |
|---|---|
| Routes and map view | Apple Maps (MapKit) |
| Travel time for appointment reminders (optional) | Apple Maps (MapKit), only start and destination coordinates or the event's location text — never the title or other event data |
| Hazards and nearby places from OpenStreetMap data | Overpass API (OpenStreetMap): overpass-api.de and the mirror servers kumi.systems and private.coffee |
| Motorway traffic reports | Autobahn GmbH des Bundes (open data) |
| Roadworks and events | Mobilithek (DATEX II) |
| Accident hotspots | Unfallatlas (ArcGIS) |
| Weather warnings on the route | Deutscher Wetterdienst (German Weather Service) |
| Frost alert in the departure coach (beta) | Open-Meteo, with a coordinate rounded to about 1 km |
| Free spaces in car parks at the destination (beta) | ParkAPI (ParkenDD), only when you tap the P button; the car parks of the city are requested, not your location. Car parks without live data come via the Overpass API |
| Recalls (beta) | Recall database of the German Federal Motor Transport Authority (KBA), only when you open it; it opens in the browser, the app only copies the VIN to the clipboard |
| Live traffic (optional) | HERE Traffic, only with [your own key](Optional-Services) |
| Fuel prices and stations (optional) | Tankerkönig, only with [your own key](Optional-Services) |
| Charging stations, also abroad (optional) | Open Charge Map, only with [your own key](Optional-Services); the map area is sent |
| Offline map data | Download from the address entered in the settings (default: public Hugging Face dataset) |
| Web search for an OBD fault code | Google, only when you tap the search; the fault code and vehicle name are sent, and the search opens in your browser |
| Donation outside the App Store | SumUp, only when you open a donation link in the wiki or on the website; the app itself does not contact SumUp |

The app only uses Google, ParkAPI and the KBA database when you tap them; Open-Meteo is not used once the frost alert is off. Every other source can be switched off under *Settings → Warnings* or by not using keys and downloads. With installed offline map data the app calculates routes, speed limit and lane guidance on the device.

## What you control yourself

- **Permissions** can be revoked in iOS at any time. See [Getting Started](Getting-Started).
- **Personal routing:** "Delete learned data" removes the learned times; the recorded trips are kept.
- **Export:** trips, places and all data can be saved as a file (see [Settings](Settings)).
- **MCP interface (Beta):** only enable it if you need it. It is reachable on the local network and only answers requests with the access token stored in the keychain. Don't share the token; you can renew it under *Settings*.

## Note on speed camera warnings

Please only use warnings about speed checks where it is legally permitted. You are responsible for this yourself.
