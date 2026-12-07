# QMK firmware for the Kisnt KN85

Pre-built [QMK](https://qmk.fm) firmware with [VIA](https://usevia.app) support for the
**Kisnt KN85** (Retro Beige) 85-key wired / 2.4 GHz / Bluetooth keyboard.

Binaries are published as [GitHub releases](https://github.com/rarcos/kn85_qmk/releases).
The source code lives on the `kn85` branch of
[rarcos/qmk_firmware](https://github.com/rarcos/qmk_firmware/tree/kn85)
(a fork of [SonixQMK](https://github.com/SonixQMK/qmk_firmware)), in `keyboards/kisnt/kn85`.

> **Warning:** there is currently **no way back to the stock firmware**. The stock image extracted
> from the vendor updater flashes, but the keyboard then fails to show up on USB. Only flash
> this firmware if you are fine with keeping QMK.

## Hardware

| | |
|---|---|
| MCU | HFD1101KBA (rebranded Sonix SN32F248B) |
| Wireless | WCH CH582F module (2.4 GHz dongle + Bluetooth, 3 slots) |
| Bootloader | Sonix ROM bootloader, USB `0c45:7040` |

## Features

* Per-key RGB with the QMK RGB Matrix effects, configurable from VIA (effect, speed, colour, brightness)
* VIA keymap editing, 4 layers (Windows base + Fn, Mac base + Fn), selected by the Win/Mac switch
* Wired, 2.4 GHz and Bluetooth (3 slots), selected by the mode switch
* Caps Lock and Scroll Lock indicators (green), battery indicator (green = charged,
  red = charging, blinking red = low battery)
* Deep sleep on battery after 10 minutes idle; RGB turns off after 5 minutes idle on wireless

## Fn layer

| Keys | Function |
|---|---|
| Fn + Esc | Enter the bootloader (for flashing) |
| Fn + F1 / F2 | Screen brightness down / up |
| Fn + F3 / F4 | Mission Control / Launchpad (Mac layer only) |
| Fn + F7 / F8 / F9 | Previous / play-pause / next track |
| Fn + F10 / F11 / F12 | Mute / volume up / volume down |
| Fn + Pause | Scroll Lock |
| Fn + Win | Lock / unlock the Windows key (Windows layer only) |
| Fn + Q | 2.4 GHz (hold 3 s to pair) |
| Fn + W / E / R | Bluetooth slot 1 / 2 / 3 (hold 3 s to pair) |
| Fn + Home | RGB on / off |
| Fn + Insert / Page Up | Next / previous RGB effect |
| Fn + Up / Down | RGB brightness up / down |
| Fn + Right / Left | RGB effect speed up / down |
| Fn + Delete | RGB hue |
| Fn + End / Page Down | RGB saturation up / down |

The channel key blinks while connecting (slow) or pairing (fast) and stays on briefly once
connected: green for 2.4 GHz, blue for Bluetooth.

## Flashing

You need [SonixFlasherC](https://github.com/SonixQMK/SonixFlasherC).

1. Download `kn85_via_firmware.bin` from the latest release and check it against `SHA256SUMS`.
2. Connect the keyboard with the USB cable and put it in the bootloader. The keyboard
   appears as USB device `0c45:7040` and the lighting stops.
   * From QMK: press **Fn + Esc**.
   * From the stock firmware: skip this step and flash it in place with
     `sonixflasher -v 05ac/024f -r hfd -f kn85_via_firmware.bin` (use the USB ID shown by `lsusb`).
   * Recovery, if nothing else works: open the case and short **pin 3 of the MCU (BOOT)** to GND
     while plugging the cable in.
3. Flash:

       sonixflasher -v 0c45/7040 -f kn85_via_firmware.bin

The keyboard restarts by itself when flashing completes.

## Using VIA

VIA does not know this keyboard yet, so its definition has to be loaded by hand:

1. Open [usevia.app](https://usevia.app) in a Chromium-based browser.
2. In **Settings**, enable **Show Design tab**.
3. In **Design**, load `kn85_via.json` from the release.
4. In **Configure**, click **Authorize device** and pick **Kisnt KN85**.

On Linux, the browser needs access to the keyboard's hidraw device (a udev rule for
`0c45:8006`).

## AI disclaimer

This firmware was developed with the help of an AI assistant (Claude, by Anthropic). The reverse
engineering of the stock firmware, the wireless protocol, the code and this documentation were
largely produced by the AI under human direction. Every feature listed as working was tested on a
real KN85, but the code has not been independently reviewed. Use it at your own risk.

## License

QMK is licensed under the GNU GPL v2 or later; these binaries are built from the source linked above,
under the same license.
