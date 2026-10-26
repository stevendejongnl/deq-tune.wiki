# Hardware

| Part | Notes |
|---|---|
| Pioneer DEQ-S1000A2 | Tested with firmware 2.02. |
| Raspberry Pi Zero 2 W | Its USB data port must run as a USB device (a gadget). Other Pi models with a device-capable port may work. Nobody has tested one. |
| A USB cable from the DEQ's USB-A port to the Pi's data port | The Pi Zero 2 W has two micro-USB ports. Use the one marked USB, not PWR. |
| A power bank or a car USB supply for the Pi | See "Power" below. |
| An Android phone | For the car app. At the bench, any browser works. |

An ESP32-S3 board cannot take the Pi's place. The DEQ needs a high-speed
USB device, and the ESP32-S3's USB is full speed only (measured in the car
on 2026-10-26). A cheaper replacement needs a board with high-speed USB
device support. See [The ESP32-S3 probe](The-ESP32-S3-probe).

## How it connects

```
phone --Wi-Fi or Bluetooth--> Raspberry Pi --USB--> DEQ-S1000A2 --> car audio
```

The DEQ is a USB host. It expects an Android tablet with Pioneer's app on
its USB port. The Pi takes the place of that tablet: it answers the DEQ's
Android Open Accessory handshake. The Pi runs the backend and serves the
web app, and the phone talks to the Pi.

## Power

The DEQ has power while the car's accessory circuit is awake. An unlock
with no engine gives about two minutes. A drive gives the drive plus about
fifteen minutes.

The Pi takes power from the DEQ's USB port and from its own supply. When
the car goes to sleep, the Pi can brown out with it. The app reports
undervoltage in the header. A power bank that keeps the Pi up between
sessions helps, but the DEQ link still ends when the car sleeps.

## Radio

The Pi Zero 2 W's Wi-Fi is 2.4 GHz only. A head unit with wireless Android
Auto holds the phone's Wi-Fi in the car, so the phone cannot also join the
Pi's network there. That is why the car app uses Bluetooth Low Energy. See
[The car app](The-car-app).
