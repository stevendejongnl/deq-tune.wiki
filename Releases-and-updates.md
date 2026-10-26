# Releases and updates

## Releases

Each push to `main` runs the backend, frontend and end-to-end tests. When
they pass, semantic-release reads the conventional commit messages,
picks the next version, and creates a GitHub release. The workflow then
builds a container image and pushes it to GHCR.

| Commit type | Version change |
|---|---|
| `fix:` | patch |
| `feat:` | minor |
| `BREAKING CHANGE:` in the body | major |
| `docs:`, `test:`, `refactor:`, `chore:` | no release |

semantic-release finds the last release from the newest `v*` tag that
`main` can reach. **A rewrite of `main`'s history must move the tags
too.** Tags left on the old history made every release fail until
v1.15.0: semantic-release found no earlier version and tried to create
`v1.0.0` again.

## Never an old copy while the Pi answers

- **In a browser**, the page always comes from the Pi, which serves it
  with `Cache-Control: no-cache`. The app is not an installable PWA, and
  has no service worker that keeps a copy. When the Pi serves a newer
  build than the page on screen, the page reloads by itself, once per
  build, and never over unsaved edits.
- **In the car app**, the phone syncs its copy of the web app with the
  Pi's build. See [The car app](The-car-app).

## The container image

The image runs the backend and serves the web app. It cannot reach a DEQ,
because the USB link needs the Pi's gadget. Use it to run the app on
another machine.

## The release tarball

Each release also attaches `deq-tune-<version>.tar.gz` and its
`.sha256`. The tarball holds `VERSION`, the backend, the built web app
(`dist/`), `data/`, `conformance/` and `pi-gadget/`, in the layout that
the Pi runs from `/home/deq/deq-tune`.

## Updates on the Pi

`pi-gadget/deq_updater.py` runs from a timer every 30 minutes. It asks
GitHub for the latest release and writes what it found to
`/home/deq/deq-update-state.json`.

- **Automatic updates are on by default.** A run downloads a newer
  release, checks the SHA-256, unpacks it into a staging tree, and runs
  `uv sync` there while the Pi has internet. That fills uv's cache. It
  swaps the trees, keeps the old one as a rollback copy, and builds the
  backend's virtualenv again in the live tree from the cache. A
  virtualenv records its absolute path, so one built in the staging tree
  fails after the swap. Then it restarts the backend and waits for
  `/health`. A backend that does not start gets the old tree back.
- **The gadget waits for a moment with no DEQ session**, because a gadget
  restart ends a live session. The DEQ starts a new one within a second
  (measured 2026-10-26), but a session with no break is better. A backend
  restart keeps the session.
- **The Pi needs internet for an update.** In the car it has none, so it
  updates when it is on a Wi-Fi network with internet, such as at home.
- **Opt out** in the app (Settings → Updates), or with
  `{"automatic": false}` in `/home/deq/deq-update-settings.json`. A run
  then only reports the new version. The Update button, or the file
  `/home/deq/deq-update-request`, installs it once.
- **Right after it installs a release, it installs the release's changed
  programs** in `/usr/local/bin/`: the BLE bridge, its pairing rules and
  the updater itself. It keeps each old copy as `.prev` and restarts the
  bridge, also during a DEQ session: that drops the phone's Bluetooth link
  for a few seconds and leaves the DEQ alone. It updates only programs that
  the Pi has. A run with no new release leaves them alone.
- An updater from before 2026-10-26 cannot install programs. Copy the new
  `pi-gadget/deq_updater.py` to `/usr/local/bin/` once by hand. After that
  it updates itself.
- The updater does not update the systemd units or the other files in
  `/usr/local/bin/`.

### In the app

Settings → Updates shows the installed and the latest release, the last
check and its result, and the history. Its switch turns automatic updates
on or off. "Check and update now" asks the Pi to run the updater at once.
That needs the sudoers rule in `pi-gadget/README.md`; without it, the
request waits for the next timer run.

After an update, a note in the bottom-left corner says what is new, with a
link to the changelog. While automatic updates are off, a second note
offers the waiting release, with Update and Later.
