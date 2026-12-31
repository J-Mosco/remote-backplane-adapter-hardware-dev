# Remote backplane adapter

[![The remote backplane adapter. Click to open.](outputs/preview.png)](https://j-mosco.github.io/remote-backplane-adapter-hardware-dev/)

### 👉 [Open the 3D view](https://j-mosco.github.io/remote-backplane-adapter-hardware-dev/)

Runs a backplane of plug-in cards away from the [open source robot controller](https://github.com/ExcessiveOverkill/controller-hardware-dev), over one cable or USB.

| | |
|---|---|
| Status | **Draft, do not order.** The clear schematic faults are fixed, and some points still need a decision. Only the shared card section is placed; the ports and power supplies are not |
| Size | 85 × 100 mm, 4 layers |
| Parts | 171, $14.45 so far (32 have no price yet) |

## Files

**[source](source)**: what you edit
- `kicad/`: the design. Open `Remote Backplane Adapter Card.kicad_pro` in KiCad 10. The board file does not have the schematic fixes yet: run *Update PCB from Schematic* first.
- `board.json`: the text in the 3D view

**[outputs](outputs)**: what comes out. These files are older than the schematic and will be rebuilt when it is finished.
- `schematic.pdf`: the schematic
- `bom.csv`: parts list. 32 parts have no order number yet.

Gerbers, assembly files, a 3D model and simulations come once the board is routed.

This repo uses the same layout as the [serial module](https://github.com/J-Mosco/serial-module-hardware-dev). The [tools](https://github.com/J-Mosco/remote-backplane-adapter-hardware-dev/tree/gh-pages/tools) rebuild `outputs` and the 3D view from `source`.

Designed by [Excessive Overkill](https://github.com/ExcessiveOverkill). Copied from [controller-hardware-dev](https://github.com/ExcessiveOverkill/controller-hardware-dev), commit e2a2458. [License](license.md): CERN-OHL-W v2.
