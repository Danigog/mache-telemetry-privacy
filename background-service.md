# PonyVolt — OBD Telemetry: Background Service Explained

**App:** PonyVolt — OBD Telemetry (`it.di.mache_telem_real`)
**Foreground service type:** `connectedDevice`
**Privacy policy:** [see here](https://danigog.github.io/mache-telemetry-privacy/)

## What the app does

PonyVolt connects to the user's own Bluetooth OBD-II adapter plugged into
their electric vehicle and reads battery telemetry directly from the car
(state of charge, battery temperature, power, 12V battery, odometer) while
the user is driving. The data is logged locally on the device to build the
vehicle's long-term battery health history. No data ever leaves the phone.

## Why a foreground service is required

Recording a driving session is a continuous, real-time task:

1. **The phone screen is off while driving.** Users mount the phone or keep
   it in a pocket. Without a foreground service, Android freezes the app
   within minutes, the Bluetooth stream dies and the driving session log is
   truncated — the core feature of the app (battery history, phantom-drain
   detection, charging records) becomes unreliable.
2. **The connection is to a physical external device.** The service type is
   `connectedDevice`: it runs exclusively while the app is communicating
   with (or actively reconnecting to) the user's Bluetooth OBD adapter.
3. **Interruption corrupts the measurement.** Range estimation, consumption
   statistics and charge recording integrate power over time — gaps in the
   stream produce wrong numbers.

## When the service runs — and when it stops

- **Starts** only when the app connects to (or searches for) the user's
  paired OBD adapter.
- **Visible at all times**: a persistent notification shows the live status
  — "Connected — OBD telemetry active" or "Searching for dongle".
- **Stops automatically** when the vehicle is turned off: after a few
  reconnection attempts (~8 minutes) the service shuts itself down and the
  notification is dismissed. It does not run while the car is parked.
- **User control**: swiping the app away from Recents stops everything
  immediately; Bluetooth and notification permissions can be revoked at any
  time from system settings.

## Battery and privacy impact

- The service performs no network traffic, no location tracking and no
  advertising. All telemetry stays on the device.
- Power usage is limited to the active Bluetooth Classic connection during
  the drive (typically 1–3% battery per hour), and zero while parked.

## Screenshots

<img width="921" height="2048" alt="image" src="https://github.com/user-attachments/assets/0f37b0d8-dff4-417b-8682-2e94b23e672f" />


## Contact

Developer: Daniele Iovine — danigog@gmail.com
