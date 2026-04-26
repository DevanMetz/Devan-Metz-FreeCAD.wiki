# 🥤 Fridge Cup

<p align="center">
  <img src="images/fridge-cup.png" alt="Fridge Cup preview" width="360" />
</p>

A magnet-mounted holder that sticks to the side of your fridge like an oversized fridge magnet — drop in pens, utensils, or anything else you want within reach. Press four neodymium magnets into the pockets on the back face and it'll hang flat against any ferrous surface. Fully parametric: every dimension is exposed as a variable, so you can resize the height, width, depth, wall thickness, fillets, and trapezoidal base angle without rebuilding the geometry.

---

## Files

| | |
|---|---|
| **FreeCAD source** | [`Fridge Cup.FCStd`](https://github.com/DevanMetz/Devan-Metz-FreeCAD/blob/main/Fridge%20Cup/Fridge%20Cup.FCStd) |
| **OpenSCAD source** | [`Fridge Cup.scad`](https://github.com/DevanMetz/Devan-Metz-FreeCAD/blob/main/Fridge%20Cup/Fridge%20Cup.scad) |
| **Print-ready** | [`Fridge Cup.3mf`](https://github.com/DevanMetz/Devan-Metz-FreeCAD/blob/main/Fridge%20Cup/Fridge%20Cup.3mf) |
| **License** | [Apache 2.0](https://github.com/DevanMetz/Devan-Metz-FreeCAD/blob/main/Fridge%20Cup/LICENSE) |

---

## Dimensions

<p align="center">
  <img src="images/fridge-cup-dimensions.svg" alt="Fridge Cup dimensioned drawing" width="720" />
</p>

---

## Parameters (`VarSet`)

Open the `VarSet` in the FreeCAD model tree to edit any of these — the geometry rebuilds automatically.

| Variable | Default | Unit | Drives |
|---|---:|---|---|
| `Length` | 100 | mm | Outer footprint length (sketch constraint) |
| `Width` | 30 | mm | Outer footprint width (sketch constraint) |
| `Depth` | 75 | mm | Cup height / pad extrusion depth |
| `Thickness` | 3 | mm | Wall thickness (shell) |
| `Fillet` | 5 | mm | Vertical corner fillet radius (top edge uses 2 × `Fillet`) |
| `MagDiameter` | 6.2 | mm | Magnet pocket diameter |
| `MagThickness` | 2 | mm | Magnet pocket depth |
| `MagInset` | 10 | mm | Magnet inset from each corner |
| `Angle` | 60 | ° | Base angle of the trapezoidal bottom face |

---

## Printing

The `.3mf` file is ready to slice in [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/), [Bambu Studio](https://bambulab.com/en/download/studio), [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer), or [Cura](https://ultimaker.com/software/ultimaker-cura/).

**Recommended:**
- **Print orientation:** bottom (closed) face down. Open top faces up — no supports needed anywhere on the part.
- **Magnets:** four 6 × 2 mm neodymium discs press-fit into the back-face pockets. In testing, this was *just barely* enough hold strength to support two full-size dry erase markers without slipping. For anything heavier, increase `MagDiameter` / `MagThickness` and use stronger magnets (or add a fifth/sixth pocket).

---

## Going back

← [Home](Home)
