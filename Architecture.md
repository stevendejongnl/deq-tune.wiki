# Architecture

```
browser / car app
   |  HTTP (Wi-Fi) or the same calls over BLE GATT
   v
deq_ble_bridge.py ----+
                      v
backend (FastAPI, port 8420) --Unix socket--> deq_accessory.py (USB gadget) --USB--> DEQ
   |                                                     ^
SQLite /home/deq/deq.db                     the DEQ's AOA handshake, configfs
```

## The backend owns the link

The backend, not the browser, drives the DEQ. So the app needs no WebUSB
and works in every browser. `LinkKeeper` (`backend/app/deq_device.py`)
connects by itself and again after each drop. The frontend only reads
`/api/device` and reports the link.

## The gadget holds the USB handle

`pi-gadget/deq_accessory.py` builds the USB gadget in configfs, answers the
DEQ's accessory handshake, and relays whole frames to the backend over
`/run/deq-accessory.sock`. While a backend is attached, the gadget sends
nothing of its own. When the backend detaches, the gadget keeps the link
alive with keepalives. So a backend restart keeps the DEQ session. See
[The Pi gadget](The-Pi-gadget).

## Transports

`DEQ_TRANSPORT` picks how the backend reaches a DEQ:

| Value | Reaches |
|---|---|
| `accessory` | A real DEQ, through the Pi's gadget. The production value. |
| `usb` | A DEQ on a host port, with the `usb` extra (`uv sync --extra usb`). |
| `simulator` | `FakeDeq` plus a state file that `make console` edits. For frontend work. |
| `fake` | `FakeDeq` alone. The end-to-end tests use it. |

`FakeDeq` (`backend/app/testing/fake_deq.py`) answers by rules measured
from real traffic, and tests pin it to captured replies byte for byte.

## Profiles and EQs

A profile describes the car. An EQ describes a taste in music. The DEQ
plays their sum. The backend stores three choices in SQLite: the active
profile, the active EQ, and the source mode. It pushes them on every new
link.

## The data contract

The backend's Pydantic models (`eq_data.py`, `schemas.py`) are the one
source of truth. `openapi.json` is exported from them, and the frontend
generates its DTOs from that file. The frontend's API client checks each
request and reply with `typia.assert`, so a shape mismatch fails at the
API boundary.

## The car app

A separate Android app carries the web app and sends its API calls over
BLE to `deq_ble_bridge.py`, which relays them to the backend on the Pi's
own `127.0.0.1:8420`. See [The car app](The-car-app).
