# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to the last released version: first what is currently being worked on, then what the latest beta brought.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.91 |
| **Latest released beta (TestFlight)** | 4.95 (build 9) |
| **In review at Apple** | 4.94 (build 7), will appear on the App Store after approval |
| **Currently in progress** | 4.961 (build 3) |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

## Currently in progress

For 4.96 (build 1):

> ℹ️ **Developed without an EV:** I do not own an electric car myself and therefore cannot test the EV features live. I rely on your feedback: please report anything unusual and send the debug logs (Settings → Maintenance & Debug, enable "Verbose debug logs", take a drive, send the log by mail).

- **Electric vehicle:** Under *Settings → EV & Charging*, mark the vehicle as electric and choose from 38 models (battery, consumption, charging curve) or create a custom profile. New in the list: Mercedes CLA 250+ EQ. The values are guide values; a consumption factor accounts for winter or a trailer.
- **Charging station search:** List or map with connectors, power and estimated charging time for your car, also in CarPlay. Based on the Bundesnetzagentur charging station register (one-time download of approx. 25 MB), optionally OpenChargeMap abroad with your own free key. Availability (free/occupied) is not available yet.
- **Charge planning:** When navigation starts, the app asks for the battery level and suggests one or more charging stops so that driving and charging together take as little time as possible while keeping the minimum battery level at chargers and destination. "Accept" turns the chargers into waypoints. On the way the battery level is estimated; if it deviates noticeably, a new plan is suggested.
- **Arrival time to the final destination:** With waypoints, following legs and charging times are included, in the banner, in CarPlay and in the Live Activity.
- **CarPlay:** With an electric vehicle, the charging button replaces the "Open on iPhone" button; the fuel stop planner is then off.

For 4.96 (build 2):

- **Charging station list stays put:** The list no longer jumps back to the top and the map no longer follows your position on every GPS update. A new search runs when you change the filters, pull down the list, or have driven more than 2 km.
- **"EV & Charging" settings:** Tapping anywhere in the section no longer opens the vehicle picker; the values next to the plus/minus buttons are fully readable again.

For 4.96 (build 3):

- **Charging station list stays calm while scrolling:** The list is no longer rebuilt in the background. The estimated charging time per station refers to the battery level at the time of the search. Opened via *Places → Charging*, the view no longer closes by itself; confirmed on the device.
- **Less load with an OBD adapter:** The status bar, map and CarPlay are no longer redrawn several times per second during live polling. The adapter log now only updates the diagnostics view. Not yet tested in the car.
- **Saved places:** The list only re-sorts by distance after 50 m of movement and no longer jumps on every GPS update.
- **Personal routing:** The background analysis is no longer postponed every time the app is opened and therefore runs regularly again.
- **Cleanup:** about 1,200 lines of unused code removed.

For 4.96 (build 4):

- **"Keep display on while tracking" works again:** After standing still for a while, park mode released the display lock, so the screen still turned off at home.
- **Fewer outliers at home:** The coarse Wi-Fi/cell location that ends park mode no longer enters the recording. No more jumps of 100 m or more and no phantom trips at home. Not yet confirmed on the device.
- **No kilometres while staying put:** When standing still, GPS noise within the location accuracy no longer counts as distance; a stay at home now shows a few metres instead of kilometres. Walking and driving are still counted in full. Trips already saved stay unchanged.
- **Honest HealthKit status:** *Settings → HealthKit* shows Denied / Not requested / Restricted instead of always "Enabled".

For 4.96 (build 5):

- **Clearer history:** Each row shows times and duration instead of the full date twice; distance, transport and purpose fit on one line. Trips are named after start and destination (e.g. "Home → Office") when both ends are at saved places; stays no longer show a means of transport.
- **Decimal format:** Distances follow the app language (21.83 km in English, 21,83 km in German), also in CarPlay and navigation.
- **Settings:** Search across all areas, several sections open at once, new order with the *Maintenance* area at the bottom. "Reset settings" asks first, voice output has its own screen, the display switch is directly visible.
- **Accessibility:** Fonts in the intro, voice start and language picker grow with your text size.

For 4.961 (build 1):

