# Slice Template: Nucleo32, Small, 4-Layer (TEMP_NUCL_S4L)

A starting point for new BREAD Slice designs, not a board to manufacture on
its own. It carries the parts every G3 slice shares: the bus socket, the
AP63205 12 V to 5 V buck, a WS2812B status LED, the e-stop divider and solder
jumpers that link each bus line to an STM32 NUCLEO-L432KC. The rest of the
board is free for the new design.

**Board:** S, 70 × 100 mm, 4 layers · **MCU:** STM32 Nucleo-32 (NUCLEO-L432KC) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_TEMP_NUCL_S4L/)

## Connections

The template has no connector beyond the bus socket (J1). A design built
from it adds its own here.

Solder jumpers JP1-JP4 link the bus lines to the Nucleo and are bridged by
default. Cut one to isolate that line from the MCU.

| Ref | Bus line | Nucleo pin |
| --- | --- | --- |
| JP1 | I2C_CLK (J1.3) | A5 (PA6) |
| JP2 | I2C_DAT (J1.4) | A4 (PA5) |
| JP3 | INT (J1.7) | D3 (PB0) |
| JP4 | SYNC (J1.8) | A3 (PA4) |

PA4 and PA5 are not 5 V tolerant (4.0 V absolute maximum, STM32L432KC
datasheet, Tables 14 and 18), and SYNC and the bus I2C data line reach them
with no level shifter. Cut JP2 and JP4 before using the board on a 5 V bus.

## Nucleo pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 (PA12) | ESTOP | E-stop input, LOW = stop; R1 (33k) and R2 (68k) divide the bus line down for the 3.3 V MCU (2.90 V at 4.3 V, 3.54 V at 5.25 V) |
| D3 (PB0) | INT | bus interrupt, through JP3 |
| A3 (PA4) | SYNC | bus sync, through JP4 |
| A4 (PA5) | I2C_DAT | bus I2C data, through JP2; the Nucleo's SB18 joins it to PB7 (I2C1_SDA), so keep PA5 a floating input |
| A5 (PA6) | I2C_CLK | bus I2C clock, through JP1; the Nucleo's SB16 joins it to PB6 (I2C1_SCL), so keep PA6 a floating input |
| A6 (PA7) | LED | WS2812B status LED (D1) data |

## Status

- Built: not yet built; a template, not meant to be built as it stands. The
  silkscreen title reads "BREAD Slice / Template / SLC_TEMP-4L /
  G3 r1 12-2026".
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
  Hand parts: J1 (PPTC101LGBN-RC), D1 (WS2812B-4020) and U2 (NUCLEO-L432KC, which
  comes with its pins fitted). To socket U2, fit two 1x15 2.54 mm female headers
  (Sullins PPTC151LFBN-RC or equal). Without USB the Nucleo stays in reset on the
  slice's 5 V until its solder bridge SB9 is removed (UM1956, 7.4.2).
- Tested: no bench records.
- Known issues: none open.

## Use

Copy the template into a new Slice repository, then rename the board, its
`slice.yaml` and its silkscreen title.

Firmware: none yet (`firmware/` is a placeholder). A design built from the
template reads the e-stop (PA12, the Nucleo's D2) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
