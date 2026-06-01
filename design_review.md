# Design Review Report

**Generated:** 2026-06-01T16:20:42.457232
**Components found:** 26
**Wires found:** 45
**Labels found:** 12

## Summary: 5 PASS, 3 WARNING, 0 ERROR, 0 INFO

| Rule | Status | Details |
|------|--------|---------|
| 🟢 R1 Decoupling Capacitors | PASS | Decoupling capacitors present |
| 🟡 R2 RESET Pull-Up | WARNING | No explicit nRST/RESET net label found |
| 🟡 R3 BOOT0 Pull-Down | WARNING | No BOOT0 net label found — verify BOOT0 termination |
| 🟡 R4 USB ESD Protection | WARNING | USB signals (VBUS) have no TVS/ESD protection |
| 🟢 R5 Crystal Load Capacitors | PASS | Crystal load capacitors present for 1 crystal(s) |
| 🟢 R6 LDO Stability | PASS | LDO capacitors appear adequate for 1 LDO(s) |
| 🟢 R7 Power LED Indicator | PASS | 3 LED(s) present: D1, D2, D3 |
| 🟢 R8 SWD Debug Interface | PASS | SWD interface broken out: SWDIO, SWCLK |

## Detailed Findings

### R2: nRST pin must have 10kΩ pull-up to VCC
**Status:** WARNING
- No explicit nRST/RESET net label found

### R3: BOOT0 pin must have 10kΩ pull-down to GND (STM32 MCUs)
**Status:** WARNING
- No BOOT0 net label found — verify BOOT0 termination

### R4: USB D+/D-/VBUS must have TVS/SRDA ESD protection
**Status:** WARNING
- USB signals (VBUS) have no TVS/ESD protection
