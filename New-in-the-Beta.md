# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to App Store version 4.980.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.980 (build 10) |
| **Latest released beta (TestFlight)** | 4.981 (build 12) |
| **In review at Apple** | 4.981 (build 12), will appear on the App Store after approval |
| **Currently in progress** | – |
| **Join the beta** | [TestFlight invitation](https://testflight.apple.com/join/vkbSn8rx) – open the link on your iPhone, the TestFlight app installs the beta |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

## Beta on TestFlight and in review: 4.981 (build 12)

- **Learn from my trips (build 12):** With **Record without gaps**, a "Stay" or "Home" section starts right after every trip. Until now that section cancelled the analysis, so the app only learned the travel times hours later in the background. Now they are in a few seconds after you arrive.
- **Turn instructions in CarPlay (build 11):** The bar with the magnifying glass hides after a few seconds without input. The turn instructions then move back to the very top. Tapping the map brings the magnifying glass back; the buttons on the right always stay visible.
- **CarPlay buttons (build 9):** The car symbol for vehicle status now sits at the bottom of the button bar on the right, where “Open on iPhone” used to be. At the top left it had pushed the turn instructions down. For an electric car the bottom button still opens the charging station search, and the car symbol then sits at the top right next to the magnifying glass.
- **“Cockpit” widget (build 8):** The small size shows one value of your choice: range, parking spot or this week's distance. The medium size shows all three and has a button that starts or stops recording.
- **Destination search in CarPlay (build 8):** There is a magnifying glass at the top of the map. Saved places appear as you type, and “Search for …” also finds addresses. The car symbol shows range, the next service and, with an OBD adapter, coolant temperature, battery voltage and fault codes.
- **Driving style trend (build 8):** In the Trips tab you see your ECO score week by week, the change from the previous week and the places you drive to most.
- **7-day low when refuelling (build 8):** Below the price, the list shows how many cents it is above the station's lowest price of the last seven days. The app needs at least three of its own price checks for that station.
- **Shortcuts (build 8):** “Navigate to saved place” lets you pick one of your places. “Set purpose of last trip” logs the last trip as business, private or commute.
- **Places (build 8):** When you open it, the app gets a fresh position so address and distances are correct. The category picker no longer jumps back.
- **Faster and more economical (build 8):** Long trips open faster because the map only draws as many points as you can see. The fuel station list checks opening hours more sparingly. Notifications appear in English when the system language is English.
- **No phantom trip in the car park (build 7):** Walking around a car park no longer logs a short phantom trip. Inaccurate GPS points showing high speed no longer start a trip.
- **Beacon dropout at a junction (build 7):** If the phone briefly loses the vehicle beacon at a junction, the trip is no longer cut into trip, stay and trip. The app now waits for two minutes at a standstill before it ends the trip. The end time is still correct.
- **Parking mode indoors (build 7):** At home and in car parks, location tracking again switches to the economical parking mode after about five minutes. Inaccurate points from inside the house used to keep it at full accuracy for half an hour or more.
- **Parking with navigation (build 6):** If you park slowly and switch off the ignition, your position no longer creeps along the route. The app used to take this for a tunnel. Without an OBD adapter it now only keeps estimating the position in a tunnel above about 20 km/h; with an adapter the vehicle's speed decides, as before.
- **No trip start from GPS glitches (build 5):** If GPS briefly jumps to motorway speed as you leave a building, no new trip starts any more. Until now this could start a trip in the car park while the car was still standing. Only precise positions count now, and they have to agree over several seconds.
- **Appointment reminders (build 5):** If Apple Maps finds no route to an appointment's location, the app waits three hours before asking again. Until then it works with an estimate. Before, the request went out roughly every hour, even at night.
- **Gap-free recording (build 4):** A short stop, say at a petrol station, now starts exactly where the trip ended. Previously the minutes in between were lost and the stop showed up as just a few seconds. If your phone moves away from the vehicle beacon at home, the "Home" section now stays in one piece.
- **Navigation ends when you park (build 3):** If the trip ends up to 300 m before the destination – for example in the company car park next to the destination point – the destination counts as reached and guidance ends. Previously it kept running, recalculated in the car park and tried to make announcements.
- **Lower battery use (build 2):** When the app is open without a trip running, it only locates as precisely as needed. Map, warnings and automatic trip start work as before.
- **Trip duration in the Live Activity (build 2):** On the Lock Screen and in the Dynamic Island the trip duration now counts up to the second (e.g. "0:42:17") without the app having to wake up for it.
- **Voice dialog in English (build 2):** With an English announcement voice, the app asks for the destination in English and understands English answers ("Take me to …").
- **Driving abroad (build 2):** The country rules are now also available in English.
- **Height, width and weight limits (build 2):** Areas not driven for a year are removed from the cache. The iCloud backup leaves the cache out; it is reloaded when needed.
- **Low-emission zones (build 2):** Outlines updated from OpenStreetMap (including Grand Paris, Rouen, Ávila).
- **iCloud backup for all data:** Parking photos, accident report photos and the OBD fault log are now backed up too. Offline maps and charging station data can be downloaded again at any time and are left out. Backups still only happen when you start one in Settings. A new backup replaces the previous one.
- **Restore on first launch:** If there is a backup in iCloud after a reinstall, onboarding offers to restore it right after the welcome screen and shows its date and number of trips. Afterwards the feature questions are skipped; you are only asked for the permissions the new device is missing (location, notifications, motion, and if needed Bluetooth, calendar, voice and contacts) and for the offline maps.
- **Fixed:** After a restore, settings, parking spot, accident reports and fault log are up to date immediately. Previously a later change could overwrite some restored settings with the old values.
- **GPX export:** Very long trips need much less memory when exported.
- **English interface:** missing texts in tire capture, workshop invoices and the parking timer added.
- **Height, width and weight limit warnings:** With a camper van or trailer and a height, width or weight entered, the app warns with a banner and announcement about underpasses, narrow passages and bridges your vehicle does not fit – with and without navigation, also in CarPlay. The data comes from OpenStreetMap; offline the app warns from areas already loaded and from the route preloaded when navigation starts. Switch under *Settings → Vehicle & route options*. Details: [Navigation](Navigation-Guide#on-the-road-by-car-beta).
- **Motorway entry announcement:** When joining a motorway or expressway, navigation names the road and the direction, e.g. "Take the A7 towards Kassel".

What was new in 4.980 is in the App Store release notes.
