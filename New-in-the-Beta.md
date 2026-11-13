# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to App Store version 4.971.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.971 |
| **Latest released beta (TestFlight)** | 4.980 (build 1) |
| **Currently in progress** | vehicle file optimizations based on feedback |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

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
