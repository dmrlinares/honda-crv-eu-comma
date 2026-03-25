# CANFD Relay False Positive Bug — Fix

## Bug Description

On Honda CANFD cars (including CR-V 6G, and likely all Honda CANFD in openpilot forks), the `stock_ecu_check` in panda safety code triggers a false "Harness Relay Malfunction" alert.

## Root Cause

In standard Honda Bosch safety mode, TX goes on Bus 1 and the relay check monitors Bus 0 — no conflict. In Honda CANFD mode, **both TX and relay check use Bus 0**. The panda's own TX messages are echoed back as RX on the same bus, and `stock_ecu_check` interprets them as messages from the stock camera ECU.

**Proof from live data:**
```
0xE4 (STEERING_CONTROL): RX=298, TX=298 — identical counts
0x33D (LKAS_HUD):         RX=30,  TX=30  — identical counts
```
Zero messages from external sources. The panda is detecting its own echo.

## Fix

Set `check_relay = false` for all entries in `HONDA_CANFD_TX_MSGS[]` and `HONDA_CANFD_LONG_TX_MSGS[]`.

**File:** `opendbc_repo/opendbc/safety/modes/honda.h`

**Before:**
```c
static CanMsg HONDA_CANFD_TX_MSGS[] = {
  {0xE4, 0, 5, .check_relay = true},
  {0x296, 0, 4, .check_relay = true},
  {0x33D, 0, 8, .check_relay = true}
};

static CanMsg HONDA_CANFD_LONG_TX_MSGS[] = {
  {0xE4, 0, 5, .check_relay = true},
  {0x1DF, 0, 8, .check_relay = true},
  {0x1EF, 0, 8, .check_relay = true},
  {0x30C, 0, 8, .check_relay = true},
  {0x33D, 0, 8, .check_relay = true},
  {0x18DAB0F1, 0, 8, .check_relay = true}
};
```

**After:**
```c
static CanMsg HONDA_CANFD_TX_MSGS[] = {
  {0xE4, 0, 5, .check_relay = false},
  {0x296, 0, 4, .check_relay = false},
  {0x33D, 0, 8, .check_relay = false}
};

static CanMsg HONDA_CANFD_LONG_TX_MSGS[] = {
  {0xE4, 0, 5, .check_relay = false},
  {0x1DF, 0, 8, .check_relay = false},
  {0x1EF, 0, 8, .check_relay = false},
  {0x30C, 0, 8, .check_relay = false},
  {0x33D, 0, 8, .check_relay = false},
  {0x18DAB0F1, 0, 8, .check_relay = false}
};
```

## How to Apply

1. SSH into comma four
2. Edit the file:
   ```bash
   nano /data/openpilot/opendbc_repo/opendbc/safety/modes/honda.h
   ```
3. Build panda firmware:
   ```bash
   export PATH=/usr/local/venv/bin:/usr/local/venv/lib/python3.12/site-packages/gcc_arm_none_eabi/toolchain/bin:$PATH
   cd /data/openpilot/panda && scons -j4 board/
   ```
4. Flash:
   ```bash
   PYTHONPATH=/data/openpilot /usr/local/venv/bin/python3 -c "from panda import Panda; p = Panda(); p.flash()"
   ```
5. Commit in opendbc_repo (so it survives reboot):
   ```bash
   cd /data/openpilot/opendbc_repo && git add -A && git commit -m "Disable CANFD relay check_relay (TX loopback false positive fix)"
   ```
6. Reboot: `sudo reboot`

## Scope

This bug affects **all Honda CANFD cars** in openpilot forks, not just the CR-V 6G. Any fork using `HONDA_CANFD_TX_MSGS` or `HONDA_CANFD_LONG_TX_MSGS` will have the same false positive.

## Commit

`0b07a5a1` in opendbc_repo on the comma four device.
