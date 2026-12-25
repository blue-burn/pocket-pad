# pocket-pad
<img width="1600" height="702" alt="screenshot-pad3" src="https://github.com/user-attachments/assets/b7b41b88-0462-4a99-acdb-693b400833c4" />
<img width="1600" height="702" alt="screenshot-pad4" src="https://github.com/user-attachments/assets/db0b07b1-a92f-4615-9341-38f5f083c8b5" />
<img width="1361" height="693" alt="image" src="https://github.com/user-attachments/assets/6176d1d5-513b-4495-a8c8-8e7f56751e04" />



A customizable virtual gamepad for your PC with Wi-Fi and USB support. Turn an Android phone into a virtual Xbox 360 / DualShock 4 controller (plus optional keyboard & mouse) using the PocketPad app and a small Python server.

---

## Files in this folder

| File | Description |
| --- | --- |
| `pocketpad.apk` | PocketPad Android companion app (`com.pocketpad.app`, v1.0.0, 43,319,880 bytes) |
| `pocket-win.zip` | Windows PC server bundle → contains `pocket-win/serverbat.zip` (`pocketpad.bat` + `server.py`) |
| `pocket-linux.zip` | Linux PC server bundle → contains `pocket-linux/serverbash.zip` (`pocketpad.sh` + `server.py`) |
| `README.md` | This overall guide (standalone file, not bundled inside the archives) |

**Android app details** (extracted from an installed device via `adb`):

| Field | Value |
| --- | --- |
| Package | `com.pocketpad.app` |
| Version | `1.0.0` (versionCode `1`) |
| Android | minSdk 26 (Android 8.0), targetSdk 36 |
| SHA-256 | `dcf61df6df97ddbeb00918349647186816261164344eeab16b717af7ddcf2889` |
| Permissions | `INTERNET`, `ACCESS_NETWORK_STATE`, `CAMERA` (QR pairing), `VIBRATE` |
| Features | QR pairing (ML Kit barcode), Wi-Fi / USB modes, HMAC-authenticated input |

`server.py` SHA-256: `81fa2a8cd0287cfba1ad41d11bea470a0b324a7d1c4fb84373f2570e295be071`

---

## Platform bundles

| Bundle | Platform | Launcher | Virtual pad backend |
| --- | --- | --- | --- |
| `pocket-win.zip` | Windows 10/11 | `pocketpad.bat` | `vgamepad` + ViGEmBus (Xbox 360 / DS4), `SendInput` for keyboard/mouse |
| `pocket-linux.zip` | Linux | `pocketpad.sh` | `python-evdev` + `/dev/uinput` (Xbox 360 / DS4), `uinput` for keyboard/mouse |

Both PC zips are nested: extract the outer zip, then extract the inner `serverbat.zip` / `serverbash.zip` into the same folder so the launcher sits next to `server.py`.

```
pocket-win.zip                       pocket-linux.zip
└── pocket-win/                      └── pocket-linux/
    └── serverbat.zip                    └── serverbash.zip
        ├── pocketpad.bat                    ├── pocketpad.sh
        └── server.py                        └── server.py
```

---

## Requirements

