# Filament calibration

Calibration log and Bambu Studio presets for the filaments we use on our Bambu Lab X2D (0.4 nozzle).

## Structure

[`CHECKLIST.md`](CHECKLIST.md) is the checklist template for each new filament.

Each filament has its own folder, `filaments/<brand>/<type>/<name>/`, all lowercase:

- `README.md`: the checklist with results filled in
- `<preset name>.json`: the exported Bambu Studio filament preset

```
filaments/
└── esun/
    └── petg/
        └── matte-almond-yellow/
            ├── README.md
            └── eSUN PETG Matte Almond Yellow @BBL X2D 0.4 nozzle.json
```

## Filaments

| Filament | Status | Temp | Flow | K |
|---|---|---|---|---|
| [eSUN PETG Matte Almond Yellow](filaments/esun/petg/matte-almond-yellow/) | 🟡 in progress | 250 °C | 0.9405 | — |

## Adding a new filament

1. Copy `CHECKLIST.md` to `filaments/<brand>/<type>/<name>/README.md`, e.g. `filaments/esun/pla/matte-black/README.md`.
2. Work through it and fill in the results.
3. Export the final preset from Bambu Studio (File → Export → Export Preset Bundle, or copy the `.json` from `~/Library/Application Support/BambuStudio/user/<id>/filament/`) into that same folder.
4. Add a row to the table above.

## Using a preset

In Bambu Studio, go to **File → Import → Import Configs…** and pick the `.json` from the filament's folder. It then syncs to your Bambu account.
