# The DSP blocks

The DEQ designs no filters of its own. Pioneer's app computes every
coefficient and sends the finished numbers in command `0x05`. One block
goes under each CONFIG_ID. `backend/app/deq_dsp.py` computes the same
numbers. Its tests check them against output captured from the app's own
designer library.

## A push

| Order | CONFIG_ID | Block | Size |
|---|---|---|---|
| 1 | 0 | levels: per source, per speaker, fader, balance | 28 bytes |
| 2 | 13 | equalizer | 2080 bytes |
| 3 | 10 | time alignment | 32 bytes |
| 4 | 11 or 12 | crossover, standard or network | 184 or 424 bytes |

Pioneer's app also sends CONFIG_ID 9, the switch block: RearSWEnabled and
three zero bytes. It sends it only when the speaker mode changes, so a
profile push leaves it out.

The unit answers a `0x05` write with a short acknowledgement that repeats
the CONFIG_ID. It never echoes the block.

## Coefficients

Little-endian Q27 fixed point: 2^27 means 1.0. A biquad is five int32
values, `[b0, b1, b2, -a1, -a2]`, normalised by `a0`. The equalizer
builder truncates towards zero, and the crossover builder rounds to
nearest. The wrong rule changes the bytes.

## The equalizer (13)

Two blocks of 4 channels by 13 biquads. Block 0 is the curve with the
factory cancelling EQ, block 1 without it. The 13 bands sit at 50, 80,
125, 200, 315, 500, 800, 1250, 2000, 3150, 5000, 8000 and 12500 Hz, all
with Q 4.7, at 44100 Hz. Before the design, the app spreads each band's
gain over the neighbouring bands of the same sign. `fit_equalizer_gains`
does the same.

## The time alignment (10)

Two 16-byte blocks of uint16 delays in samples, five slots used. The
nearest speaker gets the most delay.

## The crossover (11, 12)

Five filter slots. A profile names only slots 0 and 1, the front and rear
high-pass filters. The person sets the other slots on the DEQ itself. So a
push reads the unit's stored crossover from the settings blob and keeps
those slots. A Pass slot would write identity biquads over a filter that
somebody set.

## The levels (0)

Pioneer's app builds this block in Java (`b/e/ab`). The app's own builder
ran in an emulator, and `test_deq_dsp.py` pins its output. 28 signed
bytes:

| Bytes | What |
|---|---|
| 0..3 | level per source mode: Car, SP, MIX, SP OTHER |
| 4..9 | level per slot: FL, FR, RL, RR, subwoofer, rear subwoofer |
| 10..11 | fader: front and rear attenuation |
| 12..13 | balance: left and right attenuation |
| 14..19 | extended level per slot |
| 20..27 | constants `10 00 3e 00 ec 00 00 00` |

- A speaker level stays within -24..10 dB and is truncated towards zero:
  -1.5 dB reaches the unit as -1. -128 switches the speaker off.
- A fader value of +n attenuates the rear by n, and -n the front. 15 steps
  or more becomes -128. The balance negates its value first.
- The backend reads the unit's block with `0x06` CONFIG_ID 0 first. It
  changes only the profile's speakers, the fader and the balance. The
  source levels and the subwoofer keep the unit's values.
