---
name: kicad
description: Full KiCad IPC API integration — connect to KiCad, read/modify PCB layouts, export manufacturing files, and manage project settings. Use this skill for any KiCad operation: connection, PCB editing, exports, or project configuration.
allowed-tools: Bash, Read, Write, Glob, Grep
---

# KiCad Skill

Unified KiCad IPC API integration covering connection, PCB layout, export, and project management.

## Prerequisites

- **KiCad 10+** must be installed (GUI required for IPC; KiCad 11+ supports headless)
- **API Server enabled**: `Preferences > Plugins` → enable API server
- **Must use KiCad's bundled Python** (`kipy` is pre-installed there), NOT system Python

### Python Interpreter — CRITICAL

The required Python executable depends on the OS:
- **Windows**: Typically `python.exe` or `pythonw.exe` in KiCad's `bin` directory
- **macOS**: Inside KiCad.app bundle (`.../Frameworks/Python.framework/Versions/Current/bin/python3`)
- **Linux**: Usually system `python3`

Run all scripts with: `"<KICAD_PYTHON>" script.py`

### Core Coding Rules (ALL sections)

1. **Import**: `from kipy import KiCad` — NEVER `import pcbnew`
2. **Units**: All coordinates are nanometers (nm). Use `from kipy.util.units import from_mm, to_mm`
3. **Angles**: `from kipy.geometry import Angle` — `Angle.from_degrees(90)`
4. **Coordinates**: `from kipy.geometry import Vector2` — `Vector2(from_mm(10), from_mm(20))`
5. **Transactions**: ALL writes MUST use `begin_commit()` / `push_commit()`
6. **Layers**: `from kipy.board_types import BoardLayer` — prefix `BL_` (e.g., `BL_F_Cu`)

---

## 1. Connection & Environment

### When to use this section
- Connect to KiCad or check if KiCad is running
- Get KiCad version / API version
- List open documents (PCB, schematic, project files)
- Verify IPC API connection before other operations
- Troubleshoot connection errors

### Priority 1: kcaa MCP Tools
When the `kicad` MCP server is available, call these directly:
- `check_kicad_ipc_connection` — verify IPC connectivity
- `save_document` — save currently open document
- `reload_kicad` — reload specified files
- `list_projects` — find KiCad projects
- `get_project_structure` — project file tree
- `open_project` — open a project in KiCad

### Priority 2: Auto-Detect Environment
```bash
python <pcb-designer>/scripts/detect_kicad.py
```
Generates `.claude/generated/kicad_env.json` with KiCad version, install path, IPC socket status.

### Priority 3: Legacy kipy (fallback)

```python
from kipy import KiCad
from kipy.errors import ConnectionError

try:
    kicad = KiCad(timeout_ms=5000)
    kicad.ping()
    print(f"KiCad Version: {kicad.get_version()}")
    print(f"API Version: {kicad.get_api_version()}")

    docs = kicad.get_open_documents()
    for doc in docs:
        print(f"Open document: {doc}")
except ConnectionError as e:
    print(f"Cannot connect to KiCad: {e}")
    print("Ensure: 1) KiCad is running  2) API Server enabled in Preferences > Plugins")
```

### Connection Gotchas
- **KiCad must be running with GUI** — headless `kicad-cli api-server` is KiCad 11+ only
- **Socket path**: `KICAD_API_SOCKET` env var is set automatically when KiCad launches plugins
- **Timeout**: Default 5000ms; increase for slow machines

---

## 2. PCB Layout

### When to use this section
- List, inspect, or search footprints (components)
- Move, rotate, or flip footprints
- Query nets, tracks, vias, pads, or zones
- Create or delete PCB elements (tracks, vias, shapes, text)
- Modify track widths, layers, or net assignments
- Query board stackup or layer configuration
- Work with user's current selection in PCB editor
- Analyze connectivity between pads/components

### Priority 1: kcaa MCP Tools

**Read:** `get_board_info`, `list_footprints`, `get_footprint`, `get_footprint_bbox`, `get_board_bounding_box`, `list_nets`, `get_ratsnest`, `score_placement`, `suggest_placement_order`

**Edit:** `set_footprint_position`, `flip_footprint`, `align_footprints`, `distribute_footprints`, `move_footprints_by_delta`, `find_free_pcb_area`, `add_zone`, `delete_zone`, `refill_zones`, `set_footprint_property`, `update_pcb_from_schematic`

