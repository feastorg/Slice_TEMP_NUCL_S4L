---
title: "Architecture Overview"
description: "What the template provides: power, bus, planes and placement."
---

This page describes the template. A Slice made from it replaces this page with its
own design. The pin map, the jumpers and the assembly notes are in the
[README](../README.md).

## Power

| Rail | From | Feeds |
| --- | --- | --- |
| +12V | bus pins 2 and 9 | the buck U1; free for the new design |
| +5VD | U1, an AP63205 buck, 2 A at most | the Nucleo, the status LED, the translators' enable |
| +3V3 | the Nucleo's own regulator | the 3.3 V side of the level translators |

The ground is a plane on the first inner layer: GNDPWR in the upper half, GNDD in the
lower half, where the Nucleo is. They join at the net tie NT1. The second inner layer
has +12V and +5VD the same way. All signals run on the outer layers.

## Bus

The bus may run at 5 V or 3.3 V. Two PCA9306 translators, U3 and U4, hold the Nucleo's
pins at 3.3 V. JP1 to JP4 cut a bus line from the Nucleo. The e-stop line is only
divided, by R1 and R2: LOW or open means stop.

## Placement

The bus socket, the mounting holes, the buck, the status LED and the Nucleo are where
bread-infra's [board formats](https://github.com/feastorg/bread-infra/blob/main/spec/slice/formats.md)
put them: do not move them. The Nucleo's USB socket faces the bottom edge. JLC's parts
are on both sides, so an order is two-sided.
