# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to App Store version 4.94.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.94 |
| **Latest released beta (TestFlight)** | 4.972 (build 1) |
| **In review at Apple** | 4.971 (build 3), will appear on the App Store after approval |
| **Currently in progress** | various optimizations based on feedback |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

## Beta on TestFlight: 4.972 (build 1)

This build has been released as a beta on TestFlight and includes everything from 4.971 (build 3). Focus: optimizations and responses to your feedback.

- **Search bars:** In **Places** and **Settings** the search bar sits right below the title. You no longer have to pull the list down first.
- **Silent switch:** Under Settings → Audio output, the new "Respect silent switch" toggle decides whether announcements and warning sounds from the iPhone speaker stay quiet while the iPhone is muted. Over CarPlay, Bluetooth or headphones they remain audible and music is still lowered. It is off by default, as before. Details: [Settings](Settings).

## In review at Apple: 4.971 (build 3)

This build was released as a beta on TestFlight and has been submitted to Apple for review. After approval it will become the new App Store version. It includes everything from 4.971 (builds 1 and 2), replaces the previously submitted 4.961 (build 6) and fixes bugs found in it. In-app purchase donations will also only be available after approval.

For 4.971 (build 3):

- **Daily summary:** In the history, each day starts with a row showing the number of trips, distance and travel time. The day view lists stays, the time span on the move and the distance per mode of transport and a daily ECO rating across all car trips, followed by the summary of each trip. Details: [Recording Trips](Recording-Trips).

For 4.971 (build 2):

- **Charging stations:** For stations from Open Charge Map, the detail view shows the data provider and license in a new "Data source" section.
- **Data source notes:** The details on HERE and Open Charge Map are up to date. HERE requires payment details for the account, and usage above the monthly free allowance costs money. Open Charge Map uses CC BY 4.0 for community data and the respective provider's license for imported data.
- **Dialogs on the live map:** An internal error is fixed that occurred when closing the dialogs for POIs and waypoints and the waypoint list.

For 4.971 (build 1):

- **Intro:** The intro now asks one thing per screen and tells you what won't work if you decline. A "Next" button comes before the system dialogs.
- **Offline maps:** The download keeps running in the background, even if you switch apps or lock the iPhone. If you don't want to download maps during the intro, you confirm that explicitly. Details: [Offline Maps](Offline-Maps).
- **POIs on the live map:** POIs on the map and in the "nearby" list open a navigation dialog. During navigation, you can make the POI your next waypoint, and the leg is recalculated right away.
- **Live map returning to you:** The map now returns to your position after 60 instead of 15 seconds. A dedicated button brings it back immediately.
- **Voice:** The picker shows all voices installed on your iPhone, grouped by language, and plays a sample when you tap one. A short guide explains how to install more voices. Announcements follow the language of the voice.
- **History:** Slow car traffic no longer appears as cycling, including on trips already recorded.
- **Crash fixed:** The app crashed when requesting speech recognition.
- **Settings:** Hints and long picker rows are no longer cut off.
- **Apple Health:** The unused permission has been removed. The app reads no Health data.

For 4.962 (build 1):

- **Assistant:** Under *Settings › Ask the assistant*, describe a problem in your own words, such as "My battery drains quickly". It names the right steps and opens the setting directly. Keywords work on every device. If it finds none, Apple Intelligence helps where available. Your question stays on your device.
- **Setup:** *Settings › Start setup* configures the app to match how you use it through a few questions. With Apple Intelligence, a short description is enough to pre-fill the questions. You see every change first and only what you confirm is applied. You still set up speed camera warnings and home automation yourself.
- **Keep it simple:** The new switch hides technical sections from the list and from search: Tracking Profiles & Energy, Personal routing, Auto-POI maintenance, OBD adapter, MCP interface, and Maintenance & diagnostics. Their values stay in effect. It is on for new installations, while existing installations keep showing everything.

## Already in betas 4.95 to 4.961

Compared to 4.94 (build 7), betas 4.95 to 4.961 also brought the following.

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

For 4.961 (build 4):

- **Privacy details in the app bundle corrected.**

For 4.961 (build 5):

- **Support the app:** In the app, donations now use in-app purchases from Apple. They are voluntary and unlock nothing. SumUp now lives under [Support the App](Support-the-App) and on the website.
- **Sources & licenses:** New page under *About JourneyPulse*.

For 4.961 (build 6):

- **Permission text:** The local network text now also mentions the optional MCP interface.

What was new in 4.94 is listed in the release notes on the App Store.