**Group:** `assign_to_group`, `list_groups`, `get_group`, `score_group`, `place_component_group`, `move_group`, `rotate_group`

**Outline:** `get_board_outline`, `clear_board_outline`, `add_board_outline_segment`, `add_board_outline_arc`, `set_board_outline_rect`

**Library:** `sync_footprint_index`, `search_footprints`, `get_footprint_details`, `list_footprint_libraries`

### Priority 2: Legacy kipy (fallback)

#### Transaction Model
```python
from kipy import KiCad
from kipy.util.units import from_mm, to_mm
from kipy.geometry import Vector2, Angle

kicad = KiCad()
board = kicad.get_board()

commit = board.begin_commit()
try:
    # ... modifications ...
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

#### Board Layers
Common layers from `kipy.board_types`:
- `BoardLayer.BL_F_Cu` / `BoardLayer.BL_B_Cu` — Front/Back copper
- `BoardLayer.BL_In1_Cu` through `BL_In30_Cu` — Inner copper
- `BoardLayer.BL_F_SilkS` / `BoardLayer.BL_B_SilkS` — Silkscreen
- `BoardLayer.BL_F_Mask` / `BoardLayer.BL_B_Mask` — Solder mask
- `BoardLayer.BL_Edge_Cuts` — Board outline
- `BoardLayer.BL_F_CrtYd` — Front courtyard
- `BoardLayer.BL_F_Fab` — Front fabrication

#### Reading PCB Data

**List all footprints:**
```python
for fp in board.get_footprints():
    ref = fp.reference_field.text.value
    val = fp.value_field.text.value
    pos = fp.position
    print(f"{ref}: {val} at ({to_mm(pos.x):.2f}, {to_mm(pos.y):.2f})mm, "
          f"angle={fp.orientation}, layer={fp.layer}")
```

**Find footprint by reference:**
```python
def find_footprint(board, reference):
    for fp in board.get_footprints():
        if fp.reference_field.text.value == reference:
            return fp
    return None
```

**List nets:** `for net in board.get_nets(): print(f"Net: {net.name}")`

**Get tracks on a layer:**
```python
from kipy.board_types import BoardLayer
tracks = board.get_tracks()
f_cu_tracks = [t for t in tracks if t.layer == BoardLayer.BL_F_Cu]
for t in f_cu_tracks:
    print(f"Track: ({to_mm(t.start.x):.2f},{to_mm(t.start.y):.2f}) -> "
          f"({to_mm(t.end.x):.2f},{to_mm(t.end.y):.2f}), "
          f"width={to_mm(t.width):.3f}mm, net={t.net.name}")
```

**Get vias:**
```python
for via in board.get_vias():
    print(f"Via at ({to_mm(via.position.x):.2f},{to_mm(via.position.y):.2f}), "
          f"dia={to_mm(via.diameter):.2f}mm, drill={to_mm(via.drill_diameter):.2f}mm")
```

**Get pads of a footprint:**
```python
fp = find_footprint(board, "U1")
for pad in fp.definition.pads:
    print(f"Pad {pad.number}: net={pad.net.name}, "
          f"pos=({to_mm(pad.position.x):.2f},{to_mm(pad.position.y):.2f})")
```

**Get zones:** `for zone in board.get_zones(): print(f"Zone: net={zone.net.name}, layers={zone.layers}")`

**Get board stackup:**
```python
for layer in board.get_stackup().layers:
    print(f"Layer: {layer.layer}, type={layer.type}, "
          f"thickness={to_mm(layer.thickness) if layer.thickness else 'N/A'}mm")