- **Other vehicle:** New switch under *More → Fuel*. While it is on, new trips and the current trip do not count towards odometer and consumption. Individual trips can be changed later in the trip details under “Logbook”.
- **Display during navigation:** “Keep display active” now applies throughout navigation, including with CarPlay. During plain recording with CarPlay, the iPhone display may still turn off.
- **Report hazards directly:** The orange warning button at the bottom left of the live map reports speed cameras, traffic jams, roadworks, closures and other hazards at your current position. Speed cameras can now also be reported in the Places tab under "Report hazard".

For 4.961 (build 2):

- **Roundabout with direction:** The announcement names the exit and the direction ("take the second exit at the roundabout towards …"). The icon shows the direction of travel anticlockwise, matching right-hand traffic.
- **History:** Trips are named after the correct start place again, even when the first track point lies some way past home. Longer trips no longer wrongly appear as "On foot".
- **Crash at launch fixed:** It affected “Keep display active” during navigation.
- **Settings:** Only one section is expanded at a time.
- **Percentages:** Battery levels in the EV section appear in the app language (German "80 %", English "80%").

For 4.961 (build 3):

- **Trip detection without a beacon:** On the road, gap-free recording now separates trips and stays from GPS and motion detection alone. As soon as you drive, a stay ends. If the vehicle stands still for five minutes and motion detection no longer reports a car, the trip becomes a stay; a traffic jam does not split the trip. The vehicle beacon is now just an optional improvement. The new trip starts at the parking spot of the stay, not only where driving speed was noticed.
- **More robust vehicle beacon:** A brief signal dropout while driving no longer ends the trip; only two minutes of standstill count as getting out. If the car drives off after standing for a while, the beacon is armed again.
- **History:** When a trip starts or ends at a "Home" section, the start or destination is now always Home, even if another saved place lies closer to the edge of the home area.
- **Record without gaps on by default:** On new installs the switch is on, so workdays with stops along the way appear completely as trips and stays. An existing setting stays unchanged.
- **Live map:** The hazard button sits on the right above the tab button, leaving room on the left for the speed limit.

## Latest released beta: 4.95 (build 9)

Compared to 4.94 (build 7), betas 4.95 (builds 1 to 9) brought the following.

For 4.95 (build 1):

- **Offline maps for multiple regions:** Instead of a single Germany tile set, each region now has its own set that can be downloaded, updated and deleted. Available are **DACH** (Germany, Austria, Switzerland, as one set for cross-border routes, approx. 6.6 GB) and **Tunisia** (approx. 170 MB); USA will follow. The app picks the right set automatically based on location and destination; outside all areas Apple Maps calculates the route. An already installed Germany set is kept and appears under DACH. Details: [Offline Maps](Offline-Maps). Not yet tested on the device.

For 4.95 (build 2):

- **Crash when analysing fixed:** "Analyze now" in personal routing crashed the app as soon as the DACH set was installed — the 6.6 GB file did not fit into the address space iOS grants an app by default. The app may now map large tile sets completely; this also affected offline routing, lane guidance and speed limits across DACH. Confirmed on the device.

For 4.95 (build 3):

- **Faster hazard fetching:** When the Overpass servers are down, the app no longer tries all of them in turn until they time out on every fetch; simultaneous fetches for the same area share one request.
- **More robust offline maps:** A damaged or incompletely downloaded tile archive is detected before opening instead of crashing the app.
- **Personal routing:** Trips under 300 m are skipped during analysis.

For 4.95 (build 4):

- **iCloud backup and restore:** Under *Settings*, "Back up to iCloud" stores trips with all points, places, logbook, working times, OBD data and all settings in your iCloud Drive; a new backup replaces the previous one. "Restore from iCloud" brings everything back after a reinstall or on a new iPhone; restart the app once afterwards. The previous iCloud sync is removed. Covered by automated tests, not yet tested on the device.
- **Settings:** When two buttons share a row, a tap now only triggers the one tapped. Previously, for example, "Update" in offline maps could open the delete prompt, or "Back up to iCloud" could open the restore.

For 4.95 (build 5):

