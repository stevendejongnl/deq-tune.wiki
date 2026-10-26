# Development and tests

You need Python 3.13+ with uv, Node.js 22+, and a Go toolchain on your
`PATH`. The frontend's `typia` transform builds a native plugin on the
first install, which takes one to three minutes.

    make install
    make dev-sim        # the whole stack against a simulated DEQ
    make console        # change what the simulated DEQ reports

Open http://localhost:5173. `make help` lists every target.

## Tests

    make test           # backend (pytest) and frontend (vitest)
    make e2e-install    # once
    make e2e            # Playwright in a real browser, no hardware

`make e2e` builds the frontend and tests the build, the same bundle that
the Pi serves. The whole run takes about 15 seconds.

Rules the code follows:

- A test file sits next to the code it tests: `app/foo.py` and
  `app/test_foo.py`, `src/foo.ts` and `src/foo.test.ts`.
- No mocking library. A class takes a seam, such as a constructor
  parameter, and a test passes a small hand-written fake through it.
- A fake must stay true. `FakeDeq` follows rules measured from 217 real
  request and reply pairs, and tests pin it to captured replies byte for
  byte.
- jsdom logs "Could not parse CSS stylesheet" for nested CSS. That is
  jsdom, not a bug. Check styling in a real browser.

## The data contract

After a change to `backend/app/eq_data.py` or `backend/app/schemas.py`:

    make generate-dto

Commit `openapi.json` and `frontend/src/dto/generated/openapi.d.ts` with
the change.

## A real unit

`backend/scripts/check_real_deq.py` runs the read-only cold start against
a unit and prints what it read. `make check-real-deq` runs it.

## Translations

The UI text is in `frontend/src/i18n/locales/`. `en.json` is the source.
The other languages come from
[Hosted Weblate](https://hosted.weblate.org/projects/deq-tune/). See
`TRANSLATING.md`.

## Writing style

Comments, docstrings and commit messages use Simplified Technical English:
short sentences, active voice, one word for one meaning.
