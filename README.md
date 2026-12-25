# Toto IR

ESPHome configuration for an ESP32 that controls a Toto Washlet TCF801CG over
infrared, plus the list of IR codes known so far. Tested with the remote
D51035Z.

The ESP32 does two things:

1. **Fewer automatic actions in the dark.** A light sensor watches the room
   light. When the light goes on, the ESP32 turns auto bowl clean on and opens
   the lid; when it goes off, it closes the lid and turns auto bowl clean and
   auto open/close off.
2. **Home Assistant control.** Every known code is available as an entity, and
   any code can be sent from the "Send raw code" text field. Codes received
   from the remote update the entities.

## Files

| File | What it holds |
| ---- | ------------- |
| [codes.md](codes.md) | The known codes and what they do |
| [toto-ir.yaml](toto-ir.yaml) | ESPHome configuration of the ESP32 |
| [toto-ir/](toto-ir/) | Templates for buttons, switches, sliders and selects, included by `toto-ir.yaml` |
| [secrets.yaml.example](secrets.yaml.example) | The secrets `toto-ir.yaml` needs |
| [LICENSE](LICENSE) | MIT |

## Protocol

Each command is one 16-bit `code`: the high byte selects the function, the
low byte carries its parameter. ESPHome's `toto` protocol sends it after a
`0x0802` header, least significant bit first, followed by an XOR checksum,
and repeats the frame three times. The 16-bit `code` was added in ESPHome
2026.12.0 ([esphome/esphome#22254](https://github.com/esphome/esphome/pull/22254)).

## Hardware

| GPIO | Use |
| ---- | --- |
| 34 | Light sensor (ADC, 0 dB attenuation) |
| 35 | IR receiver, inverted (optional, to receive codes from the remote) |
| 25 | IR LED, 50% carrier duty cycle |

## Building

Needs ESPHome 2026.12.0 or later.

```bash
cp secrets.yaml.example secrets.yaml   # then fill in your values
esphome run toto-ir.yaml               # compile, upload and show logs
```

Codes the configuration doesn't know are logged as
`Unhandled Toto code 0x....` and shown in the "Unknown codes" sensor.