- **Calmer recording at home:** With *Record without gaps*, no more tiny 0 m "trips" appear between the "Home" sections when the geofence or home beacon briefly reports leaving while the iPhone stays put. A trip now only starts once an accurate position is clearly outside the home radius. Not yet tested on the device.
- **AI trip summary:** factual style, numbers are taken over unchanged, no more invented details. Short walks count as a stay, visited places appear with their duration.
- **New logo animation** at launch; with "Reduce Motion" only a calm fade in and out. *Settings › About › View logo* plays it and lets you replay it.
- **Beacon UUIDs:** The UUID now sits directly below *Vehicle beacon* or *Home beacon* and only appears while that switch is on.

For 4.95 (build 6):

- **CarPlay reconnect:** If CarPlay disconnects and reconnects during a drive, announcements and music now carry on normally. Previously playback could stop after the first announcement.
- **Audio output profiles:** Under *Settings › Voice output › Audio output* there are two new profiles next to "Automatic" (as before): **iPhone speaker** always plays announcements from the iPhone, even with a car or headphones connected, with its own announcement volume. **Hands-free kit** uses the hands-free system's voice channel like a phone call; an adjustable pause (0–5 s) before each announcement gives the connection time so the beginning isn't lost.

For 4.95 (build 7):

- **Your own reports are kept and trigger warnings:** Speed cameras and hazards you report are now stored on the device and trigger warnings just like reports from other sources. Previously they were lost after a short while. Manage them under *Settings › Warnings › My reports*: switch them on or off, change type and note, or delete them. A reported traffic jam expires after two hours; right after reporting, your own report stays silent for five minutes. Reports are included in the iCloud backup and the JSON export.
- **New alert tones** for hazards and speed limits: easier to hear in the car, consistent loudness, shorter warning tone.
- **Hands-free kit:** During the pause before an announcement the app now plays silence. This keeps the connection open instead of dropping it before the announcement.
- **Settings › Warnings & tones:** Tapping "Data sources & filters", "My reports" or "Audio diagnostics" now opens only that page instead of all of them in turn.

For 4.95 (build 8):

- **Waypoints during navigation:** If you pick another place while navigating, the app asks whether it should become the **new destination** or a **waypoint**. With several waypoints you choose between **optimal route** (shortest total distance as the crow flies, the final destination stays last) and **manual order**. The button with the count in the navigation banner opens the list: move waypoints, swipe to delete, or "Sort optimally". The route is recalculated after a change; waypoints survive an app restart. iPhone only, not yet in CarPlay.

For 4.95 (build 9):

- **CarPlay: speedometer and speed limit react instantly:** Overlays are now redrawn only when a displayed value changes instead of every second. Speedometer and speed limit therefore react without delay, also in power saving mode. *Power saving mode* now only switches to the flat map.
- **CarPlay always starts with the map:** The choice between map and widget and "Choose mode when connecting" are gone. The compact control panel only appears if the car cannot display the map.
- **Clearer announcements:** Announcements now register as navigation prompts. Audiobooks and podcasts pause, music is lowered, and the car no longer treats the announcement as a secondary sound. Hazard warnings use the same voice as navigation. Tip: download the voice in "Premium" or "Enhanced" under *iOS Settings › Accessibility › Spoken Content*. The "Hands-free kit" profile sounds like a phone call for technical reasons; use "Automatic" in the car.
- **Less battery drain while navigating:** Hazard reports are reloaded by distance (about every 1.25 km, at the latest after one minute, never while standing) instead of every few seconds. Nearby-place search and address lookup pause while driving. With CarPlay connected the iPhone display may turn off, and the iPhone map runs flat and calmer. The speed limit is queried when entering the next road segment instead of every 3 seconds; the Live Activity updates at most every 10 seconds.
- **More accurate OBD consumption:** Mass air flow is read in every query round, RPM, engine load and throttle only every third round. The speed for the consumption distance comes from GPS; only with weak GPS (e.g. tunnels) does the app query it via OBD in every round. Query rounds are shorter and consumption samples denser. Short dropouts of up to 30 seconds are bridged with the mean of the neighbouring values instead of being missing from the average.

Not yet tested in the car.

## In review at Apple: 4.94 (build 7)

This build has been submitted to Apple for review and will become the new App Store version after approval.

Compared to App Store version 4.91, betas 4.92 to 4.94 brought the following:

### New features