- **Python 3.10+** on the PC (plus `python3-venv`, `python3-pip`, `gcc`, `python3-dev` on Linux)
- **Android 8.0+ phone** with `pocketpad.apk` installed
- **Wi-Fi mode:** PC and phone on the same LAN; server binds the auto-detected LAN IP (never `0.0.0.0`), advertises via mDNS (`_pocketpad._tcp.local.`)
- **USB mode:** Android USB debugging enabled + `adb` (Android `platform-tools`) in PATH or `--adb <path>`; uses `adb reverse tcp:7777 tcp:7777`
- **Windows only:** [ViGEmBus driver](https://github.com/nefarius/ViGEmBus/releases)
- **Linux only:** writable `/dev/uinput` and `python-evdev`; `xdotool` for `--detect-game` on X11

First launcher run creates `.venv` and installs:

- Windows: `qrcode>=7.4`, `zeroconf>=0.132`, `vgamepad>=0.1.0`
- Linux: `qrcode>=7.4`, `zeroconf>=0.132`, `evdev>=1.6.0`

---

## Quick start

### Windows

```bat
1. Install pocketpad.apk on the phone (allow installation from unknown sources if prompted)
2. Install the ViGEmBus driver (once)
3. Extract pocket-win.zip, then serverbat.zip into pocket-win/
4. Double-click pocketpad.bat   (first run installs libraries into .venv)
5. Scan the printed QR code in the PocketPad app and confirm the 6-digit PIN
```

### Linux

```bash
# One-time uinput setup
sudo modprobe uinput
echo 'KERNEL=="uinput", MODE="0660", GROUP="input"' | sudo tee /etc/udev/rules.d/99-pocketpad.rules
sudo usermod -aG input "$USER"   # log out and back in

# Install pocketpad.apk on the phone
# Extract pocket-linux.zip, then serverbash.zip into pocket-linux/
cd pocket-linux
chmod +x pocketpad.sh
./pocketpad.sh                   # first run installs libraries into .venv
# Scan the printed QR code in the PocketPad app and confirm the 6-digit PIN
```

Pass options directly to either launcher to skip the menu, e.g. `pocketpad.bat --mode usb` or `./pocketpad.sh --emulate ds4 --pin 123456`.

---

## Launcher menu (both platforms)

| Choice | Option | Description |
| --- | --- | --- |
| `1` | *(none)* | Start — auto (Wi-Fi + USB), default |
| `2` | `--mode wifi` | Wi-Fi only |
| `3` | `--mode usb` | USB cable only (`adb`) |
| `4` | `--emulate ds4` | Emulate PlayStation DualShock 4 (default: Xbox 360) |
| `5` | `--detect-game` | Auto layout switch per game (foreground window) |
| `6` | `--list-devices` | Check setup (driver/uinput, network, `adb`) |
| `7` | `--forget-all` | Forget all remembered phones |
| `8` | custom | Enter your own options |
| `0` | — | Quit |

### `server.py` options

`--port N` (default `7777`) · `--mode {wifi,usb,auto}` · `--emulate {xbox,ds4}` · `--no-qr` · `--bind IP` · `--name NAME` · `--pin 6-DIGITS` · `--adb PATH` · `--detect-game` · `--no-remember` · `--forget-all` · `--list-devices` · `--debug`

---

## Protocol & security

- **Wi-Fi:** TCP control channel (pairing, rumble, game name) + UDP input stream on port `7777`.
- **USB:** single framed TCP stream over `adb reverse` with `TCP_NODELAY` (UDP isn't forwarded by `adb reverse`).
- **Wire format:** protocol v1, little-endian; 65-byte input packets (61-byte body + 4-byte HMAC-SHA256 tag), mirrored in the Android app (`PocketPadProtocol.kt`). Session keys are derived via HMAC-SHA256 from the pairing secret, token and nonce.
- **Pairing:** QR code or random 6-digit PIN (override with `--pin`); paired phones can be remembered in `~/.pocketpad/trusted.json`.
- **Fail-safe:** after 1.5 s without authenticated input, all buttons and axes are released.
- **Extra features:** rumble/force feedback, keyboard/mouse remaps, and optional foreground-game detection for automatic layout switching.

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Windows: "ViGEmBus driver is not installed" | Install [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases), rerun `pocketpad.bat` |
| Linux: `/dev/uinput` missing / not writable | `sudo modprobe uinput`, add the udev rule and `input` group (log out/in), or run once with `sudo` |
| `pip` / `evdev` build failure (Linux) | Install `gcc python3-dev linux-libc-dev` (or distro equivalents) |
| `adb not found` | Install Android `platform-tools`, add to PATH, or pass `--adb <path>` |
| Launcher can't find `server.py` | Extract the inner zip so the launcher and `server.py` are in the same folder (Linux: or set `POCKETPAD_SERVER`) |
| `No LAN IP detected` | Connect to a network, or pass `--bind <ip>` |
| `Could not open port 7777` | Change `--port`, allow TCP+UDP 7777 through the firewall |
| Phone can't pair | Use the printed QR code and PIN; check firewall, same LAN or USB debugging |
| Controller doesn't appear / stops responding | Run option `6` (`--list-devices`), check `adb devices` / driver or uinput, then restart and re-pair |
