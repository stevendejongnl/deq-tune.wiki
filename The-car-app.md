# The car app

> **Status.** The car app works in a car with wireless Android Auto. It is
> not published yet.

A head unit with wireless Android Auto holds the phone's Wi-Fi, so the
phone cannot reach the Pi over Wi-Fi in the car. The Pi therefore carries
the same REST API over Bluetooth Low Energy (BLE), and an Android app talks
to it.

- **On the car screen**, the app shows only the web app's car screen:
  big tiles to pick a car profile and an EQ, and an Audio tab with volume
  down, volume up (2 dB a tap) and mute. The car profiles are your own and
  the starred ones. The EQs are No EQ, the starred ones and your own. The
  tabs sit on the left, on the driver's side of a left-hand-drive car.
  The car screen has no way to the full app and shows no notices (release
  notes, update offers). The screen is small and a driver uses it, so you
  edit the EQ and the speakers on the phone or a laptop.
- **How the app gets onto the car screen.** The app is installed from
  GitHub, not from Play. Android Auto's "Unknown sources" setting admits a
  media app, but no app built on the Car App Library (templates, maps).
  Measured on Android Auto 17.9 on 2026-10-26: Android Auto's log said
  "Package DENIED" for a sideloaded template app. So the app says that it
  is a media app, and an ordinary activity with the car launcher category
  shows the web app. AABrowser (github.com/kododake/AABrowser) uses the
  same shape. A test app with this shape showed its page on a real head
  unit on 2026-10-27, parked. The app has no media service: with one,
  Android Auto showed media folders and not the activity.
- **Tested in a car on 2026-10-27:** the car screen opens from Android
  Auto's launcher. Not tested yet: whether Android Auto blocks it above
  some speed, and whether it stays closed when the car starts. The car
  screen needs a Pi that runs the same release, because the app shows the
  Pi's own build of the web app.
- **On the phone**, the app shows the same web app as the browser does.

The app is called **DEQ Tune**: the web app on the phone, and the web
app's car screen in Android Auto.

At a start, and at each reload, a boot screen shows the logo with its wave
running, and a line that says what the app does: looking for the Pi,
loading from the Pi, or loading a new version. It leaves when the page has
drawn.

The phone needs the Bluetooth and the local network permissions. The app
asks for them once.

## Wi-Fi first, then Bluetooth

The default connection is **Automatic**. On each start, and each time you
come back to the app, it looks for the Pi on the phone's Wi-Fi network:

1. the Pi's mDNS announcement (`_deq-tune._tcp`, see
   [Installing on the Pi](Installing-on-the-Pi)),
2. the last address where it found the Pi,
3. every address of the phone's own subnet, at most 254, on port 8420.

The first address whose `/health` answers wins. You never type an address.
The first two get up to 3 seconds to connect: after a quiet moment the Pi
took up to a second to accept a connection. The subnet scan gives each
address 0.6 seconds.
Android does not let an app read the network's MAC table, so the app cannot
find the Pi by its MAC address.

When it finds the Pi, the phone shows the page straight from the Pi, as a
browser does, and the car screen sends its calls over Wi-Fi too. When it
does not, or when a Wi-Fi call fails, every call goes over Bluetooth. In
the car, wireless Android Auto holds the Wi-Fi, so the app uses Bluetooth
there. Settings → Phone app says which way it is connected.

Pull the page down at the top to search for the Pi again and reload it. A drag that starts on a dot of an EQ chart moves the dot, and a sideways swipe on the settings sections scrolls them. Neither reloads the page. The page stays on the tab or settings section that you had open. A language that you choose in the app carries over between its own copy and the Pi's page. On Android 13 and later you can also pick the app's language in Android's Settings → Apps → DEQ Tune → Language. The app and that setting follow each other.

Settings → Phone app also offers **Bluetooth only** and **the Pi's access
point**, the older way, for a car with wired Android Auto.

## The web app follows the Pi

Over Bluetooth the app shows a copy of the web app that it carries. On
start and each time you come back to the app, it asks the Pi which build it
serves. When the builds differ, it fetches the Pi's web app, in parts, checks it,
and reloads into it. So after the Pi updates, the phone shows the same
version within seconds of the next connect. Out of range, the last copy
shows.

## Range

Out of Bluetooth range, the app scans for 12 seconds. After a scan that
finds nothing, every call fails at once for 15 seconds, and then the app
scans again. So the page shows "The Pi does not answer" quickly, and it
finds the Pi soon after you come back into range.

## Requests over Bluetooth

A request travels in chunks. The phone writes one chunk at a time and waits
until Android confirms each write: Android refuses a write while another is
in flight. The Pi forgets the chunks of an unfinished request when a phone
connects or goes. So a request that a lost link cut short does not break
the next phone's first request.

## Pairing

The Bluetooth bridge answers only a phone that has paired with the Pi. The
Pi has no screen and no keys, so it shows no code. It accepts a new phone
only while its pairing window is open, for 5 minutes:

- after the car starts (the DEQ connects), unless you switch that off,
- after "Pair a new phone" in the web app: Settings → Bluetooth.

To pair, open the car app while the window is open. The app connects over
Bluetooth, the Pi asks for an encrypted link, and Android asks whether to
pair with "deq-tune". Accept it. Pair from the car app, not from Android's
Bluetooth settings: those try classic Bluetooth, and the Pi answers "cannot
communicate".

A phone that the Pi forgot is refused. Forget "deq-tune" in the phone's
Bluetooth settings, open the window, and pair again.

Tested in the car on 2026-10-26: the phone paired in the window after the
car started, wireless Android Auto kept working, and the phone connected
again with no question after the window closed.
