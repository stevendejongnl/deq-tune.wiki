# DEQ Tune

DEQ Tune edits the sound of a car with a Pioneer DEQ-S1000A2 processor. It
replaces the equalizer and sound-profile part of Pioneer's Sound & Tune app
with a web app. A Raspberry Pi in the car holds the USB link to the DEQ, and
a phone or a laptop controls it.

This project is not made by, or connected to, Pioneer.

## For car owners

1. [Hardware](Hardware): what you need, and how it connects.
2. [Installing on the Pi](Installing-on-the-Pi)
3. [First run](First-run): Wi-Fi, the access point, and the first link.
4. [The car app](The-car-app): control from Android Auto, over Bluetooth.
5. [Using the app](Using-the-app): profiles, the EQ library, volume and mute.
6. [Community library](Community-library): car profiles and EQs that others shared.
7. [Troubleshooting](Troubleshooting)

## For developers

1. [Architecture](Architecture): the pieces and how they talk.
2. [The DEQ protocol](The-DEQ-protocol): frames, the cold start, and STATUS.
3. [The DSP blocks](The-DSP-blocks): what a profile push sends.
4. [The Pi gadget](The-Pi-gadget): the USB side, and its traps.
5. [The ESP32-S3 probe](The-ESP32-S3-probe): a cheaper board on the USB link. It cannot replace the Pi: the DEQ needs a high-speed USB device.
6. [Development and tests](Development-and-tests)
7. [Releases and updates](Releases-and-updates)

The code is in the [repository](https://github.com/stevendejongnl/deq-tune).
Its `README.md` and `pi-gadget/README.md` hold the detail behind these pages.
