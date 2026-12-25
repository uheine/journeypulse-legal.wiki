# Getting everything: what JourneyPulse needs

🇩🇪 [Deutsche Version](Voller-Funktionsumfang)

You can record trips and navigate with just your iPhone. Some features also need a permission, a download, a device or an account of your own. This page lists all of them.

## Basics

| You need | What for |
|---|---|
| iPhone with **iOS 26** or later | running the app at all |
| Location set to **Always** and **Precise** | recording and navigation in the background |
| Motion & Fitness | telling walking from driving, saving battery |
| Notifications | warnings and reminders |
| Internet | map display, traffic and hazard data, weather |
| Power in the car (recommended) | long drives; the OBD connection is only tried automatically while charging |

Every permission is described under [Getting Started](Getting-Started).

## Free downloads

| What | What for | Where |
|---|---|---|
| [Offline maps](Offline-Maps) | routing without a connection, speed limits and lane guidance. Storage: DACH about 6.6 GB, USA 19 GB, Thailand 1 GB, Tunisia 170 MB | offline map settings |
| Charging station register | charging stations in Germany | **Settings → EV & Charging** |

## Apple devices and services

| What | What for |
|---|---|
| Car with [CarPlay](CarPlay-Guide) | map, manoeuvres and warnings on the car display |
| iPhone with **Apple Intelligence** (turned on) | AI trip summaries, setup in your own words, better reading of receipts and documents. Without it the app uses keywords and text recognition. |
| iCloud Drive | [backup and restore](Settings) of all data |

## Add-on hardware (optional)

| Device | What for | What to check |
|---|---|---|
| [OBD adapter](OBD-Guide) (beta) | vehicle data, fuel use, fault codes | **Bluetooth LE**, no Wi-Fi and no classic Bluetooth. Tested: Vgate AD10. [More](Hardware-Recommendations) |
| [iBeacons](Hardware-Recommendations) | faster detection of trip start, trip end and arrival | one for the car and one for home, configurable UUID, major 5, minor 6 |
| [V2X receiver](V2X-Receiver) (beta) | warnings from radio messages sent by vehicles and roadside units | ESP32-C5 board with 5 GHz antenna, USB power in the car, firmware from the [flashing page](https://uheine.github.io/journeypulse-legal/v2x-flasher/) |
| Phone mount | traffic sign recognition (beta) | the rear camera needs a clear view of the road, plus camera permission |

## Your own API keys (optional)

| Service | What for | Cost |
|---|---|---|
| Tankerkönig | fuel prices in Germany, fuel stop suggestions | free |
| Open Charge Map | more charging stations, also abroad | free |
| HERE Traffic | additional live traffic reports | free tier, payment details required |

Instructions: [Optional Services](Optional-Services).

## Beta only

Traffic sign recognition and the V2X receiver are not yet in App Store version 4.981. You get them through the [TestFlight invitation](https://testflight.apple.com/join/vkbSn8rx). [New in the Beta](New-in-the-Beta) shows the current state.
