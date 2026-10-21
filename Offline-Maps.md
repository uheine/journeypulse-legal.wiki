# Offline Maps

🇩🇪 [Deutsche Version](Offline-Karten)

JourneyPulse can calculate routes **without mobile data**. To do so, you download a map data set (a so-called **tile set**) to your iPhone once. The same offline data is also used by the speed limit sign, lane guidance and route matching.

## What you need

- Free storage: the Germany set takes up **around 4.6 GB**. The app shows the free storage and warns when it's running low (below 6 GB).
- A stable Wi-Fi connection for the download.
- Space in device storage, not in iCloud: the tile set is not included in the backup.

## Downloading map data

Everything is under **Settings → Navigation & Announcements → Routing & Offline Maps**.

1. The download address for the publicly provided **Germany tile set** is already entered. Tap **Load from URL**.
2. A bar shows progress, percentage and amount of data. You can **Cancel** at any time; cancelled downloads free up their space again.
3. The set is then installed. With several gigabytes this takes a moment.

**Important:** The download runs **only in the foreground**. If you switch apps, it stops. Keep the app open and the screen on.

### Alternative: import archive from Files
With **Import archive from Files** you choose a tar archive (created with `valhalla_build_extract`). The file is **moved** into the app's storage and is no longer at its original location afterwards. This is mainly intended for your own map extracts.

### Status and management
The page shows region, size, data date and installation time. **Delete tile set** removes the data after confirmation; afterwards you have to obtain it again.

## Regions

Currently there is **one** tile set for all of Germany.

**In progress (from 4.95):** offline maps for **DACH** (Germany, Austria, Switzerland) and **Tunisia**. Each region is downloaded and deleted separately; the app chooses the right set based on location and destination. See [New in the Beta](New-in-the-Beta).

The map data comes from OpenStreetMap (ODbL licence) and routes are calculated with the Valhalla routing system. It has a **data date** that is not updated automatically.

## Choosing the routing engine

In the same place you choose what JourneyPulse uses to calculate routes:

| Option | Behaviour |
|---|---|
| **Apple Maps** | With traffic, needs mobile data. Bike routes use the pedestrian profile. |
| **Offline** | Routes without a network against the installed tiles, with its own bike profile. No traffic. |
| **Hybrid** | Plans with Apple Maps traffic and recalculates offline on the way. Needs tiles but doesn't get stuck in dead zones. |

Without an installed tile set, navigation **always continues via Apple Maps**, even if you've chosen "Offline" or "Hybrid". The app points this out here.

## What else depends on the offline data

- **Speed limit:** While driving, shows the limit of the current road as a sign, also in CarPlay. Above limit plus tolerance (default +5 km/h) the sign turns red.
- **Lane guidance:** Lanes are shown before junctions and exits.
- **Personal routing:** The arrival time learns from your own trips, separately by direction and time of day.

Details on navigation and announcements: [Navigation](Navigation-Guide). If something doesn't work: [FAQ](FAQ-en) and [Known Limitations](Known-Limitations).
