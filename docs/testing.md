---
title: "Testing Instructions"
description: "Bring-up steps for the parts that every Slice made from this template shares."
---

No board made from this template has been tested yet. These steps cover the shared
parts only; a Slice made from it adds its own.

1. **Look:** solder joints, and the direction of U1, U3, U4, D1, D3 and the Nucleo.
2. **Without the Nucleo, no power:** measure from +12V to ground and from +5VD to ground.
   Neither may be a short.
3. **12 V on the bus socket, current limit 100 mA, still without the Nucleo:** +5VD reads
   4.9 to 5.1 V.
4. **Remove the Nucleo's solder bridge SB9** (UM1956, 7.4.2): without USB it otherwise
   stays in reset. Fit the Nucleo with the power off, then power up: +3V3 reads 3.2 to
   3.4 V.
5. **E-stop:** the Nucleo's e-stop pin (PA12) reads LOW with bus pin 6 open, and HIGH with
   5 V on it through 1 kΩ. Use no internal pull-up.
6. **LED:** D1 shows red, green and blue in turn.
7. **I2C:** a controller on the bus finds the Nucleo, once with the bus pulled up to 5 V
   and once to 3.3 V.
8. **USB:** power the Loaf first, then connect USB.
9. **Back-feed:** take the 12 V off, join 1 kΩ from +12V to ground and leave USB in. +12V reads
   under 0.5 V: D3 blocks.
10. **Switch-on with USB in:** take the 1 kΩ off and switch the 12 V on, with an oscilloscope on
    +5VD: the peak stays under 5.5 V. This once, against ST's order: nothing else may hang
    on +5VD, so that the PC's port stays under 300 mA.
