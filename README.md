# Sonos Volume Control — M5Stack Core + ESPHome

A physical volume remote for a Sonos speaker, built on an **M5Stack Core (ESP32 Basic Kit v2.7)** running [ESPHome](https://esphome.io) and driven through Home Assistant.

The three front buttons control volume and mute. The LCD shows what's playing and the current level, and blanks itself when idle.

![placeholder — add a photo of the device here](docs/device.jpg)

## Features

- **Button A (left)** — volume down, hold to repeat
- **Button B (middle)** — mute / unmute
- **Button C (right)** — volume up, hold to repeat
- 2% volume steps, adjustable via a substitution
- Now-playing display: track title and artist, falling back to the station name for radio and streaming sources
- Volume percentage, bar graph, and a play / pause / stop transport icon
- State is read back from Home Assistant, so the display stays correct when volume changes from the Sonos app or anywhere else
- Backlight blanks after 5 minutes of inactivity; any button press wakes it (the waking press doesn't change the volume)

## Hardware

M5Stack Core ESP32 Basic Kit v2.7 — nothing else required. No wiring, no soldering.

Relevant pins, all handled by the config:

| Function | GPIO |
| --- | --- |
| Button A / B / C | 39 / 38 / 37 (input-only, active low) |
| LCD (ILI9342C, via `mipi_spi` `M5CORE` preset) | CLK 18, MOSI 23, MISO 19, CS 14, DC 27, RST 33 |
| LCD backlight | 32 |
| Onboard speaker | 25 (held low to stop the idle hiss) |

## Setup

1. **Add the secrets.** Copy `secrets.yaml.example` to `secrets.yaml` and fill in your values. This file is gitignored.

2. **Point it at your speaker.** Edit the `substitutions` block at the top of `sonos-volume-control.yaml`:

   ```yaml
   sonos_entity: media_player.your_sonos_entity_here
   ```

   Find the exact entity ID in Home Assistant under **Developer Tools → States**.

3. **Flash over USB the first time.** The M5Stack Core uses a CH9102/CP210x serial chip — pick the port in the ESPHome dashboard. OTA works after that.

4. **Adopt the device in Home Assistant** when it's discovered.

5. **Enable action calls.** In the ESPHome integration, open the device → **Configure** → tick **"Allow the device to perform Home Assistant actions."** Without this the buttons do nothing — the volume calls are silently rejected.

## Tuning

Everything adjustable lives in `substitutions` at the top of the file:

| Key | Default | Notes |
| --- | --- | --- |
| `sonos_entity` | — | Your `media_player` entity |
| `volume_step` | `0.02` | Change per press, 0.0–1.0 |
| `screen_timeout` | `300s` | Idle time before the backlight blanks |
| `friendly_name` | `Lounge Sonos Control` | Also drawn at the top of the display |

## Notes and gotchas

- **`invert_colors: true` is required.** The `M5CORE` preset doesn't set it, and without it the whole screen renders as a photo negative.
- **`minimum_chip_revision: "3.1"`** shrinks the binary but makes it refuse to boot on an older ESP32. Remove it if you reuse this config on a different board.
- **`sram1_as_iram: true`** changes the memory layout — flash over USB, not OTA, the first time you enable it.
- **Fonts carry an explicit glyph list** covering ASCII plus common accented characters, because specifying `glyphs` replaces ESPHome's default set rather than extending it. Track names using Cyrillic, Greek, or CJK characters will render blank until those ranges are added.
- **Volume applies to the individual speaker**, not a Sonos group. Grouped playback needs the call retargeted at the group coordinator.
- **Sonos sometimes reports `idle` rather than `paused`** when a queue finishes, which shows the stop square instead of the pause bars.

## License

MIT — see [LICENSE](LICENSE).
