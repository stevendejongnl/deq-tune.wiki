# The ESP32-S3 probe

An ESP32-S3 board costs a fraction of a Raspberry Pi. `esp-gadget/` in the
repository holds firmware that checks whether the board can take the Pi's
place on the DEQ's USB port. It is a probe, not a replacement yet.

## What works today

- The probe proves the USB link only. The backend (profiles, the EQ maths,
  the API) is Python and runs on the Pi. An ESP-only setup needs that logic
  somewhere else. Nobody has decided where.
- A desk test with a laptop as the host passed every stage on 2026-10-24.
- **Nobody has run the probe against a real DEQ yet.** A car session must
  show whether the DEQ configures the board and answers it.

## The board

An ESP32-S3-DevKitC-1 (ESP32-S3-WROOM-1-N16R8) with two USB-C ports:

| Port | Job |
|---|---|
| **USB** (the chip's USB-OTG) | the link: into the DEQ's USB-A port, or into a laptop for the desk test |
| **COM** (a serial chip) | flashing and the report |

## What the probe does

It copies what the DEQ needs, which the Pi gadget found:

1. Android Open Accessory protocol version 2.
2. Answers to the accessory requests before the host configures the device.
3. An audio function in front of the accessory interface (UAC1, a
   microphone terminal, 44100 Hz, 16-bit stereo). The probe streams
   silence.

Then it sends the same frames as the Pi gadget does on its own:
`COMMAND_SYNC`, the read-only cold start and a keepalive every nine
seconds. It writes nothing to the unit's settings.

The RGB LED shows the stage reached:

| # | Stage | LED |
|---|---|---|
| 0 | waiting for a host | dim blue |
| 1 | a host is on the bus | blue |
| 2 | `GET_PROTOCOL` arrived, answered 2 | purple |
| 3 | six identification strings and `SET_AUDIO_MODE` | magenta |
| 4 | `START`, and the board came back as `18d1:2d04` | orange |
| 5 | the host configured the accessory | yellow |
| 6 | `COMMAND_SYNC` drew a reply with STATUS 0 | teal |
| 7 | keepalives held the link for 60 seconds | green |

Red means the DEQ refused a frame.

## The report

The probe saves its stages and counts in flash. At the next boot it prints
them on the COM port, so a car session needs no laptop in the car. The desk
test on 2026-10-24 gave:

    REPORT boot=9 last_stage=7(hold) best_stage=7(hold) held_s=72
    REPORT host="laptop" model="fake-deq-host" audio_mode=1 unhandled_request=0
    REPORT sync_status=0 replies_ok=18 refused=0 last_refusal=0 on 0x00 notifications=0
    REPORT unanswered_keepalives=15

`held_s` ends at the last answered keepalive. Keepalives with no reply
count in `unanswered_keepalives`.

## A car session

Not run yet. The plan:

1. Flash the probe and read one report at home, to see that the board works.
2. In the car, put the board's USB port into the DEQ's USB-A port in place
   of the Pi. Power the car's accessory circuit.
3. Wait two minutes and note the LED colour.
4. At home, plug in the COM port and read the report.

Build, flash and the desk test are in `esp-gadget/README.md`.
