# Honda CR-V Hybrid EU (Sensing 360) + comma four — Bosch D Harness

First European Honda CR-V Hybrid with Sensing 360 (camera + 5 radars) running comma four with a custom "Bosch D" harness.

## The Problem

The Honda Bosch C harness shipped by comma.ai is designed for the US market CR-V. The EU Sensing 360 model uses a **JAE MX34 12-pin** connector on the ADAS camera module, while the Bosch C has a **Hirose GT25 16-pin** connector. They are physically incompatible — different size, shape, and pin count.

## The Solution: Bosch D Harness

A custom harness built from:
- 1x Honda Bosch B harness connector (has the correct JAE MX34 connector)
- 2x ACC-CAN cables extracted from a second Bosch B (donor)
- ACC-CAN bypass soldered outside the harness box (direct camera-to-car connection)

## Current Status (25 March 2026)

- **Dashboard CLEAN** — all ADAS warnings cleared
- **Stock ADAS fully functional** — LKAS, ACC, CMBS, BSI all working through the harness
- **AF-CAN A**: 41 standard + 13 extended addresses, ~5800 msgs/s during driving up to 67 km/h
- **ACC-CAN**: bypass functional, stock ACC cruise control works
- **CANFD relay bug fixed** — false positive in `stock_ecu_check` (see [software/RELAY_FIX.md](software/RELAY_FIX.md))

### What does NOT work yet

- **Openpilot does not control the car**. The relay is in passthrough mode — stock camera remains connected and controls LKAS/ACC. Openpilot sends TX messages but they collide with the camera's on the same bus. For real openpilot control, the fork needs relay intercept + CAN forwarding (in progress with MVL).

## Vehicle

- Honda CR-V Hybrid (e:HEV) 2025, European market (Spain)
- Trim: Elegance
- ADAS: Honda Sensing 360 (monocular camera + 5 radars)
- Camera module: 8S100-3E8-GA2 VCF

## Fork

[mvl-boston/openpilot](https://github.com/mvl-boston/openpilot) branch `crveu`

## Documentation

- [harness/BOSCH_D_BUILD_GUIDE.md](harness/BOSCH_D_BUILD_GUIDE.md) — Step-by-step construction
- [harness/PIN_CORRECTIONS.md](harness/PIN_CORRECTIONS.md) — Pin corrections and stub removal
- [harness/FINAL_CONFIG.md](harness/FINAL_CONFIG.md) — Final harness wiring reference
- [harness/ADAPTER_PIN_MAPPING.md](harness/ADAPTER_PIN_MAPPING.md) — Molex 12P to MX34 adapter mapping (empirical)
- [software/RELAY_FIX.md](software/RELAY_FIX.md) — CANFD relay false positive bug and fix

## Key Findings

1. The Bosch B adapter board inside the harness box does NOT route CAN1 (ACC-CAN). It only has traces for CAN0 (AF-CAN A).
2. ACC-CAN must bypass the harness box entirely (direct splice camera-to-car, like the heater passthrough).
3. ACC-CAN stub cables going into the Molex 18P get shorted by the Bosch B adapter to GND/AF-CAN/heater signals. **These stubs must be removed** — they cause all ADAS dashboard warnings.
4. The Molex 12P to MX34 adapter remaps pins non-trivially. Always verify with a multimeter.
5. The EU CR-V Sensing 360 pinout is identical to the Acura MDX Type S (confirmed by MVL and Honda MARIS).

## Credits

- **MVL** (mvl3c on Discord) — openpilot fork developer, identified pin corrections, provided MDX Type S schematics
- **comma.ai community** — Discord #honda-acura channel
- **Honda MARIS** (techinfo.honda-eu.com) — official EU wiring diagrams and pinouts

## Links

- Discord: [#honda-acura on comma.ai](https://discord.comma.ai/)
- comma connect: [afd85fe70579702d](https://connect.comma.ai/afd85fe70579702d)
- comma.ai hardware schematics: [commaai/hardware](https://github.com/commaai/hardware/tree/master/harness/v3)
