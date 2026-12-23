# Compact syringe pump with detachable paddle clamp

A 197 mm version of the [Poseidon syringe pump](https://github.com/pachterlab/poseidon)
(the original is 247 mm). A removable upper clamp holds the plunger paddle, so
the carriage can both push and pull the plunger.

![Assembled pump](assembly.png)

[View the full assembly in 3D](stl/compact-pump-assembly.stl): GitHub opens the
STL in a viewer you can rotate. It is for viewing only; print the separate parts
below.

- [Bill of materials](BOM.md)
- [Assembly](ASSEMBLY.md)

## Printed parts

Print one of each. Dimensions are in mm.

| Part | STL | STEP | Size |
|---|---|---|---|
| Base | [stl](stl/pump-base-compact-50mm.stl) | [step](step/pump-base-compact-50mm.step) | 197 × 82.3 × 72 |
| Carriage with fixed lower clamp | [stl](stl/pump-carriage-clamp.stl) | [step](step/pump-carriage-clamp.step) | 29 × 51.5 × 71 |
| Detachable upper clamp | [stl](stl/pump-carriage-upper-clamp.stl) | [step](step/pump-carriage-upper-clamp.step) | 5 × 18.5 × 48 |
| Syringe brace | [stl](stl/pump-syringe-brace.stl) | [step](step/pump-syringe-brace.step) | 12 × 7.9 × 7 |

"50mm" in the base's file name is the amount removed from the original length.
The syringe brace is the unmodified Poseidon part.

## Before you print

- **Syringe fit.** The clamp is shaped for one 60 mL syringe: a paddle about
  30.85 mm across and 1.6 mm thick, on a 24.2 mm cross-shaped stem with 1.6 mm
  webs. Measure yours. The 30 mL and 10 mL syringes in `SYRINGE_RADII` have not
  been checked against it and may need a resized clamp.
- **Travel.** In the CAD, the carriage has roughly 60 mm of travel with the
  60 mL syringe fitted, about half that syringe's volume. The software has no
  end stops, so keep moves inside the travel you measure on the built pump.
- **Status.** Fit and travel were checked in CAD only. Check both on the printed
  parts before using the pump with liquid.

## Citation

Adapted from [pachterlab/poseidon](https://github.com/pachterlab/poseidon). If
you use this hardware, please cite:

Booeshaghi, A. S., Beltrame, E. da V., Bannon, D., Gehring, J. & Pachter, L.
Principles of open source bioinstrumentation applied to the poseidon syringe
pump system. *Scientific Reports* **9**, 12385 (2019).
<https://doi.org/10.1038/s41598-019-48815-9>

## License

These parts derive from Poseidon, copyright (c) 2018 Pachter Lab, and are under
the BSD 2-Clause [license](LICENSE) in this folder, not the MIT license used
for the rest of the repository.