```

**Get selection:** `selection = board.get_selection()`

**Get connected items:**
```python
fp = find_footprint(board, "U1")
pad = fp.definition.pads[0]
connected = board.get_connected_items(pad)
```

#### Modifying PCB Data

**Move footprint:**
```python
commit = board.begin_commit()
try:
    fp = find_footprint(board, "R1")
    fp.position = Vector2(from_mm(120.0), from_mm(80.0))
    board.update_items([fp])
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Rotate footprint:**
```python
commit = board.begin_commit()
try:
    fp = find_footprint(board, "R1")
    fp.orientation = Angle.from_degrees(90)
    board.update_items([fp])
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Flip to bottom layer:**
```python
commit = board.begin_commit()
try:
    fp = find_footprint(board, "R1")
    fp.layer = BoardLayer.BL_B_Cu
    board.update_items([fp])
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Modify track width:**
```python
commit = board.begin_commit()
try:
    tracks = board.get_tracks()
    target = [t for t in tracks if t.net.name == "VCC"]
    for t in target:
        t.width = from_mm(0.5)
    board.update_items(target)
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Delete items:**
```python
commit = board.begin_commit()
try:
    tracks_to_delete = [t for t in board.get_tracks() if t.net.name == "UNUSED"]
    board.remove_items(tracks_to_delete)
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Create track:**
```python
from kipy.board_types import Track

commit = board.begin_commit()
try:
    net = next(n for n in board.get_nets() if n.name == "GND")
    track = Track()
    track.start = Vector2(from_mm(100), from_mm(50))
    track.end = Vector2(from_mm(110), from_mm(50))
    track.width = from_mm(0.25)
    track.layer = BoardLayer.BL_F_Cu
    track.net = net
    board.create_items([track])
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Create via:**
```python
from kipy.board_types import Via

commit = board.begin_commit()
try:
    net = next(n for n in board.get_nets() if n.name == "GND")
    via = Via()
    via.position = Vector2(from_mm(105), from_mm(50))
    via.diameter = from_mm(0.8)
    via.drill_diameter = from_mm(0.4)
    via.net = net
    board.create_items([via])
    board.push_commit(commit)
except Exception:
    board.drop_commit(commit)
    raise
```

**Refill zones:** `board.refill_zones(block=True)`

**Get items by net:**
```python
net = next(n for n in board.get_nets() if n.name == "VCC")
items = board.get_items_by_net(net)
```

**Highlight items:**
```python
fps = [find_footprint(board, ref) for ref in ["R1", "R2", "R3"]]
board.set_selection(fps)
```

**Save board:**
```python
board.save()  # Current file
board.save_as("path/to/new.kicad_pcb", overwrite=True)
```

### PCB Gotchas
1. Footprint position is absolute board coordinates
2. Pad positions are relative to the footprint; use board-level position for absolute
3. `get_footprints()` returns `FootprintInstance` objects — access definition via `fp.definition`
4. Net names are case-sensitive
5. Always use `update_items()` to apply changes — modifying properties in Python does NOT send to KiCad
6. `create_items()` returns created items with assigned IDs
7. Zone refill is expensive — only call when needed

---

## 3. Export & Manufacturing

### When to use this section
- Export Gerber files for PCB fabrication
- Generate NC drill files (Excellon)
- Export PDF or SVG documentation
- Create 3D model exports (STEP, VRML)
- Generate pick-and-place (position) files for assembly
- Export ODB++ or IPC-2581 for advanced manufacturing
- Create board renders (raytraced 3D images)
- Get board statistics

### Priority 1: kcaa MCP Tools
- `export_bom_csv` — Bill of Materials CSV
- `export_gerbers_mcp` — Gerber files (via kicad-cli)
- `export_drill_mcp` — NC drill files (via kicad-cli)
- `generate_pcb_thumbnail` — PCB layout thumbnail
- `generate_project_thumbnail` — Project PCB thumbnail

### Priority 2: kicad-cli (no GUI needed)
If MCP is unavailable, use kicad-cli directly. Path from `detect_kicad.py` → `.claude/generated/kicad_env.json`.

### Priority 3: Legacy kipy (fallback)

**Export Gerbers:**
```python
board.export_gerbers(output_dir="./output/gerber")
```

**Export Drill Files:**
```python
board.export_drill(output_dir="./output/drill")
```

**Export PDF:** `board.export_pdf(output_path="./output/board.pdf")`

**Export SVG:** `board.export_svg(output_path="./output/board.svg")`

**Export 3D Model (STEP):** `board.export_3d(output_path="./output/board.step")`

**Export Pick-and-Place:** `board.export_position(output_path="./output/positions.csv")`

**Export ODB++:** `board.export_odb(output_path="./output/odb")`

**Export IPC-2581:** `board.export_ipc2581(output_path="./output/board.xml")`

**Export IPC-D-356:** `board.export_ipc_d356(output_path="./output/board.d356")`

**Export PostScript:** `board.export_ps(output_path="./output/board.ps")`

**Export DXF:** `board.export_dxf(output_path="./output/board.dxf")`

**Export GenCAD:** `board.export_gencad(output_path="./output/board.cad")`

**Export Render:** `board.export_render(output_path="./output/render.png")`

**Board Statistics:** `stats = board.export_stats()`

### Complete Manufacturing Workflow
```python
import os
from kipy import KiCad

