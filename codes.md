# Toto Washlet TCF801CG IR codes

Every code is the 16-bit `code` that ESPHome's `toto` protocol uses
(`remote_transmitter.transmit_toto: code: 0x…` and `x.code` in `on_toto`).

- **Description**: what the washlet does. Codes whose function is not known are
  named `unknown 0x…` after their code, followed by any behavior seen.
  A `?` marks a guess that has not been confirmed on the device, as in the
  yaml's entity names.
- **In yaml**: the code is sent or recognized by [toto-ir.yaml](toto-ir.yaml).

| Code   | Description | In yaml |
| ------ | ----------- | :-----: |
| 0x0000 | stop -- 2 | ✓ |
| 0x01PI | wash rear with wand position P and water pressure I, see below (yaml sends the current "Wand extension" and "Intensity") | ✓ |
| 0x02PI | wash lady with wand position P and water pressure I, see below (yaml sends the current "Wand extension" and "Intensity") | ✓ |
| 0x0300 | dryer | ✓ |
| 0x040I | water pressure I (yaml: "Intensity"), see below | ✓ |
| 0x05P0 | wand position P (yaml: "Wand extension"), see below | ✓ |
| 0x0600 | wand oscillate -- 1 (oscillate for rear wash?) | ✓ |
| 0x0700 | wand pulsate | ✓ |
| 0x0800 | wand oscillate -- 2 (oscillate for front wash?) | ✓ |
| 0x0d00 | flush large | ✓ |
| 0x1100 | flush small | ✓ |
| 0x1200 | lid close | ✓ |
| 0x1300 | lid open | ✓ |
| 0x1400 | seat open | ✓ |
| 0x15PI | wash rear soft with wand position P and water pressure I, see below (yaml sends the current "Wand extension" and "Intensity") | ✓ |
| 0x1600 | timer saver off | ✓ |
| 0x1606 | timer saver 6H | ✓ |
| 0x1609 | timer saver 9H | ✓ |
| 0x2800 | unknown 0x2800: short beep |  |
| 0x2900 | unknown 0x2900: long beep |  |
| 0x2a00 | auto deodorizer on | ✓ |
| 0x2b00 | auto deodorizer off | ✓ |
| 0x2c00 | auto energy saver | ✓ |
| 0x2d00 | energy saver off | ✓ |
| 0x2e00 | wand cleaning toggle | ✓ |
| 0x3008 | unknown 0x3008: seen from remote M-D47558Z, sibling of daily 1; not tried |  |
| 0x3009 | daily 1 (sent about 10 minutes after remote power-up, then every 24 hours; no beep when sent) | ✓ |
| 0x3200 | lid inhibit on/off | ✓ |
| 0x3300 | beep on/off | ✓ |
| 0x3301 | beep off | ✓ |
| 0x3302 | beep on | ✓ |
| 0x3400 | unknown 0x3400: toggle |  |
| 0x37SW | seat temperature S and water temperature W, both as a level nibble (see below) | ✓ |
| 0x38XT | dryer temperature T (`1`…`5`); X is unknown, `1` on our remote, the washlet accepts and stores `0`…`5` but the dryer ignores it (see below) | ✓ |
| 0x3900 | auto open/close on | ✓ |
| 0x3a00 | auto open/close off | ✓ |
| 0x3b00 | unknown 0x3b00: short beep |  |
| 0x3c00 | unknown 0x3c00: long beep |  |
| 0x3d00 | unknown 0x3d00: toggle |  |
| 0x3e00 | power deodorizer toggle (yaml: "Power deodorizer") | ✓ |
| 0x3e01 | power deodorizer on (reverse of the usual off/on pair) |  |
| 0x3e02 | power deodorizer off |  |
| 0x3f00 | auto power deodorizer on | ✓ |
| 0x4000 | auto power deodorizer off | ✓ |
| 0x4101 | daily 2 (sent about 10 minutes after remote power-up, then every 24 hours; no beep when sent) | ✓ |
| 0x4200 | unknown 0x4200: toggle |  |
| 0x4300 | unknown 0x4300: toggle |  |
| 0x4900 | unknown 0x4900: short beep |  |
| 0x4a00 | unknown 0x4a00: long beep |  |
| 0x4b00 | unknown 0x4b00: toggle |  |
| 0x4f00 | unknown 0x4f00: toggle |  |
| 0x5200 | soft light toggle | ✓ |
| 0x5201 | soft light off | ✓ |
| 0x5202 | soft light on | ✓ |
| 0x5300 | soft light strength 3-cycle | ✓ |
| 0x5400 | auto energy saver+ | ✓ |
| 0x5500 | unknown 0x5500: clean and blow |  |
| 0x5800 | unknown 0x5800 |  |
| 0x5b55 | stop -- 1 | ✓ |
| 0x6101 | auto open/close lid only (yaml: "Auto open/close seat too" off) | ✓ |
| 0x6102 | auto open/close seat and lid (yaml: "Auto open/close seat too" on) | ✓ |
| 0x6200 | unknown 0x6200: toggle |  |
| 0x6300 | unknown 0x6300: toggle |  |
| 0x6400 | unknown 0x6400: toggle (bowl fan?) |  |
| 0x6401 | unknown 0x6401: off (bowl fan?) |  |
| 0x6402 | unknown 0x6402: on (bowl fan?) |  |
| 0x6500 | unknown 0x6500: 3 cycle |  |
| 0x6600 | unknown 0x6600: toggle |  |
| 0x6a00 | seat heater on? | ✓ |
| 0x6b01 | auto close delay 90S | ✓ |
| 0x6b02 | auto close delay 25S | ✓ |
| 0x6c00 | seat heater off? | ✓ |
| 0x6d00 | flush small eco | ✓ |
| 0x6f00 | seat open/close | ✓ |
| 0x7000 | lid open/close | ✓ |
| 0x7601 | auto wand clean off | ✓ |
| 0x7602 | auto wand clean on | ✓ |
| 0x7c00 | unknown 0x7c00: cycle of 1…4 beeps |  |
| 0x7e00 | unknown 0x7e00: seat heater off? |  |
| 0x8000 | unknown 0x8000: toggle |  |
| 0x8301 | auto open delay 15S | ✓ |
| 0x8302 | auto open delay 30S | ✓ |
| 0x8303 | auto open delay 90S | ✓ |
| 0x8700 | unknown 0x8700 |  |
| 0x8800 | wand clean | ✓ |
| 0x9a00 | manual clean | ✓ |
| 0x9b01 | auto bowl clean off | ✓ |
| 0x9b02 | auto bowl clean on | ✓ |
| 0x9c01 | bowl light off | ✓ |
| 0x9c02 | bowl light on | ✓ |
| 0x9d00 | unknown 0x9d00: toggle |  |
| 0x9e00 | unknown 0x9e00: toggle |  |
| 0xa000 | indicator toggle (the blue indicator light) | ✓ |
| 0xa001 | indicator off | ✓ |
| 0xa002 | indicator on | ✓ |
| 0xa14f | daily 3 since 2026-11-19, replacing `0xa1cf`; kept across a battery change, not the water pressure | ✓ |
| 0xa1cf | daily 3 (sent about 10 minutes after remote power-up, then every 24 hours; no beep when sent) | ✓ |
| 0xa214 | daily 4 (sent about 10 minutes after remote power-up, then every 24 hours; no beep when sent) | ✓ |
| 0xa300 | unknown 0xa300: error mode |  |
| 0xa400 | unknown 0xa400: error mode |  |
| 0xa9PI | personal setting part 1: wand position P and water pressure I, see below | ✓ |
| 0xaa0W | personal setting part 2: water temperature W (nibble as in `0x37SW`), see below | ✓ |
| 0xab00 | just beep short (the remote sends it to confirm a personal setting) | ✓ |
| 0xab01 | just beep long | ✓ |
| 0xab02 | just beep twice (two short beeps) | ✓ |
| 0xac00 | clean | ✓ |
| 0xb200 | unknown 0xb200: flash and hang |  |
| 0xb500 | soft reset? | ✓ |
| 0xbb00 | unknown 0xbb00: toggle |  |
| 0xbf00 | unknown 0xbf00: toggle |  |
| 0xc500 | power toggle | ✓ |
| 0xc501 | power off | ✓ |
| 0xc502 | power on | ✓ |
| 0xc900 | unknown 0xc900: toggle |  |
| 0xca01 | start descaling (the washlet drains the water passage before the descaling agent is added) | ✓ |
| 0xca02 | descaling agent filled 1/2 | ✓ |
| 0xca03 | descaling agent filled 2/2 | ✓ |
| 0xf500 | unknown 0xf500 |  |
| 0xfb00 | unknown 0xfb00 |  |

