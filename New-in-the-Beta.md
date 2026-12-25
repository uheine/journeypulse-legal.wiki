# New in the Beta

🇩🇪 [Deutsche Version](Neu-in-der-Beta)

This page lists what has changed compared to App Store version 4.981.

| | Version |
|---|---|
| **On the [App Store](https://apps.apple.com/app/journeypulse/id6749818889)** | 4.981 (build 12) |
| **Latest released beta (TestFlight)** | 4.982 (build 6) |
| **Join the beta** | [TestFlight invitation](https://testflight.apple.com/join/vkbSn8rx) – open the link on your iPhone, the TestFlight app installs the beta |

> ⚠️ **Beta:** These changes have not yet been tested extensively in the car. They may change before release.

## Beta on TestFlight: 4.982 (build 6)

- **Signs in CarPlay:** During navigation they are smaller and closer together, leaving more room for the arrival time.
- **Camera when hot:** If the iPhone is warm or Low Power Mode is on, it analyses less often. At a critical temperature it switches off.
- **V2X receiver without a connection:** The app searches less often and uses less power doing so.
- **Bluetooth:** The permissions overview in Settings now shows this permission too, which OBD adapters and the V2X receiver need.
- **Warnings from vehicle messages:** The [V2X receiver](V2X-Receiver) now also warns of the end of a traffic jam, stationary vehicles and emergency vehicles with blue light. Not yet checked with real messages.
- **Announcing signs:** Stop, no overtaking and give way (announced as "watch out") are spoken when camera sign announcements are on.
- **Better speed limit detection:** The camera delivers 1080p and the app analyses four frames per second. This costs more battery and heat.

- **Camera at standstill:** It now pauses even when GPS reports no speed.
- **Links for the V2X receiver:** Two links in Settings lead to the wiki guide and the flashing page.

## 4.982 (build 5)

- **Signs in CarPlay:** Detected traffic signs appear next to the speed limit.
- **Portrait:** Detection also works with the iPhone held upright, confirms signs faster and focuses into the distance.
- **V2X receiver:** It is only searched for while you are in the car.
- **Recording:** The received radio data can be recorded and shared.

## 4.982 (build 4)

- **V2X receiver (beta, 4.982 build 4):** The receiver no longer has a map of its own. In Settings you only see connection, stations and frames. Hazard reports it picks up over ITS-G5 (accident, obstacle, traffic jam, roadworks, breakdown) appear as a warning in the banner and in the announcement, like the other sources. Not yet checked on a device.

## 4.982 (build 3)

- **Offline maps for the USA and Thailand (4.982 build 3):** Both regions are available to download in the offline maps settings, the USA at around 19 GB and Thailand at around 1 GB. Devices with the region USA or Thailand get the matching map suggested on first launch. Neither set has been tested on a device yet.

- **Better model (4.982 build 2):** The recognition model has been trained further and finds small, distant signs somewhat more reliably.
- **Status bar (4.982 build 2):** With traffic sign recognition switched on, the status bar shows a sign icon instead of the GPS accuracy. Green means running, orange starting, grey paused, red faulty.
- **Traffic sign recognition (beta, 4.981 build 13):** You find it in Settings under “Beta”. Your iPhone analyses the rear camera image itself and shows recognised signs in the Live tab. You pick the groups you want: speed limits, prohibitions, warnings, right of way and direction of travel. If no group is selected, the camera stays off.
- **Speed limit from the camera (4.981 build 13):** A recognised speed limit appears as a sign next to the limit from the map, with an announcement if you like. It disappears after an end-of-limit sign or after five minutes at the latest.
- **Small, distant signs (4.982 build 1):** The recognition model has been retrained. Every second frame shows it only the upper centre of the picture, where distant signs are larger. It does not compute more often than before. The catch: signs that fill a lot of the picture are now recognised less well.
- **Battery (4.981 build 13):** In the Live tab the app analyses only two frames per second, pauses the camera while you are stationary and throttles when the phone is warm or in Low Power Mode. In a car park, location tracking now switches to parking mode after about five minutes even if GPS reports no speed in the background. Until now that could take almost 40 minutes.

Not everything works yet. The beta recognises right-of-way signs most reliably and misses others more often. The test view shows the camera image with everything that is detected, including people and vehicles.

What was new in 4.981 is in the App Store release notes.
