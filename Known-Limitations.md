# Known Limitations

🇩🇪 [Deutsche Version](Bekannte-Einschränkungen)

This page openly lists what is not yet finished in JourneyPulse or not yet checked in the car. Status: version 4.980 (build 7).

> ⚠️ **Beta:** The following features are new and not yet tested extensively in the car. They may change or occasionally be wrong.

## New and not yet tested (beta)

New in 4.980 (builds 6 and 7), not yet tested on the device:

- **Tires from photos:** Text recognition reads the raised lettering on the sidewall; with dirty, worn or obliquely photographed tires, values may be missing or wrong – please check before saving. Not yet checked on the device with real tires.
- **Inspection fee separated:** The app identifies the HU/AU fee line of a garage invoice via keywords; unusual descriptions may end up in the wrong category.

New in 4.980 (builds 3 and 4), not yet tested on the device:

- **Taking over from documents:** Maintenance items, tires, defects and repairs are recognized via keywords in the invoice line items and the inspection report; unusual spellings may be missed. If the tire invoice states no season, the app assumes summer tires and marks this as "assumed". A defect counts as a duplicate only with the same document, same severity and same wording. Not yet checked on the device with real invoices and inspection reports.

New in 4.980 (build 2), not yet tested in the car:

- **Remember parking spot:** Without a vehicle beacon, the remembered location depends on how precisely the app detects the end of the trip. The parking meter notification only appears away from your saved places. Not yet checked on the device.
- **Vehicle profiles:** Camper (truck) and motorcycle routing haven't been checked on real roads with the offline map data yet.
- **Low-emission zones:** Zones come from OpenStreetMap; some German cities are missing there. Only the German sticker is evaluated – for zones abroad the app shows a hint instead of a verdict.
- **Driving abroad:** Country rules come without guarantee (as of 2026) and are in German only. Border detection uses simplified borders and only reports after two confirmations.
- **Parking garages:** Live occupancy is only available in cities with a parking guidance system in ParkAPI; CarPlay doesn't show parking garages yet.
- **Recalls:** The KBA offers no API – the app opens the database but doesn't check by itself.

New in 4.972 and 4.980 (build 1):

- **Vehicle file (4.980 build 1):** Scanning, reading and categorization have not yet been tested on the device with real invoices and inspection reports. Extracted values are always just a suggestion – please check them before saving; uncertain fields are marked. Without Apple Intelligence the app relies on keywords and handles unusual layouts less well. Maintenance intervals are guide values; for the timing belt of the Audi A3 (AVU) there is deliberately no value because sources contradict each other – please enter it from the service book. Only one vehicle is managed. Documents are stored only on the device and in the iCloud backup, not in iCloud Drive.
- **Departure coach (4.972 build 3):** Whether iOS starts the background run in time before departure depends on iOS and has not yet been checked on the device. The delay compares the Apple Maps driving time with your own trips; if you usually drive faster or slower than Apple calculates, you may get notices even without a traffic jam. Autobahn GmbH reports only cover motorways.
- **Leaner hazard updates (4.972 build 2):** Autobahn and Mobilithek reports are cached longer (motorway traffic reports at most 5 minutes, Mobilithek 10 minutes). The larger 2.5 km query radius can slow down the OpenStreetMap response. Whether speed cameras and traffic jams still appear in time has not yet been checked in the car.

New in 4.961 to 4.971, not yet fully tested:

- **Trip and stay on the road without a beacon (since 4.961 build 3):** The thresholds (15 km/h, five minutes without driving speed) are derived from a debug log and not yet tested in the car. Cycling briskly may produce a "trip"; a long standstill in a jam with the engine off can split the trip.
- **Daily summary (4.971 build 3):** The texts in the day view are German only. The distance per mode of transport follows the mode the history shows for the whole trip; mixed trips count entirely towards it. Not tested on the device.
- **Assistant and setup:** Matching with Apple Intelligence can be wrong and is therefore marked as a guess. Without Apple Intelligence, the assistant only recognises known keywords, and setup starts directly with the questions.

