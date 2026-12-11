# Local reference projects

This file maps the pattern categories in `SKILL.md` section 17 to actual
source files on this machine. It is **not** part of the shareable skill —
keep it out of any public repository.

## Path roots

| Alias | Absolute path |
|---|---|
| `Eksperimenter/` | `/Users/tuk/Output/Eksperimenter/` |
| `Projekter/` | `/Users/tuk/Output/Projekter/` |
| `Fusion samples/` | `/Users/tuk/Input/Kode/Fusion 360 Examples/` |
| `GitHub/` | `/Users/tuk/Input/Kode/GitHub/` |

## Pattern → source file

| Pattern | Source file |
|---|---|
| **Preview/state machine** | `Eksperimenter/054 CAD via MCP/hook/Hook/Hook.py` |
| **Fusion API gotcha reference** | `Eksperimenter/054 CAD via MCP/hook/AGENTS.md` |
| **Same model, two entry points** | `Eksperimenter/054 CAD via MCP/hook/hook.py` + `Hook/Hook.py` |
| **Multi-command entry/logic structure** | `Projekter/103 KnotBot/src/KnotBot/commands/*` |
| **Attribute/settings versioning** | `Projekter/103 KnotBot/src/KnotBot/knotbot_utilities.py`, `commands/updateKnotBotParts/logic.py` |
| **Validation-to-field mapping** | `Eksperimenter/058 Plant holder/PlantPot/PlantPot.py` |
| **Multi-instance namespaced parameters** | `Eksperimenter/058 Plant holder/` |
| **CAM flat-layout / fabrication automation** | `Eksperimenter/054 CAD via MCP/stool/stool.py`, `stool_sheet.py`, `stool_dxf.py`, `stool_cam.py`, `stool_post.py` |
| **Project-specific agent notes** | `Eksperimenter/058 Plant holder/AGENTS.md`, `Eksperimenter/054 CAD via MCP/hook/AGENTS.md` |
| **Multi-command add-in scaffold** | `Fusion samples/SinterBox`, `Fusion samples/Fusion360DevTools` |
| **Command-input and icon-resource catalog** | `Fusion samples/AddInSample` |
| **Material/appearance assignment** | `Fusion samples/ApplyMaterialToSelection`, `Fusion samples/ApplyAppearanceToSelection` |
| **Custom-graphics drag preview** | `Fusion samples/SinterBox/commands/SinterBoxCommand/*` |
| **HTML palette / browser-command** | `Fusion samples/Fusion360DevTools/commands/commandStream`, `commands/apiExplorer` |
| **Attribute diagnostic utilities** | `Fusion samples/Fusion360DevTools/commands/attributes` |
| **Cloud-export/sync** | `GitHub/Fusion360Exporter/Exporter.py` |
| **Batch CAM posting** | `GitHub/Fusion360-Batch-Post/PostProcessAll.py` |
| **Selection-driven rectangular pattern** | `GitHub/TabGen/core/managers/fingermanager.py` (read caveats in README) |
| **Parameter CSV import/export** | `Fusion samples/ParameterIO_Python` |
| **Simple canonical feature recipes** | `Fusion samples/Construction Plane API Sample.py`, `Hole Feature API Sample.py`, `Pipe`, `Bolt`, `Bottle` |
| **Geometry intersection / entity mapping** | `Fusion samples/Intersections` |
| **Camera-controlled visual comparison** | `Fusion samples/ChangeComparer_Python` |
| **Spline-heavy sketch batching** | `Fusion samples/SpurGear/Python/SpurGear.py` |
| **Spline-to-DXF polyline conversion** | `Fusion samples/DXFSplineToPolyline_Python` |
| **Sketch open-loop diagnostics** | `Fusion samples/SketchChecker_Python` (read context-selection caveat in SKILL.md §8) |
