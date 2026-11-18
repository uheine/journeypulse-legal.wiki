# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to App Store version 4.971.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.971 |
| **Latest released beta (TestFlight)** | 4.980 (build 10) |
| **In review at Apple** | 4.980 (build 10), will appear on the App Store after approval |
| **Currently in progress** | 4.981 (build 1), not yet on TestFlight |
| **Join the beta** | [TestFlight invitation](https://testflight.apple.com/join/vkbSn8rx) – open the link on your iPhone, the TestFlight app installs the beta |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

## In progress: 4.981 (build 1)

- **iCloud backup for all data:** Parking photos, accident report photos and the OBD fault log are now backed up too. Offline maps and charging station data can be downloaded again at any time and are left out. Backups still only happen when you start one in Settings. A new backup replaces the previous one.
- **Restore on first launch:** If there is a backup in iCloud after a reinstall, onboarding offers to restore it right after the welcome screen and shows its date and number of trips. Afterwards the feature questions are skipped; you are only asked for the permissions the new device is missing (location, notifications, motion, and if needed Bluetooth, calendar, voice and contacts) and for the offline maps.
- **Fixed:** After a restore, settings, parking spot, accident reports and fault log are up to date immediately. Previously a later change could overwrite some restored settings with the old values.
- **GPX export:** Very long trips need much less memory when exported.
- **English interface:** missing texts in tire capture, workshop invoices and the parking timer added.

## Beta on TestFlight and in review: 4.980 (build 10)

This build contains everything from builds 2 to 9 (builds 6 and 7 were not released separately).

- **Fixed (build 10):** “Motion & Fitness” and “Bluetooth” are no longer requested right at app launch, but only in the matching onboarding step. The “Location in the background” request now appears only after you confirm the explanation step with “Continue”.
- **Fixed (build 9):** Roadworks and closures from Autobahn GmbH now only apply within their announced time windows. Previously, for example, a night closure (7 pm–5 am) on the A7 near Hann. Münden was announced around the clock.
- **Fixed (build 8):** In a tire set, “From library” and “Choose 4 photos” open the photo picker exactly once again; previously it opened several times on top of itself and crashed.

- **Tires from photos:** In a tire set, take a photo of the sidewall for each wheel (FL, FR, RL, RR) or pick it from your photos – all four at once if you like. Manufacturer, model, size, DOT week and season are read and pre-filled; you enter the tread depth per wheel yourself. Details: [Vehicle File](Vehicle-File#history).
- **Differing wheels:** If a wheel differs from the rest of the set in size, model or DOT, it is marked. Warnings use the oldest tire and the lowest tread depth.
- **Inspection fee separated (build 6):** For a garage invoice that includes the main inspection, only the HU/AU fee counts as inspection; the other line items count as repair, service or tires – in the CSV export too, with VAT split proportionally. Invoices already filed are re-sorted once.
- **Receipt date (build 6):** Dates in the future, such as the next inspection or a due date, are no longer taken as the receipt date.
- **Fixed:** When entering a refuelling by hand, the field you are typing in is no longer overwritten automatically.

## 4.980 (build 5)

This build contains everything from builds 2 to 4. Invoices are read more accurately:

- **Parts and labor separated:** The “parts” and “labor” sections of a garage invoice are recognized. Subtotals such as “parts total” or “labor total” are no longer counted twice, and line and part numbers are dropped from the description.
- **Type per line item:** Each line item is parts, labor or other – changeable in the form; below the items you see the split, e.g. “Parts €166.00 · Labor €212.50”.
- **Photos and scans:** Description and amount of a table row are recognized together again – even on slightly tilted photos. Documents already filed are re-read once in the background.
- **More accurate amounts:** Part numbers are no longer taken as amounts. Line items are checked against the net amount; if the VAT line is missing, the app calculates it from the final and net amounts. Two-line descriptions are joined.
- **Invoice, not inspection report:** A garage invoice listing “Hauptuntersuchung” as a line item is no longer classified as an inspection report.
- **Expense form:** Type and maintenance item of a line item now sit on their own row.
- **Fixed:** Working time now starts when the trip ends instead of at the first GPS point within the work location's radius.

## 4.980 (build 4)

This build contains everything from builds 2 and 3 and fixes a crash: the “Found in this document” sheet could crash on opening when the vehicle file already contained inspection defects.

From build 3: Focus: the vehicle file now takes over what's in your documents. Details: [Vehicle File](Vehicle-File#taking-over-from-documents).

- **“Found in this document”:** After filing an invoice, tire invoice or inspection report, the app shows what it recognized – expense, completed maintenance items, tire set, inspection defects and repairs. Everything is preselected; nothing is saved until you confirm. For documents already filed: open the document → **Add to vehicle file**.
- **Maintenance plan:** Brake pads, brake discs, coolant, wheel changes, spark plugs and more are checked off from the invoice line items, with many more spellings recognized. A passed inspection report resets the HU; with significant defects the app reminds you of the re-inspection.
- **Tires:** Size, brand, DOT and season from the tire invoice. An existing set with the same size and season is updated, otherwise a new one is created; a wheel change records it as mounted.
- **Damage history:** Inspection defects straight from the report, repairs from invoices as entries for the component. Open defects on the same component can be marked as fixed at the same time.
- **No duplicates:** Defects and repairs are not added twice; existing duplicate defects and identical tire sets are cleaned up once at startup.

## 4.980 (build 2)

This build contains everything from build 1. Focus: everyday car features.

- **Remember parking spot:** After every drive the app remembers where the car is parked. Away from your saved places a notification offers a parking meter (30 min, 1 h, 2 h) and reminds you 10 minutes before it runs out. In the Live tab, “Your car” shows distance, note, level and photo and walks you there. Siri: “Where is my car with JourneyPulse”.
- **Share arrival time:** The paper plane in navigation opens a message “I'll be in … around 17:42” to your favorite contact (Settings → Navigation). iOS never sends messages without confirmation. To send automatically, use Shortcuts: automation “When CarPlay connects” → “Arrival time” (JourneyPulse) → “Send message”.
- **Parking at destination:** The P button in route overview and navigation lists parking garages within 1 km of the destination – with live free spaces in 25 German cities (ParkAPI), otherwise from OpenStreetMap. Tap one to route there.
- **Vehicle profiles:** Settings → Vehicle & route options: car, car with trailer, camper van or motorcycle. Campers above 3.5 t are routed using height, width, length and weight; with a trailer the app plans and warns using the combination's top speed (80 or 100 km/h).
- **Route options:** Avoid tolls, motorways and ferries – permanently in Settings or per trip in the options menu of the route overview.
- **Low-emission zones:** The route overview shows low-emission zones on the route and whether your sticker is sufficient. Enter the emission class under vehicle details in the vehicle file. Optionally the route avoids zones you may not enter; during navigation you get an announcement 2 km ahead.
- **Driving abroad:** When you cross a border, the app announces the new country's speed limits and vignette or toll. More → Driving abroad lists rules, mandatory equipment, alcohol limit and daytime lights for 16 countries.
- **Recalls:** Vehicle file → Due → Recalls opens the KBA recall database, copies your VIN and records the result. Open recalls appear in red; a reminder comes every three months.
- **Accident help:** More → Accident help or Siri: direct dial for 112, breakdown service (default ADAC) and insurer, your location with address and coordinates, a checklist for securing the scene and an accident report with other party, witnesses and photos – shareable as PDF.
- **Frost alert:** The departure coach notifies you of frost or rime at departure time: “scrape the windows, leave about 5 min earlier”. Forecast from Open-Meteo; can be turned off under Settings → Navigation.

## Beta on TestFlight: 4.980 (build 1)

This build is released as a beta on TestFlight and includes everything from 4.972. Focus: the new **vehicle file** under More → Vehicle File. Details: [Vehicle File](Vehicle-File).

- **Document storage:** Scan invoices, MOT/HU inspection reports, registration, insurance or warranty papers (multi-page too), take them from Photos or import a PDF. The text is recognized on the device and is searchable.
- **Automatic categorization:** After a scan the app recognizes the document type – e.g. tire invoice or inspection report – and suggests a title (garage, test centre) and date. A status line shows when the analysis is finished and what was recognized. Your own entries always take precedence.
- **Expense log and costs:** Expenses with line items, receipt and warranty. The cost overview shows the total per year, the trend, cost per kilometre and categories; refuelling is included automatically. "Create Expense from This Document" reads date, garage, odometer, amounts and line items – with Apple Intelligence, otherwise via text recognition – and picks the matching category (wheel change → tires, oil change → service).
- **Maintenance plan:** Oil change, inspection, timing belt, brake fluid, HU and more – due is whatever comes first, date or kilometres. Intervals are guide values and can be overridden. Reminders before items are due and before a warranty ends.
- **History:** Inspection defects with a damage history per component, tire sets with DOT age, tread depth and kilometres, repairs linked to OBD fault codes.
- **Export:** Vehicle history as PDF (optionally with all receipts) and annual costs as CSV with the business share.
- **Everyday:** The departure coach mentions maintenance due soon, new "Next maintenance" widget, Siri: "When is my next service due with JourneyPulse" and "What did the car cost this year with JourneyPulse".
- **iCloud backup:** now also backs up documents and fuel receipt photos.
- **Fixed:** "Start working time?" now appears only once per stay. The departure coach and departure tip name the destination after your saved place.

## Beta on TestFlight: 4.972 (build 3)

This build is released as a beta on TestFlight and includes everything from builds 1 and 2. Focus: the new departure coach.

- **Departure coach:** About 45 minutes before a regular car trip, the app checks the conditions on your route in the background: current driving time compared with your typical one, traffic jams, roadworks and closures (Autobahn GmbH, optionally HERE), the first DWD weather warning on the way and, if your range is tight, the cheapest open fuel station before that (with a Tankerkönig key). If something stands out, you get a notification with a recommendation, e.g. "Work: leave at 7:50. Today 44 instead of 30 min – A3 traffic jam". If the road is clear, the app stays quiet. Details: [Navigation](Navigation-Guide#departure-coach).
- **"Next departure" widget:** for the lock and home screen, shows destination, recommended departure and conditions.
- **Siri:** "How do I get to work with JourneyPulse" (or "home") tells you the conditions from your current location without starting navigation.
- **Setting:** Settings → Navigation & Announcements → "Check live conditions before departure" (default: on).

## Beta on TestFlight: 4.972 (build 2)

This build has been released as a beta on TestFlight and includes everything from build 1. Focus: lower battery and data use on the road, plus bug fixes.

- **Leaner hazard updates:** Reports from Autobahn GmbH are cached per motorway, Mobilithek reports per data source. On the motorway the app now reloads the same data far less often. The query radius is now 2.5 km, matching the refresh interval.
- **Battery:** The navigation ETA wakes the app in the background only every 15 seconds. The Live Activity only does its work when an update is due. The traffic delay estimate is recalculated every 500 m or 30 seconds instead of on every GPS fix.
- **CarPlay:** Remaining distance, maneuver distance and speed colour only update when the change is visible. The menu, hazard picker and short maneuver texts are now available in English.
- **Offline map data:** Importing from the Files app or iCloud Drive keeps the original file. "Cancel" now really cancels an import.
- **Trip detection:** If the vehicle beacon and trip detection report the start of a trip almost at the same time, the new trip is no longer ended right away.
- **Fixed:** "Export work times (CSV)" opens the save dialog, the "Report hazard" link opens the report dialog directly, trips and work times appear right after an iCloud restore, the Live Activity shows the charging state.
- **Recordings:** The day summary and trip details no longer stutter on long trips.
- **Usability:** "Clear history" (Places) and "Clear debug log" now ask for confirmation. The settings assistant no longer stays stuck loading after switching tabs.

## Beta on TestFlight: 4.972 (build 1)

This build has been released as a beta on TestFlight and builds on App Store version 4.971. Focus: optimizations and responses to your feedback.

- **Search bars:** In **Places** and **Settings** the search bar sits right below the title. You no longer have to pull the list down first.
- **Silent switch:** Under Settings → Audio output, the new "Respect silent switch" toggle decides whether announcements and warning sounds from the iPhone speaker stay quiet while the iPhone is muted. Over CarPlay, Bluetooth or headphones they remain audible and music is still lowered. It is off by default, as before. Details: [Settings](Settings).

What was new in 4.971 is listed in the release notes on the App Store.
