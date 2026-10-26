# The DEQ protocol

The DEQ speaks a SysEx-style framing over Android Open Accessory (AOA).
`backend/app/deq_protocol.py` reads and writes it. The rules come from the
Sound & Tune app's own codec, and captured traffic with a real unit checked
them.

## A frame

    0xf0
    00 40 06            header A
    00 00 00 01         header B
    the payload, nibble-expanded: each byte becomes two, high nibble first
    0xf7

Nibble expansion keeps every payload byte below 0x80. The frame holds no
payload length, so a reader derives it from the frame size. **You cannot
read bytes off a raw frame by eye.** Decode it first.

The unpacked payload is little-endian:

| Bytes | Field |
|---|---|
| 0..1 | direction: 1 host to DEQ, 2 DEQ to host |
| 2..3 | command id |
| 4..7 | payload length minus 8 |
| 8..15 | transaction id, mirrored in the reply |
| 16.. | the command's own fields |

`backend/app/deq_commands.json` lists every command's fields in both
directions. A field width in it is a floor, not the truth: read a
configuration as "the rest of the payload".

## STATUS

The first four bytes of a reply's fields are STATUS, signed. Zero means
success. **Read STATUS before you call a reply a success.** A fast reply
with STATUS -5 looks like an answer.

| STATUS | Seen when |
|---|---|
| 0 | success |
| -5 | an opening `0x00` with no body, and other refusals |
| -6 | a volume write while the unit holds THROUGH |

## The cold start

The session opens with `0x00` and its 24-byte body. The unit answers each
frame with STATUS 0:

    0x00 sync   0x21 timeout   0x17 error flags   0x15 crash report
    0x03 firmware version      0x04 device id     0x0a user log
    0x20 USB conditioner table 0x09 settings blob 0x06 level block

The `0x00` body is a 16-byte constant from the app, then 8 zero bytes:

    a5 c5 43 84 7b 35 6c 8c 40 8b 70 16 79 ce 1f 11
    00 00 00 00 00 00 00 00

Without it, the unit answers STATUS -5 and ignores every later frame.

## Commands the backend writes

| Command | What |
|---|---|
| `0x0b` | source mode, then `0x1a` PLAY_READY, or the car stays silent |
| `0x0d` | volume. Refused (-6) under THROUGH, so the backend switches mode around it |
| `0x0f` | mute: a boolean on the wire, 1 muted, 0 playing |
| `0x1b` | system mute, around a speaker-mode change: 1, then 0 |
| `0x08` | the settings blob (2028 bytes), read with `0x09` first |
| `0x05` | DSP coefficient blocks. See [The DSP blocks](The-DSP-blocks) |

The backend never sends `0x16` (it erases the crash log), `0x1f` (a SET),
or `0x19` (it switches the unit's auto-save).

## The two other mutes

The unit has two mutes besides `0x0f`. The APK gives their values. No real
unit has answered either read yet.

| Command | Field | Values |
|---|---|---|
| `0x13` set, `0x14` get | SPEAKER_MUTE_STATES | a bitmask, a set bit mutes: `0x01` front left or high left, `0x02` front right or high right, `0x04` rear left or mid left, `0x08` rear right or mid right, `0x10` subwoofer, `0x20` rear subwoofer |
| `0x1b` set, `0x1c` get | MUTE_STATE | a boolean, as with `0x0f`: `1` sound off, `0` sound on |

The app builds and reads the bitmask in `b/g/e$f`. It maps only the right
rear subwoofer to `0x20`, and the left one to no bit. The app's `MUTE_STATE`
enum (1 SOUND_ON, 2 SOUND_OFF) never reaches the wire. A full push in the
app wraps its blocks in `0x1b`: `1` first, `0` last (emulator, 2026-10-26).

## Source modes

The wire value of `0x0b` is one less than the app's enum ordinal:

    0 STAND_ALONE      1 SP_GENUINE_SOURCE   2 MIX_GENUINE_SOURCE
    3 CAR_SOURCE       4 THROUGH             5 SP_OTHER_SOURCE
    6 MIX_OTHER_SOURCE 7 SP_GENUINE_PURE_SOURCE
    8 MIX_GENUINE_PURE_SOURCE

CAR_SOURCE plays the car's audio through the DSP, confirmed in a car.
SP_OTHER_SOURCE plays the audio that the gadget writes to its USB audio
function.

## The unit's identity

`0x03` returns the firmware version as a number: 514 is 0x0202, version
2.02. `0x04` returns the device id as ASCII text, not a number.
