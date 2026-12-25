# V2X receiver (beta)

🇩🇪 [Deutsche Version](V2X-Empfaenger)

Many newer vehicles and some traffic lights, roadworks and gantries broadcast short radio messages using the ITS-G5 standard (802.11p, 5.9 GHz). A small ESP32-C5 receiver picks them up and passes them to JourneyPulse over Bluetooth. It only listens and sends no V2X messages itself.

> ⚠️ **Beta:** The warnings have not been confirmed in a vehicle yet. Do not rely on them.

## What you need

- an **ESP32-C5** development board (4 MB flash or more) with a 5 GHz antenna
- USB power in the car
- an iPhone with JourneyPulse 4.982 (build 4) or later
- the receiver firmware "ITS-G5-RX". **It is not public yet.** Without it you cannot build the receiver at the moment.

## Flashing the firmware

For those who have the source. You need ESP-IDF 6.1.

1. Connect the board to your computer by USB.
2. In the firmware folder, load the ESP-IDF environment (`. export.sh` from the ESP-IDF directory).
3. `idf.py build`
4. `idf.py -p <port> flash`

The board then shows up over Bluetooth as **ITS**. You do not pair it in the iPhone settings.

## Setting up the app

1. Power the receiver in the car.
2. In JourneyPulse, open **Settings → Beta → V2X receiver** and switch it on (the labels in this section are currently German: "V2X-Empfänger", "Aktiviert").
3. Allow Bluetooth access.
4. Hazard warnings must be switched on in the warning settings.

The app only searches for the receiver while you are in the car. Until then "Verbindung" (connection) reads "Wartet auf Autofahrt" (waiting for a drive). Once connected, **Stationen** (stations) and **Frames** start counting.

## What you are warned about

| Warning | When | Since |
|---|---|---|
| Hazard message (accident, obstacle, jam, roadworks, breakdown) | a vehicle or roadside unit sends it | 4.982 (build 4) |
| End of traffic jam | at least two vehicles up to 600 m ahead in your direction drive below 40 km/h | next beta build |
| Stationary vehicle | a sender up to 600 m ahead is standing | next beta build |
| Emergency vehicle | blue light or siren is reported, up to 500 m in any direction | next beta build |

Jam and stationary vehicle warnings appear only when you drive at least 60 km/h. Each warning repeats at most once a minute.

## What to expect

Only a few vehicles in Germany transmit so far, mostly newer ones. Hazard messages are rare; plain position messages are more common. Range is often just a few hundred metres. No warning does not mean the road is clear.

## Troubleshooting

- **No connection:** Is the board powered? Is Bluetooth on and allowed for JourneyPulse?
- **Connected but 0 frames:** Probably nobody nearby is transmitting. Also check the antenna and where it sits, ideally near the windscreen.
- **Music drops out:** The receiver shares the iPhone's Bluetooth with your music. Flash the latest firmware. If that does not help, switch the receiver off in the app.

## Recording and privacy

Below the switch you can record and share a capture. It contains the raw data received, including sender identifiers, and your position. It stays on the iPhone until you share it.
