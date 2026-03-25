# Pin Corrections and Stub Removal

## Timeline of Corrections

### Initial build (21/03/2026)
ACC-CAN cables placed in incorrect Molex 18P and 12P positions. CAN1 in BUS-OFF.

### MVL correction (23/03/2026)
MVL identified incorrect pin positions by comparing with his MDX Type S harness (same harness box v3 + Bosch B adapter). Corrections applied to Molex 18P and 12P. CAN1 no longer in BUS-OFF, but no live ACC-CAN traffic through panda (expected — Bosch B adapter doesn't route CAN1).

### Adapter verification (25/03/2026)
Empirical multimeter test of the Molex 12P to MX34 adapter revealed H/L were in wrong rows (superior/inferior) in the Molex 12P. Corrected.

### Stub removal — THE FIX (25/03/2026)
**Root cause of ALL dashboard ADAS warnings:** The 4 ACC-CAN cables entering the Molex 18P (harness box) were being shorted by the Bosch B adapter board to GND, AF-CAN, and heater signals. Even a single ACC-CAN wire through the harness box caused all warnings.

**Fix:** Remove all 4 ACC-CAN cables from the Molex 18P. The bypass (soldered outside the harness box) is the ONLY ACC-CAN path.

Also found: one ACC-CAN_L pin was not properly seated (not clicked in) in the Molex 12P. Reseated.

**Result:** All dashboard warnings cleared instantly. Stock ADAS fully functional.

## Lesson Learned

When building a Bosch D harness:
1. ACC-CAN cables go ONLY in the MX34 (camera) and Molex 12P (car) connectors
2. ACC-CAN cables are bypassed OUTSIDE the harness box
3. NO ACC-CAN cables should enter the Molex 18P (harness box)
4. Always verify pin seating — a loose pin causes complete signal loss
5. Always verify the Molex 12P adapter mapping with a multimeter
