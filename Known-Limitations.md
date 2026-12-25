# Known Limitations

🇩🇪 [Deutsche Version](Bekannte-Einschränkungen)

This page openly lists what is not yet finished in JourneyPulse or not yet checked in the car. Status: version 4.982, after build 5.

> ⚠️ **Beta:** Some features have not yet been tested extensively in the car. They may change or occasionally be wrong.

## Not yet tested in the car

- **Warnings from vehicle messages (after build 5):** End of jam, stationary vehicle and emergency vehicle have only been checked with self-made data. Details: [V2X receiver](V2X-Receiver).
- **V2X receiver (beta, 4.982 build 4):** Warnings from ITS-G5 radio messages have not yet been checked on a device. An event only counts as over after ten minutes without a repeat.
- **Traffic sign recognition (beta, 4.982 build 1):** Right-of-way signs are recognised most reliably, other signs are missed more often; since this build, signs filling a lot of the picture are recognised less well. Not a substitute for reading the signs. The new model has not yet been checked in the car.
- **Cockpit widget, CarPlay destination search and new shortcuts (4.981 build 8):** Not yet checked on a device.
- **CarPlay vehicle status button (4.981 build 9):** Checked in the car, the button is in the right place.
- **Turn instructions in CarPlay (4.981 build 11):** Not yet checked in the car.
- **Learn from my trips (4.981 build 12):** Whether the analysis runs right after the trip with "Record without gaps" is not yet checked on a device.
- **Trip start without beacon (4.981 build 5):** On the road the app only detects a departure after a few seconds of precise GPS. With poor reception, for example when leaving a multi-storey car park, the trip therefore starts a little later. Not yet checked on a device.
- **Navigation ends when you park (4.981 build 3):** Guidance only ends once the app has detected the end of the trip (a few minutes standing still). If you park more than 300 m before the destination, end navigation by hand as before. Not yet checked on a device.
- **Height, width and weight limit warnings (4.981):** OpenStreetMap data is incomplete, especially for width limits. Without signal the app only warns in areas that were loaded before or preloaded as a route; in a completely new area the first warning only comes on the next pass. Warnings only apply to camper vans or trailers with dimensions entered. Not a substitute for reading the signs. Not yet checked on a device.
- **Motorway entry announcement (4.981):** Not yet checked at a real motorway entry.
- **Trip duration in the Live Activity (4.981 build 2):** The duration now counts up to the second; whether it fits cleanly in the Dynamic Island and on the Lock Screen is not yet checked on a device. The average speed shown there only updates again once you start moving.
- **English voice dialog (4.981 build 2):** Recognition and destination search in English are not yet checked on a device; place names may be recognised less well with English pronunciation.
- **Restore during onboarding (4.981 build 1):** The app looks for an iCloud backup while the welcome screen is shown. If you tap on very quickly or iCloud Drive is not ready yet, you won't be asked – you can still restore under *Settings → Data & Backup*. There is only ever the most recent backup, and it is only created manually. Offline maps are not backed up and are downloaded again after a restore. Not yet checked on a device.
- **Tires from photos (4.980 build 7):** Text recognition reads the raised lettering on the sidewall; with dirty, worn or obliquely photographed tires, values may be missing or wrong – please check before saving. Not yet checked extensively with real tires.
- **Departure coach (4.972 build 3):** Whether iOS starts the background run in time before departure depends on iOS and has not yet been checked on the device. The delay compares the Apple Maps driving time with your own trips; if you usually drive faster or slower than Apple calculates, you may get notices even without a traffic jam. Autobahn GmbH reports only cover motorways.
- **Leaner hazard updates (4.972 build 2):** Autobahn and Mobilithek reports are cached longer (motorway traffic reports at most 5 minutes, Mobilithek 10 minutes). The larger 2.5 km query radius can slow down the OpenStreetMap response. Whether speed cameras and traffic jams still appear in time has not yet been checked in the car.
- **Waypoints (4.94 build 8):** "Optimal route" sorts by straight-line distance, not real travel time; with detours around rivers or mountains another order may be faster. Waypoints exist on the iPhone only, not in CarPlay, and show only in the list, not on the map. While waypoints are active the app makes no fuel stop suggestion. Not tested on the device.
- **Location for Siri and vehicle beacon (4.94 build 3):** "Report hazard" and remembering the parking spot get a fresh location again; not yet confirmed on the device.
- **Limit announcements to the essentials (4.91 build 7):** On the motorway the exit is then only announced once shortly before; whether that's enough for changing lanes hasn't been tested.
- **Trips, stays and parking mode (4.981 build 7):** Only points accurate to 10 m count towards starting a trip, losing the beacon shortly after the last movement ends the trip only after two minutes at a standstill, and parking mode ignores inaccurate points from inside the house. Not yet checked in the car; in built-up streets with poor GPS, a trip without a beacon may be detected later.
- **Tunnels (4.981 build 6):** The estimate no longer kicks in when stationary and waits longer at low speed; since 4.92 (build 1) the slower of OBD and GPS speed decides. Without an OBD adapter, since 4.981 (build 6) the app only estimates above about 20 km/h. If you drive through a tunnel more slowly, say in a jam, your position stays put until GPS is back. Whether that's enough has to be shown on further trips.
- **Turning right-of-way:** In CarPlay the notice now stays put during short detection dropouts instead of flickering; this hasn't been checked in the car yet.

