# Installing on the Pi

> **Status.** These steps describe the Pi that runs this project today.
> Nobody has run them in order on a fresh Pi yet. An installer that
> downloads each release is planned. Until then, expect to adapt a step.

## 1. The operating system

The working Pi runs Raspberry Pi OS based on Debian 13 (trixie), 64-bit,
kernel 6.18. Flash the Lite image. Create the user `deq`, because the
systemd units and paths use that name. Set up Wi-Fi and SSH in the imager.

## 2. USB device mode

Add this line to the `[all]` section of `/boot/firmware/config.txt`:

    dtoverlay=dwc2,dr_mode=peripheral

Without it, the gadget reports "No USB device controller found".

## 3. Packages

    sudo apt install python3-dbus python3-gi bluez linux-headers-rpi-v8 build-essential

`python3-dbus` and `python3-gi` serve the BLE bridge. The kernel headers
serve the two drivers in the next step.

## 4. The two kernel drivers

Copy `pi-gadget/f_accessory/` and `pi-gadget/f_uac1_deq/` to the Pi. Build
and install each one on the Pi:

    cd f_accessory && make && sudo make install
    cd ../f_uac1_deq && make && sudo make install

Load the accessory driver at boot:

    echo usb_f_accessory | sudo tee /etc/modules-load.d/deq.conf

Do not copy files to this Pi with `scp`. It produced zero-byte and spliced
files. Pipe a tar over `ssh`, and compare `md5sum` on both ends.

## 5. The backend and the web app

Install [uv](https://docs.astral.sh/uv/) for the user `deq`. Put the
repository's `backend/` in `/home/deq/deq-tune/backend`, and run `uv sync`
there once, while the Pi has internet.

Build the frontend on another machine, because `npm` is too heavy for a Pi
Zero: `cd frontend && npm install && npm run build`. Copy the result to
`/home/deq/deq-tune/dist`. The backend serves the web app from there.

The database is `/home/deq/deq.db`. It stays outside the code tree, so a
new version keeps your profiles.

## 6. The gadget and the services

| File in `pi-gadget/` | Goes to |
|---|---|
| `deq_accessory.py` | `/home/deq/deq_accessory.py` |
| `deq_ble_bridge.py`, `deq_portal.py`, `deq-access-point.sh`, `deq-heartbeat.sh`, `deq-session-record.sh`, `deq-wifi-recover.sh` | `/usr/local/bin/`, executable |
| `deq_wifi_networks.py` | `/usr/local/bin/deq-wifi-networks`, executable |
| `deq_tls_proxy.py` | `/home/deq/deq-tune/pi-gadget/` |
| every `.service` and `.timer` | `/etc/systemd/system/` |
| `deq-tune.avahi.service` | `/etc/avahi/services/deq-tune.service` |

The Wi-Fi helper needs one sudoers rule, and nothing more:

    echo 'deq ALL=(root) NOPASSWD: /usr/local/bin/deq-wifi-networks' \
        | sudo tee /etc/sudoers.d/030-deq-wifi-networks
    sudo chmod 440 /etc/sudoers.d/030-deq-wifi-networks

Then enable the services:

    sudo systemctl daemon-reload
    sudo systemctl enable --now deq-accessory deq-backend deq-ble-bridge \
        deq-access-point deq-portal deq-heartbeat deq-session-record \
        deq-wifi-recover.timer

The Avahi file announces the web app on the network as `_deq-tune._tcp`,
port 8420. The car app uses it to find the Pi on your home Wi-Fi with no
address. Check it from another machine with
`avahi-browse -rt _deq-tune._tcp`. When it does not show, run
`sudo systemctl reload avahi-daemon`.

`deq-tls-proxy` needs a certificate in `/home/deq/deq-tls/`. Skip it unless
you want to install the web app as a PWA.

## 7. Automatic updates

Copy `pi-gadget/deq_updater.py` to `/usr/local/bin/`, and
`deq-updater.service` and `deq-updater.timer` to `/etc/systemd/system/`.
Then:

    sudo systemctl daemon-reload
    sudo systemctl enable --now deq-updater.timer

For the app's Update button, add one sudoers rule:

    echo 'deq ALL=(root) NOPASSWD: /usr/bin/systemctl start --no-block deq-updater.service' \
        | sudo tee /etc/sudoers.d/031-deq-updater
    sudo chmod 440 /etc/sudoers.d/031-deq-updater

From then on the Pi installs each new release by itself while it has
internet. See [Releases and updates](Releases-and-updates).

## 8. The access point

On the Pi, with its client Wi-Fi connected:

    ./configure-access-point.sh "your own key"

See [First run](First-run).
