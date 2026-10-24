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

1. Open the settings page, then **Backup**, and tap **Save to a file**.
2. Follow the steps in the library's
   [CONTRIBUTING.md](https://github.com/stevendejongnl/deq-tune-library/blob/main/CONTRIBUTING.md).
   Its `tools.add_entry` makes the entry from your backup file. Its
   `tools.check` checks it.
3. Open a pull request. The same check runs on it.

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