kicad = KiCad()
board = kicad.get_board()

output_dir = "./manufacturing_output"
os.makedirs(output_dir, exist_ok=True)

# 1. Gerber files
gerber_dir = os.path.join(output_dir, "gerbers")
os.makedirs(gerber_dir, exist_ok=True)
board.export_gerbers(output_dir=gerber_dir)

# 2. Drill files
drill_dir = os.path.join(output_dir, "drills")
os.makedirs(drill_dir, exist_ok=True)
board.export_drill(output_dir=drill_dir)

# 3. Pick-and-place
board.export_position(output_path=os.path.join(output_dir, "positions.csv"))

# 4. PDF documentation
board.export_pdf(output_path=os.path.join(output_dir, "board.pdf"))

# 5. 3D model
board.export_3d(output_path=os.path.join(output_dir, "board.step"))

print(f"Manufacturing outputs saved to: {output_dir}")
```

### Export Gotchas
1. Output directories must exist — create with `os.makedirs()` before exporting
2. Gerbers and drills export to directories; other formats export to specific files
3. 3D export requires KiCad 3D libraries installed
4. Render export may take significant time
5. No transaction needed — exports are read-only

---

## 4. Project Management

### When to use this section
- Read or set project text variables (title blocks, fields)
- Query or modify net classes and design rules
- Get or set board design rules (clearance, track width, via size)
- Read or modify board title block

### Priority 1: kcaa MCP Tools
- `list_projects` — find KiCad projects
- `get_project_structure` — project file tree
- `extract_project_netlist` — full project netlist
- `analyze_bom` — Bill of Materials analysis
- `validate_project` — basic project validation
- `generate_validation_report` — formal validation report

### Priority 2: kicad_env.json
For KiCad paths/version: `.claude/generated/kicad_env.json` (from `detect_kicad.py`).

### Priority 3: Legacy kipy (fallback)

**Text Variables:**
```python
kicad = KiCad()
board = kicad.get_board()
project = board.get_project()

# Read all
variables = project.get_text_variables()
for key, value in variables.items():
    print(f"${{{key}}} = {value}")

# Set (merges with existing)
project.set_text_variables({
    "PROJECT_NAME": "My Board",
    "AUTHOR": "Engineer",
    "VERSION": "1.0",
})

# Expand variables in strings
expanded = board.expand_text_variables("Project: ${PROJECT_NAME} Rev ${VERSION}")
```

**Net Classes:**
```python
net_classes = project.get_net_classes()
for nc in net_classes:
    print(f"NetClass: {nc.name}")
    print(f"  Track width: {nc.track_width}, Clearance: {nc.clearance}")
    print(f"  Via diameter: {nc.via_diameter}, Via drill: {nc.via_drill}")

# Net-to-NetClass mapping
nets = board.get_nets()
for net in nets:
    nc_map = board.get_netclass_for_nets([net])
    for n, nc_name in nc_map.items():
        print(f"Net '{n.name}' -> NetClass '{nc_name}'")
```

**Title Block:**
```python
# Read
tb = board.get_title_block_info()
print(f"Title: {tb.title}, Date: {tb.date}, Rev: {tb.revision}, Company: {tb.company}")

# Modify (KiCad 10.0.1+)
from kipy.common_types import TitleBlockInfo
tb = TitleBlockInfo()
tb.title = "My PCB Project"
tb.date = "2026-04-21"
tb.revision = "A"
tb.company = "My Company"
board.set_title_block_info(tb)
```

**Design Rules (KiCad 11+ only):**
```python
rules = board.get_design_rules()
print(f"Min clearance: {rules.min_clearance}")
print(f"Min track width: {rules.min_track_width}")

custom_rules = board.get_custom_design_rules()
```

### Project Gotchas
1. `set_text_variables()` merges — does not clear existing variables
2. Title block changes need `set_title_block_info()` (KiCad 10.0.1+)
3. Net classes are read-only via IPC in KiCad 10 — modify `.kicad_pro` directly
4. Design rules API is KiCad 11+ only
