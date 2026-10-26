# Troubleshooting

## The pill says "no bridge"

The phone does not reach the Pi.

- At the bench: join the Pi's network (`deq-tune`) or the network the Pi
  is on.
- In the car: use the car app, and keep the phone near the Pi.
- Check the Pi's power. A Pi that browned out drops Wi-Fi and USB together.

## The pill says "unit down"

The Pi answers, the DEQ does not.

- Switch the car on. The DEQ has power only while the car is awake.
- Check the cable to the Pi's USB data port, not the PWR port.
- Look at the DEQ's LED. Blue means the DEQ accepted the Pi. Red means it
  gave up.

## The car is silent

The backend ends every connect and every source change with the DEQ's
PLAY_READY command. Without it, the car stayed silent in tests. If the car
stays silent:

- Check mute and volume in the audio panel.
- Check the source. Car audio is the default.

## A change does not sound different

- An edit reaches the DEQ only after "Apply changes".
- A small curve is hard to hear over road noise. Curves of ±1.5 dB were
  not heard in tests. Curves of ±6 dB were.

## The app shows an old version

While the Pi answers, the app loads its page from the Pi and reloads by
itself into a newer build. It waits while you have unsaved edits. If an
old page stays, the Pi did not answer when the page loaded: check the
connection, then reload.

## Which version runs on the Pi?

Settings → Updates shows the installed and the latest release, and the
result of the last check. "No release check" there means the Pi had no
internet at its last run.

## The header shows an undervoltage notice

The Pi saw low voltage. The notice stays until the Pi restarts, because a
short dip is gone by the time anyone looks. Use a stronger supply.

## The Pi's logs

| Log | What it holds |
|---|---|
| `/var/log/deq-aoa.log` | The gadget. It holds NUL bytes, so read it with `grep -a`. |
| `/var/log/deq-backend.log` | The backend, with one line per request: time, method, path, status, duration and client. A status poll that succeeds gets no line. No body and no query string go in. |
| `/var/log/deq-session.log` | Each change of the link, written while the session runs. |
| `/var/log/deq-heartbeat.log` | One line a minute, with the voltage. A file that stops means the power went. |

journald is no help on this Pi. It has no clock battery, and journald
discards its journal when the time jumps at boot.

## A gadget restart during a session

`sudo systemctl restart deq-accessory` during a live DEQ session ends the
session. The DEQ enumerates the new gadget within a second and handshakes
again, with no replug (measured twice on 2026-10-26). An older gadget
wedged the USB controller here until the DEQ lost power. A restart of
`deq-backend` keeps the session: the gadget keeps the link until the
backend returns.