- **CarPlay: "Save place":** The top button in the right-hand map bar saves the current location as a place. A short notice confirms the save or reports that no location is available.
- **CarPlay: one button for start and stop:** The icon shows what a tap does: end navigation, stop recording or start recording. The turn instruction is back at the top of the screen.
- **CarPlay: power saving mode (testing):** A new switch under *Settings → CarPlay* reduces the load on iPhone and CarPlay. The map is then flat instead of 3D, and overlays are no longer redrawn every second, only when something changes. It is off by default. It is still open whether warnings and instructions appear just as quickly in the car in power saving mode.
- **Appointment reminders from the calendar:** Events with a location in the next 48 hours get a departure reminder. The app estimates the travel time from the current location with a traffic forecast, plus a selectable time buffer. The notification arrives 5 to 60 minutes before the calculated departure, names the event, travel time and departure time, and opens the route overview to the event location when tapped. It is delivered as time sensitive and therefore also gets through with an active Focus.
  - All-day, cancelled and online-only events (Teams, Zoom, links, dial-in numbers) are skipped.
  - Calendar access is optional: in the intro or under *Settings → Navigation*. Events stay on the device; Apple Maps only receives start and destination for the travel time.
- **Parking mode:** When recording is running and the iPhone has been stationary for five minutes, the app locates only via Wi-Fi and cellular. GPS is then off, and the screen may lock again despite "Keep display on". As soon as you start walking or driving or the location changes noticeably, full accuracy applies again immediately, without interrupting the trip.
  - There is no parking mode during route guidance. It can be switched off together with "Automatic accuracy".
- **Working time straight from the notification:** Long-pressing "Start working time?" or "End working time?" offers "Start/end now", "Use arrival/departure" and "Ignore". A short tap opens the prompt in the app as before.

### Usability

- **Status bar:** The small icons at the top of the Live tab are easier to hit. End navigation, end trip and disconnect or connect OBD now also work with a tap, each with a confirmation. Long press still works as a shortcut.
- **Live tab:** When you return to the app it only jumps to the Live tab if a trip is running or navigation is active. If you were last in the settings, you stay there.
- **Banners by importance:** A warning, for example about a speed camera, no longer has to wait behind an info like "Trip started". More important banners immediately push aside less important ones; the pushed-aside banner reappears afterwards.
- **Navigation without a destination:** Instead of silently doing nothing, the app switches to the "Places" tab and points out that a destination must be chosen first.
- **Motion permission:** If the "Motion & Fitness" permission is missing, a notice with a direct link to the settings appears once per session.
- **Deleting trips:** Swipe to delete and "Delete all" now ask for confirmation.

### Fixes

- **Auto-POI:** During a stop while recording, no place was created automatically any more, because parking mode switches off location updates after five minutes. Now the auto-POI is created when parking mode starts, once the configured dwell time has been reached.
- **CarPlay dashboard:** The Live Activity there shows speed and the next hazard instead of a second maneuver arrow next to the navigation display.
- **Gaps in the recording:** If no locations arrived for a long time (over 60 seconds in the background, over 90 seconds in the foreground), the app was supposed to request a new location. That never happened; now it works.
- **Home automation:** The status of the location permission is detected correctly again. Previously the home automation could never be considered ready.
- **OBD diagnostics:** If writing or resetting a value fails (lock, expert mode, vehicle rolling, Face ID, verification afterwards), the app now names the reason instead of silently ignoring the error.
- **Live map:** The map computes less while driving, because OBD values and the hazard filter are no longer re-evaluated with every new location.
- **Live Activity:** After a night at one place, the trip duration when setting off showed the time since midnight (e.g. "7 h 44 min" instead of a quarter of an hour). This is fixed.
- **Tunnels:** Dead reckoning no longer briefly kicks in when braking without a tunnel. The longer waiting time of 8 seconds now applies as soon as OBD or GPS is below about 20 km/h.
- **Siri and vehicle beacon:** "Report hazard" via Siri and remembering the parking spot when leaving the vehicle get a fresh location again, instead of giving up after a few seconds without a result.

### English interface

- The intro with all permissions and the permissions overview in the settings are now available in English.
- The appointment reminder is also available in English.
- The "Weiter" button is called "Next" in English instead of "Further".

What was new in 4.91 can be found in the release notes on the App Store.
