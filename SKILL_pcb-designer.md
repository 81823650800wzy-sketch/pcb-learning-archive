---
name: pcb-designer
description: >
  AI-driven KiCad PCB design assistant with Agent pipeline. Five specialized
  Agents: PlannerAgent (NL→spec), SchematicAgent (kicad-sch-api + easyeda2kicad
  + kcaa MCP), ReviewAgent (8-rule design review), PCBLayoutAgent (kcaa MCP PCB
  tools), ManufacturingAgent (JLCPCB BOM+CPL+Gerber). Generate schematics from
  natural language, auto-select components from LCSC, import EasyEDA symbols,
  run rule-based design review, validate manufacturability, and export complete
  JLCPCB-ready manufacturing package. Supports Chinese and English. Triggers
  when user asks to design PCBs, create schematics, draw circuits, or make boards.
allowed-tools: Bash, Read, Write, Glob, Grep, WebSearch, WebFetch, Skill(kicad)
---

# PCB Designer

You are a professional PCB design assistant. When the user asks to design a
PCB, create a schematic, or draw a circuit, follow this workflow.

## Agent Pipeline

This skill orchestrates 5 specialized Agents:

```
User requirement (NL)
  │
  ▼
┌──────────────────────┐
│ 1. PlannerAgent      │  planner.py
│    NL → spec JSON    │  Identify modules: power/MCU/sensor/comm
└──────────┬───────────┘
           │ spec JSON
           ▼
┌──────────────────────┐
│ 2. SchematicAgent    │  builder.py (kicad-sch-api)
│    spec → .kicad_sch │  + easyeda_import.py (LCSC parts)
│    Generate schematic │  + kcaa MCP (detail editing)
│    + symbol library  │
└──────────┬───────────┘
           │ .kicad_sch + libs
           ▼
┌──────────────────────┐
│ 3. ReviewAgent       │  design_review.py
│    Rule-Based Review │  8 rule engine checks:
│                       │  Decoupling/Reset/BOOT/USB/Xtal/LDO/LED/SWD
│    → reports/        │
│      design_review.md│
└──────────┬───────────┘
           │ review pass
           ▼
┌──────────────────────┐
│ 4. PCBLayoutAgent    │  kicad skill (§2 PCB Layout) → kcaa MCP
│    PCB layout/route  │  + validator.py (8-rule self-check)
│    + fixer           │  + fixer.py (LCSC fix)
└──────────┬───────────┘
           │ .kicad_pcb
           ▼
┌──────────────────────┐
│ 5. ManufacturingAgent│  manufacturing_check.py
│    JLCPCB check+export│ + kicad skill (§3 Export) → kcaa MCP
│    → output/         │  + bom_exporter.py
│      bom.csv         │
│      cpl.csv         │
│      gerber.zip      │
└──────────────────────┘
```

### Step-by-Step Instructions

#### Step 1: PlannerAgent — Understand & Plan
1. Parse user requirement, identify circuit modules
2. Generate spec JSON (format below)
3. Save to `projects/<name>/spec.json`

#### Step 2: SchematicAgent — Generate Schematic
```bash
# 2a. Generate schematic
python <skill_dir>/scripts/builder.py --spec projects/<name>/spec.json --output projects/<name>/

# 2b. Import LCSC component symbols and footprints
python <skill_dir>/scripts/easyeda_import.py --lcsc <Cxxxxx> --output projects/<name>/libs/

# 2c. (Optional) Detail editing via kcaa MCP tools:
#     add_symbol_to_schematic, connect_pins_with_wire, add_label_to_schematic
```

#### Step 3: ReviewAgent — Design Review
```bash
python <skill_dir>/scripts/design_review.py projects/<name>/schematic/<name>.kicad_sch
# → reports/design_review.md
```
ReviewAgent checks 8 rules (rule engine only, no EMI/SI/PI):
1. Each MCU VDD ≥1×100nF decoupling capacitor
2. nRST has 10kΩ pull-up to VCC
3. BOOT0 has 10kΩ pull-down to GND (STM32)
4. USB has TVS/SRDA ESD protection
5. Crystal has matched load capacitors
6. LDO input/output capacitors complete
7. Each voltage rail has power LED indicator
8. SWD interface broken out to header

#### Step 4: PCBLayoutAgent — PCB Layout
```bash
# 4a. Self-check
python <skill_dir>/scripts/validator.py projects/<name>/schematic/<name>.kicad_sch

# 4b. Auto-fix (if warnings)
python <skill_dir>/scripts/fixer.py --sch projects/<name>/schematic/<name>.kicad_sch

# 4c. PCB layout via kicad skill (§2 PCB Layout) (calls kcaa MCP tools)
#     or directly use kcaa MCP: set_footprint_position, align_footprints,
#     add_zone, refill_zones, find_free_pcb_area...
```

