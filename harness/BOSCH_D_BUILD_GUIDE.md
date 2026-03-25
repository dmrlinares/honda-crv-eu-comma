# Bosch D Harness — Build Guide

## What You Need

- 1x Honda Bosch B harness connector (comma.ai, ~$50)
- 1x Honda Bosch B harness connector (donor for 2 ACC-CAN cables, ~$50)
- Soldering iron + solder
- Electrical tape
- Pin extraction tool (or a thin needle)

## Concept

The Bosch B harness has the correct JAE MX34 12-pin connector for the EU Sensing 360 camera module. It carries AF-CAN A (camera bus), IGN, GND, and heater passthrough. But it's missing ACC-CAN (2 wires).

The "Bosch D" adds 2 ACC-CAN cables extracted from a second Bosch B donor. The donor provides pre-crimped terminals — zero crimping required.

## Step-by-Step

### 1. Extract 2 cables from the donor Bosch B

From the donor's MX34 connector, extract:
- 1x cable for ACC-CAN_H (mark it — e.g., black tape)
- 1x cable for ACC-CAN_L (mark it — e.g., brown tape)

Use a pin extraction tool to release the terminals from the MX34 housing.

### 2. Insert cables into the receiver Bosch B

Insert the 2 new cables into the receiver's MX34 12P connector:
- **Pin 3** (MX34, mating face): ACC-CAN_H
- **Pin 9** (MX34, mating face): ACC-CAN_L

These pin positions match Honda MARIS official pinout for the EU Sensing 360 camera.

### 3. Route cables to the Molex 12P (car side)

Route the new cables to the Molex 12P connector. **Important:** the adapter board between Molex 12P and MX34 remaps pins. See [ADAPTER_PIN_MAPPING.md](ADAPTER_PIN_MAPPING.md) for the correct positions. Verify with a multimeter.

### 4. Solder ACC-CAN bypass outside the harness box

The harness box (Bosch B adapter board) does NOT route CAN1. The ACC-CAN cables must bypass it entirely.

**DO NOT route ACC-CAN through the Molex 18P into the harness box.** The Bosch B adapter will short them.

Solder two bypass joints OUTSIDE the harness box:
- ACC-CAN_H: camera-side cable to car-side cable (same color to same color)
- ACC-CAN_L: camera-side cable to car-side cable (same color to same color)

Insulate each joint with heat shrink or electrical tape.

### 5. Verify

- Multimeter continuity: MX34 pin 3 to Molex 12P ACC-CAN_H position
- Multimeter continuity: MX34 pin 9 to Molex 12P ACC-CAN_L position
- No shorts between H and L
- No shorts to any other pins

## Critical Notes

- The bypass cables run OUTSIDE the textile sleeve of the harness. They are visually distinct.
- **NO ACC-CAN cables should enter the Molex 18P** (harness box connector). If they do, the Bosch B adapter board shorts them to other signals, causing all ADAS dashboard warnings.
- The heater passthrough (PT3/PT4) is already handled by the original Bosch B — no changes needed.
- The MX34 pin numbering for the EU CR-V Sensing 360 is identical to the Acura MDX Type S.