New in 4.94 (builds 4 to 7), not yet tested in the car:

- **Audio output profiles:** How well "iPhone speaker" takes effect with CarPlay connected, and how long a pause your hands-free system needs, depends on the vehicle. If the beginning of an announcement is cut off, increase the pause.
- **Silence during the hands-free pause:** Whether your hands-free system keeps the connection open while silence is playing depends on the vehicle and has to prove itself on a drive.
- **Waypoints (build 8):** "Optimal route" sorts by straight-line distance, not real travel time; with detours around rivers or mountains another order may be faster. Waypoints exist on the iPhone only, not in CarPlay, and show only in the list, not on the map. While waypoints are active the app makes no fuel stop suggestion. Not tested on the device.

New in 4.94 (build 3), not yet tested in the car:

- **Parking mode:** After five minutes stationary during a recording the app switches off GPS and wakes it again via motion detection. How quickly that kicks in when driving off and whether a piece of route is missing at the start has to be shown on a trip.
- **Location for Siri and vehicle beacon:** "Report hazard" and remembering the parking spot get a fresh location again; not yet confirmed on the device.

New in 4.91 (build 7) and 4.92 (build 1), not yet fully tested in the car:

- **Limit announcements to the essentials:** The switch is new. On the motorway the exit is then only announced once shortly before; whether that's enough for changing lanes hasn't been tested.
- **Tunnels:** The estimate no longer kicks in when stationary and waits longer at low speed. On a trip with build 7 it briefly kicked in once more when braking in an industrial area, because the OBD speed lags behind GPS; since 4.92 (build 1) the slower of the two decides. Whether that's enough has to be shown on further trips.
- **Turning right-of-way:** The notice flickered in CarPlay every second. It now stays put during short detection dropouts; this hasn't been checked in the car yet.

> ℹ️ **Developed without an EV:** I do not own an electric car myself and therefore cannot test the EV features live. I rely on your feedback: please report anything unusual and send the debug logs (Settings → Maintenance & Debug, enable "Verbose debug logs", take a drive, send the log by mail).

- **Electric vehicle and charge planning:** Planner, charging time and search are covered by automated tests but have not yet been driven with a real EV. Consumption and charging curves in the model list are guide values. Charger availability (free/occupied) is still missing. While you charge at a station, the remaining charging time no longer counts towards the arrival time. Only a few vehicles report the battery level via OBD (PID 5B).

## CarPlay

- A motorway on-ramp is sometimes announced as "turn left/right/left" instead of "follow the on-ramp".
- iOS determines the width of the turn display. The app can't change it.

See [CarPlay](CarPlay-Guide).

## OBD

- The profile for **vLinker FS/MS** has not yet been checked with real hardware.
- Access to further control units of older vehicles (K-Line) is **in progress** and not yet usable.
- Plain-text fault code descriptions: the database of descriptions is still being extended.

See [OBD](OBD-Guide).

## Offline maps

- The tile set for DACH is around **6.6 GB**. The download keeps running in the background and waits when no suitable network is available; it only uses cellular if you switch that on.
- Without tiles there is no offline routing, no speed limit, no lane guidance and no personal routing.
- DACH and Tunisia are available; outside these areas Apple Maps calculates the route.

See [Offline Maps](Offline-Maps).

## General

- Background recording needs "Always" location. Closing the app in the app switcher can restrict it. In iOS Low Power Mode the app records with slightly lower accuracy and queries warnings and OBD values less often.
- The **MCP interface** is beta. It is reachable on the local network but only answers requests with the access token. Don't share the token.
- Fuel prices require your own [Tankerkönig key](Optional-Services#tankerkönig-fuel-prices); the radius search is limited to 25 km on the server side.

## Reporting bugs

Via *Settings → App → Send feedback* or by email to apps@uheine.com. See also [FAQ](FAQ-en).
