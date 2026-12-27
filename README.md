# Slice Template: Nucleo32, Small, 4-Layer (TEMP_NUCL_S4L)

A starting point for new BREAD Slice designs, not a board to manufacture on
its own. It carries the parts every G3 slice shares: the bus socket, the
AP63205 12 V to 5 V buck, a WS2812B status LED, the e-stop divider, and solder
jumpers and level translators that link each bus line to an STM32
NUCLEO-L432KC. The rest of the board is free for the new design.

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

The bus runs at 5 V. Two PCA9306 translators, U3 for I2C and U4
for INT and SYNC, sit between the jumpers and the Nucleo and hold its pins at
3.3 V, with a 10k pull-up to the Nucleo's 3.3 V on each line (R4, R5, R7, R8).

- SCL and SDA get no pull-up on the bus side: the controller's side of the bus
  provides them.
- Keep PA4 (SYNC) an input. Drive PB0 (INT) open-drain: low, or released.
- JP5, open by default, joins a 10k pull-up (R9) from INT to the slice's 5 V.
  Leave it open: the controller's side pulls INT up
  ([SI1](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md#int-and-sync)).
- With no 5 V on the board, both translators are off and do not hold the bus.
  USB on the Nucleo also feeds that 5 V, so the translators are then on. Power
  the slice first, then connect USB: ST requires that order (UM1956, 7.4.2).

**USB does not feed the Loaf.** On USB alone, everything on this Slice's +5V runs from the PC's
port, 300 mA at most (UM1956, 7.4.1). D3 keeps USB off the +12V bus, apart from its leakage (B340A:
0.5 mA at most at 25 °C, 20 mA at 100 °C), and the buck stays off until the bus has 7 to 8 V. Keep
ST's order: slice power first, then USB.

The Nucleo's USB socket faces the board's bottom edge, 0.45 mm inside it. The
printed case has no opening for it yet: use USB with the case open.

PA4 and PA5 need this: they are not 5 V tolerant (4.0 V absolute maximum,
STM32L432KC datasheet, Tables 14 and 18).

## Nucleo pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 (PA12) | ESTOP | E-stop input, LOW = stop; R1 (33k) and R2 (68k) divide the bus line down for the 3.3 V MCU (2.90 V at 4.3 V, 3.54 V at 5.25 V) |
| D3 (PB0) | INT | bus interrupt, through JP3 and U4 |
| A3 (PA4) | SYNC | bus sync, through JP4 and U4 |
| A4 (PA5) | I2C_DAT | bus I2C data, through JP2 and U3; the Nucleo's SB18 joins it to PB7 (I2C1_SDA), so keep PA5 a floating input |
| A5 (PA6) | I2C_CLK | bus I2C clock, through JP1 and U3; the Nucleo's SB16 joins it to PB6 (I2C1_SCL), so keep PA6 a floating input |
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
  slice's 5 V until its solder bridge SB9 is removed (UM1956, 7.4.2). Leave SB1
  open, as it is delivered.
- Tested: no bench records.
- Known issues: none open.

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin off puts 12 V
on the bus lines.

Copy the template into a new Slice repository, then rename the board, its
`slice.yaml` and its silkscreen title.

Firmware: none yet (`firmware/` is a placeholder). A design built from the
template reads the e-stop (PA12, the Nucleo's D2) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
