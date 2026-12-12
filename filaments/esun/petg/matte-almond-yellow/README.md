# eSUN PETG Matte – Almond Yellow

**Printer:** Bambu Lab X2D, 0.4 nozzle · **Slicer:** Bambu Studio
**Preset:** [`eSUN PETG Matte Almond Yellow @BBL X2D 0.4 nozzle`](eSUN%20PETG%20Matte%20Almond%20Yellow%20@BBL%20X2D%200.4%20nozzle.json)
**Data sheet:** [eSUN PETG-Matte TDS (Jul 2025)](https://3d.nice-cdn.com/upload/file/PETG-Matte_Filament_TDS.pdf)
**Status:** 🟡 in progress

## Filament

| | |
|---|---|
| Brand | eSUN |
| Type | PETG Matte |
| Color / hex | Almond Yellow / `#E8D28A` |
| Diameter | 1.75 mm |
| Density (g/cm³) | 1.35 |
| Date started | 2026-12-12 |

## 0. Preparation

- [ ] Dry the spool if needed (60 °C per data sheet, 4–6 h)
- [x] Create the preset from *Generic PETG @BBL X2D 0.4 nozzle*
- [x] Name it `eSUN PETG Matte Almond Yellow @BBL X2D 0.4 nozzle`
- [x] Enter the vendor, type, density and starting temps
- [x] Load into the AMS, slot: **4**

## 1. Temperature tower

- [x] Tower: MakerWorld model 54325 (PETG 250–220 °C profile). It had **no** temperature changes, so `M104` changes were added at the start of each section
- [x] Print it (sections from the bottom up: 250 · 245 · 240 · 235 · 230 · 225 · 220 °C)
- [x] Compare stringing, overhangs, bridges and surface finish. The data sheet range is 240–260 °C, so expect the best result in the 240–250 °C sections.

**Best temperature:** 250 °C (first layer 255 °C) → saved in preset [x]

## 2. Flow rate

- [x] Coarse
- [x] Fine (run on Generic PETG)
- [x] Copied into the preset; deleted the auto-created preset

**Flow ratio:** 0.9405 → saved in preset [x]

## 3. Pressure advance / Flow Dynamics

- [ ] Calibration tab → Flow Dynamics, with this filament selected
- [ ] Save the result on the printer under this filament's name
- [ ] Select it in the settings for AMS slot 4

**K value:** ___ → saved on printer [ ]

## 4. Test print

- [ ] Print a Benchy or a 20 mm cube with the final preset

**Result:** ___

## 5. Wrap-up

- [ ] Final values entered in the preset and saved
- [x] Test presets deleted
- [ ] Final preset exported to this folder
- [ ] Shared with other printer users

## Current settings

| Setting | Value |
|---|---|
| Nozzle temp (first layer / other layers) | 255 / 250 °C |
| Bed temp / plate | 70 °C, Textured PEI |
| Flow ratio | 0.9405 |
| K value (pressure advance) | — |
| Max volumetric speed | 11 mm³/s |
| Part cooling fan (min / max) | 50 / 100 % (data sheet) |
| Retraction | printer default |
| Z-hop | off (data sheet tip) |
| Softening temp | 71 °C (heat deflection temp from data sheet) |

## Data sheet (eSUN, Jul 2025)

| | |
|---|---|
| Nozzle temp | 240–260 °C (eSUN tested at 250 °C) |
| Bed | 70 °C, PEI |
| Fan | 50–100 % |
| Print speed | 40–250 mm/s |
| Drying | 60 °C |
| Density | 1.35 g/cm³ |
| Heat deflection temp | 71.1 °C (0.45 MPa) |
| Tensile strength X-Y / Z | 67.6 / 19.5 MPa |

eSUN's tips: aligned Z seam, no Z-hop, avoid travel across walls, and slow down a bit for the best surface.

## Notes

- Bambu Studio (this version) has no built-in temperature tower; the Calibration tab only offers Flow Dynamics and Flow Rate.