## Patterns

The high byte selects a function and the low byte carries its parameter:

- **Off/on pairs** use low byte `01` for off and `02` for on, e.g.
  `0x9b01`/`0x9b02` (auto bowl clean), `0x7601`/`0x7602` (auto wand clean),
  `0x5201`/`0x5202` (soft light), `0x3301`/`0x3302` (beep),
  `0xc501`/`0xc502` (power). Some of these also have a `00` code that
  toggles, e.g. `0xc500` (power).
  Power deodorizer is the exception: `0x3e01` is on and `0x3e02` off.
- **Level settings** count up in the low byte, e.g. auto open delay
  `0x8301`…`0x8303`.
- **Water pressure and wand position** are nibbles that several codes share.
  Water pressure I is `2`…`6` for levels 1…5, as in `0x040I`. Wand position P
  is `1` (shortest) … `5` (longest), as in `0x05P0`. So `0x0404` sets
  pressure 3 and `0x0550` moves the wand to the longest position.
- **Dryer temperature** is `0x38XT`: the low nibble T is the temperature
  `1`…`5`. The high nibble X is a separate field of unknown meaning: our remote
  sends `1`, remote M-D47558Z sends `3`. The washlet beeps for X = `0`…`5`
  and not for higher values. It beeps only when a value changes, also when
  only X changes, so the washlet stores X as a second setting. X has no
  visible effect on the dryer.
