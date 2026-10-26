# Community library

The community library holds car profiles and EQs that other people made
and shared. It lives in its own repository:
<https://github.com/stevendejongnl/deq-tune-library>. Anybody can add an
entry with a pull request.

## Add an entry to your library

1. Open the settings page, and then the **Community** section.
2. Filter on **EQs** or **Car profiles**, or search by name or car.
3. Tap **Add to my library** on an entry.

An EQ goes to your own EQs, and a car profile to your own profiles. The
app never changes or replaces an item that you have. If you added the same
entry before, the app says "In your library already".

The phone or computer that shows the app reads the library from the
internet. The Pi does not need internet for it. If the phone is on the
Pi's own access point, it has no internet, and the section says so. Add
entries at home, on your own Wi-Fi.

A car profile from the library was made for somebody else's car. Start at
a low volume, and check the speaker levels before you drive.

## Share your own

You need a GitHub account. You do not need git or any tools.

1. Open the settings page, then the **Community** section, and tap
   **Share your own profile or EQ**.
2. Pick one of your own EQs or car profiles. Give your GitHub name and a
   description. For a car profile, name the car, its year and its audio
   system. A profile with no brand or car model asks for them.
3. Tap **Make the entry**, then **Open on GitHub**. GitHub opens the new
   file in the library, filled in. Sign in, and choose **Propose
   changes**. GitHub makes a copy (a fork) of the library for you and
   opens a pull request. The library's check runs on it.

An entry too long to fill in through a link comes as text. Tap **Copy**,
open GitHub, and paste it as the file's content.

The app builds the same file as the library's own `tools.add_entry`.
That tool, with the steps in the library's
[CONTRIBUTING.md](https://github.com/stevendejongnl/deq-tune-library/blob/main/CONTRIBUTING.md),
still works from a backup file.

Measured on 2026-10-26: the link opens GitHub's new-file page with the
path and the content filled in, and a profile entry that the app built
passes the library's `tools.check`. Nobody has opened a pull request
through it yet.

The check refuses an entry with values outside the ranges that the app
uses: EQ gains within ±12 dB, speaker levels from −24 to 10 dB, and
speaker distances that spread no more than 350 cm. The entries are
public domain (CC0 1.0).

## How it works

Each entry is one JSON file: `equalizers/<name>.json`, or
`profiles/<brand>/<model>/<name>.json`. An entry holds its author, a
description, and the item in the same shape as the backup file. Each push
to the library's `main` branch checks every entry, builds one
`index.json` with all of them, and publishes it on GitHub Pages. The app
reads that one file and adds an entry through the same import as a backup
file.
