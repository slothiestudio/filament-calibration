# Filament calibration checklist

Template: copy this file to `filaments/<brand>/<type>/<name>/README.md` for each new filament (e.g. `filaments/esun/pla/matte-black/`), then tick boxes and fill in results as you go.

**Printer:** Bambu Lab X2D, 0.4 nozzle · **Slicer:** Bambu Studio

- **New filament type or brand:** do every step. That's about 2–3 h of printing and 50–75 g of filament.
- **New color of a known filament:** do step 0, a quick flow check (step 2) and pressure advance (step 3). That's about 15 min and under 5 g.

---

## Filament

| | |
|---|---|
| Brand | |
| Type | |
| Color / hex | |
| Diameter | 1.75 mm |
| Data sheet (TDS) link | |
| Spool label temps (nozzle / bed) | |
| Density (g/cm³) | |
| Date started | |

## 0. Preparation

- [ ] Find the manufacturer's data sheet (TDS) and copy its values into the preset
- [ ] Dry the spool if needed (follow the data sheet; typically PETG 60–65 °C / 4–6 h, PLA 50 °C / 4 h, TPU and nylon always)
- [ ] Create the preset from the closest base (e.g. *Generic PETG @BBL X2D 0.4 nozzle*)
- [ ] Name it `<Brand> <Type> <Color> @BBL X2D 0.4 nozzle`
- [ ] Enter the vendor, type, density and the temps from the label
- [ ] Load into the AMS, slot: ___

## 1. Temperature tower (about 12–15 g)

- [ ] Get a tower for this material from MakerWorld, then check the temperature changes are actually in the project (Preview → layer slider markers). Downloaded towers often have none.
- [ ] Print it
- [ ] Compare stringing, overhangs, bridges and surface finish

**Best temperature:** ___ °C → saved in preset [ ]

## 2. Flow rate (about 15–25 g)

- [ ] Calibration tab → Flow Rate → **coarse**
- [ ] Calibration tab → Flow Rate → **fine**
- [ ] Copy the result into **your** preset, then delete the auto-created "… Flow Rate Calibrated" preset

**Flow ratio:** ___ → saved in preset [ ]

## 3. Pressure advance / Flow Dynamics (about 1–2 g)

- [ ] Calibration tab → Flow Dynamics, with this filament selected
- [ ] Save the result on the printer under this filament's name
- [ ] Select it in the AMS slot settings

**K value:** ___ → saved on printer [ ]

## 4. Test print (about 5–15 g)

- [ ] Print a Benchy or a 20 mm cube with the final preset
- [ ] Check for stringing (fix → retraction), blobs at speed (fix → lower the max volumetric speed), and poor layer adhesion (fix → raise the temp)

**Result:** ___

## 5. Wrap-up

- [ ] Final values entered in the preset and saved (it syncs to the Bambu account)
- [ ] Test presets deleted
- [ ] Preset `.json` exported to the filament's folder in this repo
- [ ] Shared with other printer users (File → Import → Import Configs)
- [ ] Notes written below

## Final settings

| Setting | Value |
|---|---|
| Nozzle temp (first layer / other layers) | |
| Bed temp / plate | |
| Flow ratio | |
| K value (pressure advance) | |
| Max volumetric speed | |
| Part cooling fan (min / max) | |
| Retraction (if changed) | |

## Notes

