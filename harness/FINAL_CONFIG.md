# Final Harness Configuration

## Signal Routing

| Signal | Path | Panda access |
|---|---|---|
| AF-CAN A (CAN0) | MX34 pin 4/10 → harness box relay → Molex 12P | Yes (Bus 0/2) |
| ACC-CAN (CAN1) | MX34 pin 3/9 → **external bypass** → Molex 12P | No (bypass is outside) |
| Heater GND (PT3) | MX34 pin 5 → passthrough → Molex 12P | No |
| Heater PWR (PT4) | MX34 pin 6 → passthrough → Molex 12P | No |
| IGN | MX34 pin 1 → harness box → Molex 12P | Powers panda |
| GND | MX34 pin 7 → harness box → Molex 12P | Powers panda |

## MX34 12P Camera Connector (mating face, tab up, L to R)

```
Upper row: pin 1(IGN) | pin 2(empty) | pin 3(ACC-CAN_H) | pin 4(AF-CAN_H) | pin 5(HTR_GND) | pin 6(HTR_PWR)
Lower row: pin 7(GND) | pin 8(empty) | pin 9(ACC-CAN_L) | pin 10(AF-CAN_L) | pin 11(empty) | pin 12(empty)
```

Pin assignments verified against Honda MARIS (VIN-specific) and Acura MDX Type S schematics.

## Physical Notes

- ACC-CAN bypass: 2 soldered joints outside harness box
- All added cables (*) run outside the textile sleeve, taped with electrical tape
- NO ACC-CAN cables enter the Molex 18P (harness box connector)
- The Molex 12P to MX34 adapter remaps pins — see [ADAPTER_PIN_MAPPING.md](ADAPTER_PIN_MAPPING.md)
