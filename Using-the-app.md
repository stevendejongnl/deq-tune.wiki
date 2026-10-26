# Using the app

## Waiting on the Pi

A button or choice whose action waits on the Pi shows a spinner in place of
its label until the Pi answers: an EQ or Live Simulation choice, Activate,
a new or saved profile, the Wi-Fi and access point buttons, Backup and
Community. The page does not reload into a newer version from the Pi while
you type in a field.

## Two pages

- **Sound** holds what plays: the audio panel, the EQ and the EQ library.
- **Car** holds the car profile: speakers, timing and the car's own
  correction curve.

On a phone, they are the Audio, EQ and Car tabs.

## Display

Settings → Display sets how the app looks on this device:

| Setting | Choices |
|---|---|
| Colours | Follow the device, Dark, Light |
| Contrast | Follow the device, Normal, High |
| Text size | Follow the device, Normal, Large |
| Reading | Normal, Easy reading |

"Follow the device" uses the setting of the browser or phone: its light or
dark mode, its high-contrast setting, and its default text size. With no
such setting, the app stays dark. Easy reading helps people with dyslexia:
it uses the Lexend typeface everywhere, also for numbers, with more space
between letters, words and lines. The choices stay on this device.

Tested in Chromium on 2026-10-26. Nobody has checked yet what the car
app's view on Android reports for the phone's own dark mode and text size.

## Car profiles

A profile describes the car: the level, distance and phase of each
speaker, the high-pass filters, the fader and the balance, and a 13-band
correction curve.

- The factory presets for Mazda cars come from Pioneer's own app. Open the
  library, and star a car model to keep it in the sidebar.
- You can edit a factory preset, then revert it or save it as your own.
- A new profile starts flat.
- With the DEQ connected, "Save unit's tune" keeps what the DEQ holds now
  as a profile.

## Filters

The Car page has a Filters panel, the unit's crossover. It shows each
filter that the DEQ's speaker mode uses. The car profile sets the front
and rear high-pass filters, so the panel only shows them. The DEQ keeps
the others, such as the subwoofer's low pass. Pick a cutoff and a slope
there, and the DEQ stores it and plays it at once. The panel needs the DEQ
connected. A speaker mode with mid and high speakers (NETWORK) shows no
filters yet.

The **Speakers** choice at the top sets which speakers the DEQ drives:
front only, front and rear, front and rear with a subwoofer, and so on.
Pick the one that matches your car. The DEQ mutes for a moment while it
switches, and the profile goes on again with the new layout. A filter that
the new layout does not use leaves the list, but the DEQ keeps its value.

Tested against the simulated DEQ on 2026-10-26. Nobody has tried it on a
real DEQ in a car yet.
- On the Car page, Undo above the correction curve takes back the last
  edit of that curve, as on the EQ. Its steps clear when another profile
  opens, or when you revert a factory preset.

An edit does not reach the DEQ by itself. The app offers "Apply changes".

## The EQ library

An EQ describes a taste in music. The DEQ plays the profile's curve plus
the EQ's, band for band. Each band and the sum stay within ±12 dB, as in
Pioneer's app. The library holds Pioneer's own styles (Super Bass,
Powerful, Vocal, ...), Flat, and your own EQs.

Drag a dot of the curve up or down to change its band. On a phone, a
swipe over the chart scrolls the page: only a touch on a dot drags it.
Undo, above the curve, takes back the last edit: a whole drag, or one tap
on − or +.

## Audio

The audio panel shows the source, the volume, mute and the driving state.
It sets the volume and the source. The volume slider shows its value while
you drag, and sends it to the DEQ when the slider rests for a moment or you
let go. − and + change it by 1 dB. The sources are:

| Source | What plays |
|---|---|
| Car audio (CAR_SOURCE) | The car's own audio, through the DEQ's sound processing. The default. |
| Through (THROUGH) | The car's own audio, most likely past the processing. |
| Stand alone | The DEQ's own mode. |

## Settings

The gear button in the header opens the settings page. On a phone it is
the Settings tab, and the list of sections scrolls sideways. Its sections:

| Section | What it holds |
|---|---|
| Phone app | Only in the car app: how the phone reaches the Pi (automatic, Bluetooth only, or the Pi's access point), the access point details, Search again, the permissions, and the app version |
| Updates | The installed and the latest release, the last check, automatic updates on or off, and "Check and update now" |
| Wi-Fi | The networks the Pi joins. Add one, forget one, or ask the Pi to join now. Below them, a new key for the Pi's own access point |
| Bluetooth | The pairing window for a new phone: "Pair a new phone" opens it for 5 minutes. A switch opens it at each car start. The phones that paired |
| Backup | Save your own profiles, your own EQs and your stars to a file, or add them from a file. An import adds and never deletes, and skips what is there already. In the car app, Android asks where to save the file and which file to add |
| Community | Car profiles and EQs that other people shared. Add one to your own library. See [Community library](Community-library) |
| System | The DEQ's firmware version, the Pi's machine statistics, and whether this page is live, or offline because the Pi does not answer |
| Language | The language of the app on this device. In the car app, Android's App languages setting changes it too. Links to Weblate, where volunteers translate the app, and to the translation guide |

A click on the status pill opens the System section.

## Notes in the corner

After the Pi installs a new release, a note in the bottom-left corner
says what is new, with a link to the changelog. "Got it" hides it for
that version. While automatic updates are off, a second note offers a
waiting release, with Update and Later.

## What a push sends

A push sends the speaker levels, the fader and the balance, the EQ curve,
the time alignment, and the front and rear high-pass filters. It keeps
what the profile does not name: the subwoofer level, the level per source,
and the filters the DEQ keeps, such as the subwoofer's low pass.
