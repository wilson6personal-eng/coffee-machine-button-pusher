# Button Pusher

An ESP8266 that presses a physical button when you tap a button in Home Assistant. A small servo swings an arm forward, holds for a second, then returns.

## Hardware

| Servo wire | Connect to |
| --- | --- |
| Yellow (signal) | D2 / GPIO4 |
| Red (power) | 5 V supply (not the 3.3 V pin) |
| Brown (ground) | Supply ground, shared with ESP8266 GND |

The physical button is wired between **D3 / GPIO0** and **GND**. The firmware enables the internal pull-up, so a press reads `LOW`.

Power the servo from a supply that can deliver the current spike. A brownout shows up as the board dropping off Wi-Fi exactly when the servo moves.

## Home Assistant entities

- **Push button** — runs one press cycle.
- **Turn angle** — 5 to 90 degrees, in 5 degree steps. 90 degrees is the full swing. The physical button uses the same setting.

## Flashing

1. Build with ESPHome (this project uses `esphome` 2026.11.2 and board `esp01_1m`).
2. First install over USB with ESPHome Web: **Connect**, then **Install** with the compiled `.bin`.
3. Do **not** use "Prepare for first use" on a board that already runs this firmware. It reinstalls the ESPHome starter image and wipes the servo entities.
4. Set Wi-Fi with the Wi-Fi icon, **Change Wi-Fi**, if the board has no stored credentials.
5. Later updates can go over the air on port 8266.

## Design notes

- `api: reboot_timeout: 0s` and `wifi: reboot_timeout: 0s` stop the board restarting just because Home Assistant is offline.
- `auto_detach_time: 1500ms` lets the servo rest instead of buzzing between presses.
- `ota:` is enabled so future changes can be pushed without USB.
- The script uses `mode: single`, so a second press during a cycle is ignored rather than queued.
