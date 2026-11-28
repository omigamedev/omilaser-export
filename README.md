# OmiLaser Export: a SolidCraft plugin (in development)

Exports for laser cutting. It adds **File › Export › LightBurn project (.lbrn2)** and **Laser SVG
(.svg)**: every laser part and layout in the design goes into one file, each line on the
LightBurn layer of its role, with the speed, power and passes you keep for each material.

**Nothing to install yet.** OmiLaser Export is planned with [OmiLaser](https://github.com/omigamedev/omilaser), whose
commands make the laser parts. Progress is tracked in omicore: the
[OmiLaser issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomilaser) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will write

| Export | What you get |
|---|---|
| LightBurn project (`.lbrn2`) | One layer per role in LightBurn's palette: C02 cut, C01 score, C00 fill engrave, T1 notes (not cut). Each layer carries the cut settings for your material. Kerf goes on the layer or into the geometry, never both |
| Laser SVG (`.svg`) | The same lines in LightBurn's exact colours, with width and height in millimetres. Red cut, blue engrave and black raster also suit K40 Whisperer |

The details are in the [plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md), section R3.4.

## Why a plugin of its own

SolidCraft allows one kind of entry per plugin: all commands, all importers or all exporters. OmiLaser's
commands make the parts; this exporter writes them out. It reads the design only, through
SolidCraft's read-only commands, and asks for no file access: SolidCraft writes the bytes it
returns to the file you choose.

## How this repository works

OmiLaser Export's code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built
from. This repository holds it in `core/` as a git submodule, pinned to the commit each release is
built from, beside what is the plugin's own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omilaser-export
cd omilaser-export
./build.sh          # builds omilaser-export-<version>.zip from core/, once omicore has it
```

## License

[MIT](LICENSE).
