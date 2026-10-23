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
  restart during a session wedges the USB controller. A backend restart
  is safe.
- **The Pi needs internet for an update.** In the car it has none, so it
  updates when it is on a Wi-Fi network with internet, such as at home.
- **Opt out** with `{"automatic": false}` in
  `/home/deq/deq-update-settings.json`. A run then only reports the new
  version. Create `/home/deq/deq-update-request` to install it once.
- The updater does not update the systemd units or the files in
  `/usr/local/bin/`.

> **Planned.** The web app will show a note in the bottom-left corner
> after an update, with the new version and a link to the changelog. It
> will also offer the opt-out, and an Update button while automatic
> updates are off.
