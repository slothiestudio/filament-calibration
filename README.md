# Filament calibration

Calibration log and Bambu Studio presets for the filaments we use on our Bambu Lab X2D (0.4 nozzle).

## Structure

- [`CHECKLIST.md`](CHECKLIST.md): the checklist template for each new filament
- `filaments/`: one file per filament, a copy of the checklist with results filled in
- `presets/`: exported Bambu Studio filament presets (`.json`)

## Filaments

| Filament | Status | Temp | Flow | K |
|---|---|---|---|---|
| [eSUN PETG Matte Almond Yellow](filaments/esun-petg-matte-almond-yellow.md) | 🟡 in progress | — | 0.9405 | — |

## Adding a new filament

1. Copy `CHECKLIST.md` to `filaments/<brand>-<type>-<color>.md`.
2. Work through it and fill in the results.
3. Export the final preset from Bambu Studio (File → Export → Export Preset Bundle, or copy the `.json` from `~/Library/Application Support/BambuStudio/user/<id>/filament/`) into `presets/`.
4. Add a row to the table above.

## Using a preset

In Bambu Studio, go to **File → Import → Import Configs…** and pick the `.json` from `presets/`. It then syncs to your Bambu account.