- **Wash codes** `0x01PI` (rear), `0x02PI` (lady) and `0x15PI` (rear soft)
  carry the wand position P and water pressure I, in the same layout as
  `0xa9PI`. The remote sends its current position and pressure along with the
  wash, e.g. `0x0156` (position 5, pressure 5) and `0x0112` (position 1,
  pressure 1); changes during a wash are sent as `0x05P0` and `0x040I`.
  The washlet uses P and I from the wash code, not the position and pressure
  it was set to before. `0x0134` is a rear wash at position 3 and pressure 3.
- **Seat and water temperature** are one code `0x37SW`: the high nibble of
  the low byte is the seat temperature, the low nibble the water temperature.
  Setting one resends the other. Both use the same levels, as shown on the
  remote's display: off `0`, 1 `1`, 2 `5`, 3 `8`, 4 `9`, 5 `b`. So `0x3789`
  is seat 3 with water 4.
- **Personal settings** are kept in two registers in the remote. Recalling
  one sends `0xa9PI` (wand position P, water pressure I) followed by
  `0xaa0W` (water temperature W as in `0x37SW`), and the washlet applies
  these values. Which setting was recalled is not sent.
- **Plain commands** have low byte `00`.

The four `daily` codes, sent every 24 hours, don't follow these
patterns. The yaml shows the low byte of any `0x30..`, `0x41..`, `0xa1..`
and `0xa2..` in the text sensors "Daily 1".."4", so changes are logged in
Home Assistant; the binary sensor "Daily message" is on for 2 s for each
message.

## Sequences

**Descaling** is not a single code. The remote sends `0xca01` (start
descaling), which makes the washlet drain the water passage; then `0xca02`
(confirm descaling agent filled 1/2) and `0xca03` (confirm descaling agent filled 2/2). Nothing is sent at the end: after
about one hour the washlet flushes the water passage, which can be heard.
Manual clean (`0x9a00`) is not part of it.
