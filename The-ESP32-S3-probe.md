# The ESP32-S3 probe

An ESP32-S3 board costs a fraction of a Raspberry Pi. `esp-gadget/` in the
repository holds firmware that checks whether the board can take the Pi's
place on the DEQ's USB port. It is a probe.

**Result (2026-10-26): the ESP32-S3 cannot replace the Pi.** The DEQ
needs a high-speed USB device, and the ESP32-S3's USB is full speed
only.

## What the probe covers

- The probe proves the USB link only. The backend (profiles, the EQ maths,
  the API) is Python and runs on the Pi. An ESP-only setup needs that logic
  somewhere else. Nobody has decided where.
- A desk test with a laptop as the host passed every stage on 2026-10-24.
- Car sessions on 2026-10-24, 25 and 26. The DEQ dropped the board at
  enumeration each time. See "The car sessions" below. No more car
  sessions are planned.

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

The probe keeps one record per boot in flash, for the last eight boots.
Each boot prints the earlier records on the COM port, so a car session
needs no laptop in the car. A desk test on 2026-10-25 gave:

    REPORT boot=17 reset=poweron alive_s=91 stage=6(sync) bus_at_ms=1047 mounts=2 suspends=1 resumes=0 unmounts=0
    REPORT   host="laptop" model="fake-deq-host" strings=6 audio_mode=1 unhandled_request=0
    REPORT   sync_status=0
    REPORT   held_s=18 replies_ok=12 refused=0 last_refusal=0 on 0x00 unanswered_keepalives=4 notifications=0

`reset` tells a power loss from a crash. `alive_s` is how long the board
stayed up. `held_s` ends at the last answered keepalive.

## The car sessions

On 2026-10-24 the board went into the DEQ's USB-A port with a plain USB-A
to USB-C cable, so the DEQ powered it. The DEQ showed its error at once.
The board booted four times. The last boot reached stage 1: a host was on
the bus, but no AOA request came. That firmware kept one record only, so
the earlier boots are lost.

A second session on 2026-10-25, with a record per boot, gave two answers:

- **Power.** On the DEQ's power alone, each boot lost power within about
  one second of the DEQ seeing the board. The DEQ's port cannot run the
  DevKit, and the DEQ flashes red. A car session needs a separate USB
  supply on the board's COM port.
- **Enumeration.** With that supply, the board stayed up. The DEQ came
  onto the bus, never configured the board and went quiet. The probe now
  counts the DEQ's descriptor reads to show where it stops.

Later sessions the same day recorded each request the DEQ sent. Each time
the DEQ read the device descriptor and the whole configuration
descriptor, then dropped the board. It read no strings and never sent the
accessory requests. Three configurations gave the same stop, the last one
a copy of the Pi's. The one difference left from the Pi is the speed: the
ESP32-S3's USB is full speed only, the Pi's is high speed.

## The speed test: the Pi at full speed

The Pi gadget has a switch, `MAX_SPEED`, that limits it to full speed and
changes nothing else. The test ran in the car on 2026-10-26:

- At full speed, the DEQ gave the Pi an address and then dropped it. It
  sent no accessory request, and it went to its error state. This is the
  same point where it drops the ESP32-S3.
- At high speed, the DEQ took the Pi at once.

So the DEQ needs a high-speed device, and the ESP32-S3 cannot do this
job. A replacement for the Pi needs a board with high-speed USB device
support.

## A probe session in the car

No session is planned. These steps stay for a successor board.

1. Flash the probe and read the records at home, to see that the board
   works.
2. In the car, power the board's COM port from a car USB supply. Then put
   the board's USB port into the DEQ's USB-A port in place of the Pi.
3. Wait one minute and note the LED colours of the board and the DEQ.
4. At home, plug in the COM port and read the records.

Build, flash and the desk test are in `esp-gadget/README.md`.
