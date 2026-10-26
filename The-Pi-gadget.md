# The Pi gadget

`pi-gadget/deq_accessory.py` makes the Pi look like an Android tablet that
runs Pioneer's app. It builds a USB gadget in configfs with two functions:
the Android accessory and a USB audio source. `pi-gadget/README.md` in the
repository has the full detail.

## What a reimplementation must get right

Four bugs, each paid for with a car session.

1. **Open with `0x00`, and give it its 24-byte body.** Captured app traffic
   starts mid-session, so a copy of it gets the opening command wrong.
2. **Put the accessory interface at index 2.** A real tablet's audio
   function has two interfaces, so audio takes 0 and 1. With the accessory
   at 0, the link died after 1.4 to 6 seconds.
3. **Make the audio function a source** (gadget to host): `p_chmask 3`,
   `c_chmask 0`.
4. **Make a feed that dies say so.** The gadget checks its audio feed on
   each keepalive.

An accessory-only device (`0x2D00`) gets no `SET_CONFIGURATION` from the
DEQ at all. The audio function must stay.

## Two kernel drivers

| Driver | Why |
|---|---|
| `f_accessory/` | Android's accessory function. Mainline Linux never merged it, so the repository vendors it. |
| `f_uac1_deq/` | A UAC1 audio function with the descriptors of the tablet that Pioneer's app ran on. |

## The relay

The gadget relays whole frames to the backend over
`/run/deq-accessory.sock`. While a backend holds the socket, the gadget
sends nothing of its own. When the backend detaches, the gadget sends
keepalives until the backend comes back.

`build_frame` in the gadget repeats the backend's encoder, because the Pi
runs that file with no backend beside it.
`backend/app/test_pi_gadget_encoder.py` checks that both give the same
bytes.

Before the handshake, the gadget logs each change of the USB controller's
state and the speed it negotiated. The state log polls, so a host that
drops the device within one poll can leave no line there. `dmesg` on the
Pi shows each enumeration.

## The speed switch

`MAX_SPEED` in `deq_accessory.py` is the bus speed the gadget offers. It
stays `"high-speed"`. `"full-speed"` exists for one test, which asks
whether the DEQ drops a full-speed device: the ESP32-S3 is full speed only
(see [The ESP32-S3 probe](The-ESP32-S3-probe)).

The test ran in the car on 2026-10-26. At full speed the DEQ gave the Pi
an address and then dropped it: `dmesg` showed `new device is
full-speed` and `new address 1`, then nothing, and the DEQ went to its
error state. At high speed the handshake came within a second. So the
DEQ needs a high-speed device.

## Traps

- **A gadget restart ends a live session.** The DEQ enumerates the new
  gadget within a second and handshakes again, with no replug (measured
  twice on 2026-10-26). A backend restart keeps the session.
- **Do not add a network function to the gadget.** It changes the
  interface numbering that the DEQ depends on.
- **The gadget log holds NUL bytes.** Read it with `grep -a`.
- **The `description` string is a dead end.** The DEQ sends "Supported
  application is not installed." on every handshake, also to a tablet with
  the real app installed.
