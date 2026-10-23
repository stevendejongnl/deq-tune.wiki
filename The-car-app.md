# The car app

> **Status.** The car app works in a car with wireless Android Auto. It is
> not published yet.

A head unit with wireless Android Auto holds the phone's Wi-Fi, so the
phone cannot reach the Pi over Wi-Fi in the car. The Pi therefore carries
the same REST API over Bluetooth Low Energy (BLE), and an Android app talks
to it.

- **On the car screen**, Android Auto shows the app as a media app: car
  profile, EQ, volume up and down, and mute.
- **On the phone**, the app shows the same web app as the browser does. It
  sends each API call over Bluetooth.

The phone needs the Bluetooth permissions. The app asks for them once.

## The web app follows the Pi

The app carries a copy of the web app. On start and each time you come
back to the app, it asks the Pi which build it serves. When the builds
differ, it fetches the Pi's web app over Bluetooth, in parts, checks it,
and reloads into it. So after the Pi updates, the phone shows the same
version within seconds of the next connect. Out of range, the last copy
shows.

## Range

Out of Bluetooth range, the app scans for 12 seconds. After a scan that
finds nothing, every call fails at once for 15 seconds, and then the app
scans again. So the page shows "The Pi does not answer" quickly, and it
finds the Pi soon after you come back into range.

## Security

The Bluetooth bridge does not ask for pairing yet. Any device nearby can
reach the API through it. Pairing is planned.
