# Molex 12P to MX34 Adapter Pin Mapping

The Bosch B harness has an adapter board between the Molex 12P (car side) and the MX34 female (where the car's original connector plugs in). This adapter **remaps pins non-trivially** — it is NOT a 1:1 passthrough.

## Mapping (derived from honda_bosch_b.sch + verified with multimeter)

| Molex 12P pin | Row | MX34 pin (mating face) | Row | Signal (MARIS EU) | Cable color (Bosch D) |
|---|---|---|---|---|---|
| 1 | inferior | 7 | inferior | GND | Black |
| 2 | superior | 1 | superior | IGN | Brown |
| 3 | inferior | 6 | superior | C_HTR_PWR | Violet |
| 4 | superior | 10 | inferior | AF-CAN A_L | Green |
| 5 | inferior | 5 | superior | C_HTR_GND | Yellow |
| 6 | superior | 4 | superior | AF-CAN A_H | Orange |
| 7 | inferior | 11 | inferior | (empty) | — |
| 8 | superior | 12 | inferior | (empty) | — |
| 9 | inferior | 3 | superior | ACC-CAN_H | Marked black* |
| 10 | superior | 9 | inferior | ACC-CAN_L | Marked brown* |
| 11 | inferior | 2 | superior | (empty) | — |
| 12 | superior | 8 | inferior | (empty) | — |

## Molex 12P Numbering Convention

Molex 12P uses zigzag numbering:
- **Superior row** (wire side, L to R): pin 12, 10, 8, 6, 4, 2
- **Inferior row** (wire side, L to R): pin 11, 9, 7, 5, 3, 1

## Critical Warning

The adapter swaps rows for some signals. For ACC-CAN specifically:
- Pin 9 (inferior) maps to MX34 pin 3 (superior) = ACC-CAN_H
- Pin 10 (superior) maps to MX34 pin 9 (inferior) = ACC-CAN_L

If you place H and L in the wrong rows, they arrive crossed at the car's connector. Always verify with a multimeter.

## Source

- Schematic: `honda_bosch_b.sch` (Eagle format, [commaai/hardware](https://github.com/commaai/hardware/tree/master/harness/v3))
- Empirical verification: multimeter continuity test, 25/03/2026
