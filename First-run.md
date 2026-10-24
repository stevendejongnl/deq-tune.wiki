# First run

## Reach the Pi

The Pi has two ways in over Wi-Fi.

- **A client network.** The Pi joins a Wi-Fi network you already have, such
  as your home network or a phone hotspot. Open `http://<pi-address>:8420`.
- **Its own access point.** The Pi also runs a network called `deq-tune`.
  Join it, and open `http://192.168.4.1:8420`. A captive-portal page opens
  the app on Android.

## Change the access point's key

`configure-access-point.sh` without an argument sets the default key
`deq-tune-bridge`. That key is public, because it is in the repository.
Anyone near the car who knows it can join the access point and control the
DEQ. Give your own key, 8 to 63 characters:

    ./configure-access-point.sh "your own key"

Run it again to change the key.

Or set it in the app. While the default key is in use, the app asks for a
key of your own when it starts. **Later** closes that step for good in that
browser. A notice in the bottom-left corner then stays until the key
changes, and its button opens the Wi-Fi settings. The notice hides while
the Wi-Fi settings are open, so it does not cover the form. The same form is in
**Settings → Wi-Fi → The Pi's access point**, which warns while the default
key is in use. Type the new key twice and
save. The Pi restarts 5 seconds later to use the new key, so the app loses
the Pi for about a minute. Then join the access point with the new key.
The restart is safe while the DEQ is connected: the DEQ connects to the Pi
again by itself, as after unplugging and plugging back in. In the car app,
a key saved this way also goes into Settings → Phone app, so the phone joins
the access point with the new key. The app never shows the key, because anyone in Bluetooth
range can read the API.

## Manage the Pi's Wi-Fi networks

Settings → Wi-Fi lists the networks the Pi knows. You can add a network or
forget one there. The Pi joins a saved network by
itself. While the DEQ holds the USB link, the Pi refuses a change to its
radio, because a radio change during a session can stop the link.

## The first link

Switch the car on. The DEQ asks for its accessory within a few seconds,
and the backend connects by itself. The app has no connect button. The
status pill in the header says what it sees:

| Pill | Meaning | What to do |
|---|---|---|
| connected | The Pi and the DEQ talk. Settings → System shows the DEQ's firmware version | Nothing |
| unit down | The Pi answers, the DEQ does not | Switch the car on, check the cable |
| no bridge | The Pi does not answer | Join the Pi's network, or come into Bluetooth range |

On each new link, the backend sets the source mode and pushes the active
profile and EQ. A choice made while the car was off goes on at the next
link.