## Limits of tested features

These features have been checked on the device or in the car, but have known limits:

- **Vehicle file:** Extracted values are always just a suggestion – please check them before saving; uncertain fields are marked. Without Apple Intelligence the app relies on keywords and handles unusual layouts less well. Maintenance intervals are guide values; for the timing belt of the Audi A3 (AVU) there is deliberately no value because sources contradict each other – please enter it from the service book. Only one vehicle is managed. Documents are stored only on the device and in the iCloud backup, not in iCloud Drive.
- **Taking over from documents:** Maintenance items, tires, defects and repairs are recognized via keywords; unusual spellings may be missed. If the tire invoice states no season, the app assumes summer tires and marks this as "assumed". A defect counts as a duplicate only with the same document, same severity and same wording. The app also identifies the HU/AU fee line of a garage invoice via keywords; unusual descriptions may end up in the wrong category.
- **Remember parking spot:** Without a vehicle beacon, the remembered location depends on how precisely the app detects the end of the trip. The parking meter notification only appears away from your saved places.
- **Low-emission zones:** Zones come from OpenStreetMap; some German cities are missing there. Only the German sticker is evaluated – for zones abroad the app shows a hint instead of a verdict.
- **Driving abroad:** Country rules come without guarantee (as of 2026); after switching the app language, the English texts only appear once the app is restarted. Border detection uses simplified borders and only reports after two confirmations.
- **Parking garages:** Live occupancy is only available in cities with a parking guidance system in ParkAPI; CarPlay doesn't show parking garages yet.
- **Recalls:** The KBA offers no API – the app opens the database but doesn't check by itself.
- **Trip and stay without a beacon:** The thresholds are 15 km/h and five minutes without driving speed. Cycling briskly may produce a "trip"; a long standstill in a jam with the engine off can split the trip.
- **Daily summary:** The texts in the day view are German only. The distance per mode of transport follows the mode the history shows for the whole trip; mixed trips count entirely towards it.
- **Assistant and setup:** Matching with Apple Intelligence can be wrong and is therefore marked as a guess. Without Apple Intelligence, the assistant only recognises known keywords, and setup starts directly with the questions.
- **Audio output profiles:** How well "iPhone speaker" takes effect with CarPlay connected, how long a pause your hands-free system needs and whether it keeps the connection open while silence is playing depends on the vehicle. If the beginning of an announcement is cut off, increase the pause.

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
- DACH, the USA, Thailand and Tunisia are available; outside these areas Apple Maps calculates the route. The sets for the USA (around 19 GB) and Thailand (around 1 GB) have not been tested on a device yet, and neither has left-hand traffic in Thailand.

See [Offline Maps](Offline-Maps).

## General

- Background recording needs "Always" location. Closing the app in the app switcher can restrict it. In iOS Low Power Mode the app records with slightly lower accuracy and queries warnings and OBD values less often.
- The **MCP interface** is beta. It is reachable on the local network but only answers requests with the access token. Don't share the token.
- Fuel prices require your own [Tankerkönig key](Optional-Services#tankerkönig-fuel-prices); the radius search is limited to 25 km on the server side.

## Reporting bugs

Via *Settings → App → Send feedback* or by email to apps@uheine.com. See also [FAQ](FAQ-en).
