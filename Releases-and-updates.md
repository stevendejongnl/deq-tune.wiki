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

## Updates on the Pi

> **Planned.** Today a developer deploys to the Pi from a laptop.

The plan:

- Each release attaches a tarball with the backend, the built web app and
  the gadget, and a checksum.
- The Pi checks for a new release while a Wi-Fi network gives it internet.
  It installs the release by itself and keeps the previous version as a
  rollback copy.
- The backend can update during a live DEQ session. The gadget waits until
  no session is live, because a gadget restart during a session wedges the
  USB controller.
- After an update, the app shows a note in the bottom-left corner with the
  new version and a link to the changelog.
- Automatic updates can be switched off. The app then shows that a new
  version exists, with an Update button.
