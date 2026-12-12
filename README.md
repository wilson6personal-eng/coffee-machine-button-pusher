# Coffee machine button pusher

An ESP8266 that presses a coffee machine's physical button, with a light sensor so Home Assistant can tell whether the machine is running. Controlled from a Home Assistant dashboard.

## Hardware

| Part | Connection |
| --- | --- |
| Servo signal (yellow) | D2 / GPIO4 |
| Servo power (red) | 5 V supply, not the 3.3 V pin |
| Servo ground (brown) | Supply ground, shared with ESP8266 GND |
| Push button | D3 / GPIO0 and GND (internal pull-up) |
| LDR leg 1 | 3V3 |
| LDR leg 2 | A0, and the 10 kΩ resistor |
| 10 kΩ leg 2 | GND |

```
   3V3 ────[ LDR ]────┬──── A0
                      │
                   [10kΩ]
                      │
                     GND
```

Reading behaviour: covered ≈ 0.04 V, well lit ≈ 2.2 V.

**Sensor placement matters more than the circuit.** Shade the LDR from room light with a short tube of tape, and aim it at a surface that is lit whenever the machine runs. Pointing it at a blinking indicator makes the reading alternate between 0 % and 100 %, which makes any threshold rule unusable.

## Firmware (ESPHome)

`firmware/button-pusher.yaml`

- Servo press cycle on `push_once`, also triggered by the physical button
- Turn angle slider, 5–90 degrees
- ADC light sensor on A0, sampled every 100 ms, median-filtered, published every 1 s
- Flashing detection: counts transitions between ≤10 % and ≥90 %, sets `Flashing` after three within three seconds
- Wi-Fi credentials from `secrets.yaml` (`!secret wifi_ssid`, `!secret wifi_password`)
- OTA enabled on port 8266

### Flashing a new board

1. Build: `esphome compile firmware/button-pusher.yaml`
2. ESPHome Web → Connect → the small **Install** icon → choose the factory `.bin`
3. Never press **Prepare for first use** — it reinstalls the ESPHome starter image and removes every entity

## Home Assistant

Exported configuration lives in `home-assistant/`:

| File | Contents |
| --- | --- |
| `dashboard-iot.json` | The IoT dashboard view |
| `automation-coffee_machine_verdict.json` | Power state from brightness |
| `script-coffee_toggle.json` | Single press on the servo |
| `entities.json` | The entities this project depends on |

### Entities

- `button.button_pusher_push_button` — one servo press
- `number.button_pusher_turn_angle` — servo travel
- `sensor.coffee_machine_button_pusher_light_percent` — brightness 0–100 %
- `sensor.coffee_machine_button_pusher_flash_count` — light/dark transitions since boot
- `binary_sensor.coffee_machine_button_pusher_flashing` — true when the light alternates rapidly
- `input_boolean.coffee_machine_on` — **Power state**
- `input_number.coffee_machine_threshold` — brightness at which the machine counts as on
- `input_number.coffee_solid_seconds` — hold time before switching on

### Logic

- **Power state → On**: brightness at or above threshold + 5, held continuously for the hold time.
- **Power state → Off**: brightness at or below threshold − 5, applied immediately.
- The ±5 band is hysteresis, so the state does not chatter at the boundary.
- **Flashing** is independent of Power state: it only reports that the light is alternating.

## Troubleshooting

- **Entities missing**: the board is running the starter firmware. Flash the project firmware again.
- **Flash count climbs while nothing is blinking**: the sensor is picking up a blinking lamp or a swinging shadow. Shield and re-aim it.
- **Power state disagreeing with the machine**: the verdict is only as good as the light reaching the sensor. Either fix the placement, or change the rule to follow the last command.
- **Readings pinned at 0 % or 100 %**: recalibrate the percentage against measured volts using Home Assistant history.

## Repository layout

```
firmware/            ESPHome configuration
home-assistant/      Exported dashboard, automation and script
specs/               Spec Kit specifications
```