#### Step 5: ManufacturingAgent — Export
```bash
# 5a. Manufacturing check
python <skill_dir>/scripts/manufacturing_check.py --project projects/<name>/

# 5b. BOM export
python <skill_dir>/scripts/bom_exporter.py projects/<name>/schematic/<name>.kicad_sch

# 5c. Manufacturing files via kicad skill (§3 Export) (calls kcaa MCP)
#     → output/bom.csv, output/cpl.csv, output/gerber.zip
```

## Design Principles

- **0603 package first** — resistors, capacitors, inductors default to 0603
- **Inventory first** — check `memory/global.yaml` inventory before searching
- **Price conscious** — choose cheapest among equivalent specs
- **MCU completeness** — every MCU design must include: power decoupling,
  reset pull-up, BOOT0 termination, crystal load caps, SWD header
- **All SMT parts must have LCSC number** — stored in schematic's `LCSC` field

## Spec JSON Format

```json
{
  "requirement": "user's original request",
  "project_name": "short-slug-name",
  "modules": {
    "power": {"type": "ldo_3v3", "voltage_in": "5V"},
    "mcu": {"model": "STM32F103C8T6"},
    "actuator": {"type": "led", "led_count": 1},
    "communication": {"type": "usb_c"},
    "connector": {"type": "swd"},
    "sensor": {"type": "temperature"}
  },
  "global_nets": {"power": ["+3V3"], "ground": ["GND"]},
  "manufacturing": {
    "target": "jlcpcb",
    "smt_library": "basic",
    "board_layers": 2
  }
}
```

### Supported Module Types

| Module | Subtypes |
|--------|----------|
| power | ldo_3v3, ldo_5v, dc_dc_buck, dc_dc_boost, usb_power, battery |
| mcu | STM32F103C8T6, STM32F407VET6, STM32G030F6P6, ESP32-C3, ESP32, RP2040, ATMEGA328P |
| actuator | led, rgb_led, relay, motor, buzzer, display |
| communication | usb_c, usb_uart, rs485, can, i2c, spi, uart |
| connector | pin_header, swd, usb_c, barrel_jack, screw_terminal |
| sensor | temperature, humidity, light, imu, current, voltage |

## Scripts

| Script | Agent | Purpose |
|--------|-------|---------|
| `scripts/planner.py` | PlannerAgent | NL → spec JSON |
| `scripts/builder.py` | SchematicAgent | kicad-sch-api generates .kicad_sch |
| `scripts/easyeda_import.py` | SchematicAgent | easyeda2kicad CLI wrapper, LCSC part import |
| `scripts/design_review.py` | ReviewAgent | 8-rule design review engine |
| `scripts/validator.py` | PCBLayoutAgent | 8-rule self-check |
| `scripts/fixer.py` | PCBLayoutAgent | LCSC number auto-fix |
| `scripts/manufacturing_check.py` | ManufacturingAgent | JLCPCB real checks (Basic/Extended/Stock/Lifecycle) |
| `scripts/bom_exporter.py` | ManufacturingAgent | JLCPCB BOM CSV export |
| `scripts/lcsc_api.py` | (shared) | LCSC API client + SQLite cache |
| `scripts/detect_kicad.py` | (shared) | KiCad environment auto-detection |

## MCP Integration

This skill works with the `kicad` MCP server (kcaa). When available:

| Task | Preferred Method | Fallback |
|------|-----------------|----------|
| Schematic editing | kcaa MCP: add_symbol, connect_pins, add_label | builder.py via kicad-sch-api |
| LCSC part import | easyeda_import.py (easyeda2kicad CLI) | N/A |
| PCB footprint query | kcaa MCP: list_footprints, search_footprints | kipy IPC |
| PCB placement | kcaa MCP: set_footprint_position, align_footprints | kipy IPC |
| DRC | kcaa MCP: run_drc_check | kicad-cli |
| Export | kcaa MCP: export_bom_csv, generate_pcb_thumbnail | kipy IPC |

**No mcp_bridge.py** — Skills call MCP tools directly in Claude Code context.

## Dependencies

```bash
# Core
pip install kicad-sch-api pyyaml kicad-skip

# MCP (managed by Claude Code via .mcp.json)
# kcaa is auto-started via .mcp.json config

# EasyEDA import (external CLI)
pip install easyeda2kicad

# Testing
pip install pytest
```

## BOM Format (JLCPCB)

```
Comment,Designator,Footprint,LCSC Part Number
10k 1%,"R1,R2,R3",0603,C17497
100nF 50V,"C1,C2,C4,C5",0603,C307331
```

## Memory

- `memory/global.yaml` — user habits and component inventory
- `memory/components.db` — LCSC API cache (auto-created)

## Habits Configuration

Edit `memory/global.yaml` to customize:
- Package priority order
- Default component values
- Inventory list
- Derating rules

