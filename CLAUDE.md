# Torque Lever — Abloy 4190 tailpiece torque measurement tool

## Mission

Design and 3D-print a **torque-measuring lever** that clamps onto a door lock's flat blade
tailpiece so the lock's operating torque can be measured with a cheap digital luggage scale.
One number comes out of this project: **the peak torque (Nm) needed to fully retract the
Abloy 4190 latch**. That number picks the motor for the sibling smart-lock project.

## Why this exists (context from the parent project)

The parent project is `~/Desktop/myprojects/finnish-doors` — a 3D-printed, motor-driven lock
actuator for an Abloy 4190 (Finnish door). Its TT gearmotor's internal plastic gears **stripped**
while opening the real lock. Before buying/committing to a replacement motor, the real tailpiece
torque must be measured (decision gate set 2026-07-06). The measurement decides:

| Measured peak torque | Motor choice (through the drive's 6.7:1 external reduction) |
| --- | --- |
| ≤ 0.5 Nm | metal-gear TT drop-in (no housing rework) |
| ≤ ~1 Nm | N20 micro metal gearmotor 6V 240RPM (4 pcs on hand, Tray 1) — needs motor-tray rework |
| 1–1.5+ Nm | NEMA 17 stepper (12 pcs on order) — biggest rework, no gearbox to strip, free position feedback |

Add ~50% margin on top of the measured max before choosing.

## The tool to build

A flat printed **lever arm**:

- **Blade slot** at one end: the lock's tailpiece is a flat steel blade,
  **7.2 mm wide × 2.0 mm thick** (measured by the user with calipers, 2026-07-03; total exposed
  length 46.8 mm to a bent tab at the lock end). The slot should engage 10–15 mm of blade depth.
  Fit: start at **+0.3 mm total clearance** (slot 7.5 × 2.3) — snug beats sloppy here; slot
  clearance only adds angular slop, it does not corrupt the torque reading. Make it a
  test-print tunable.
- **String/hook hole at exactly 102.0 mm** from the blade-slot (shaft) axis. At r = 102 mm,
  torque [Nm] = scale reading [kg] × 9.81 × 0.102 = **reading × 1.0006** → **1 kg on the scale
  = 1 Nm**, no math. Hole ~Ø4–5 mm for the luggage-scale strap/hook or a loop of string.
- Optional second hole at **51.0 mm** (reading × 0.5 Nm) in case the torque turns out tiny and
  more scale resolution is wanted — cheap to add.
- **Stiffness**: worst case ~3 kg at 102 mm = ~3 Nm bending moment at the slot end. Print the
  arm FLAT (bending load in-plane with the layers), ~6 mm thick × ≥15 mm wide near the root,
  can taper toward the hole end. 6 walls / high infill or just solid — it's a tiny part.
- Mark the hole distances on the part (embossed "102" / "51" text, ≥0.6 mm feature size) so the
  tool is self-documenting.
- Nice-to-have: a slot on BOTH ends (one 7.2×2.0, one slightly larger like 8×2.5) costs nothing
  and covers measurement error in the blade dims.

## Measurement protocol (document this in the README for the user)

1. Remove the actuator housing from the door so the tailpiece blade is exposed. Slide the lever on.
2. Hook a **digital luggage scale** (with max-hold function; ~€6–13 at Clas Ohlson / Motonet /
   Verkkokauppa.com) through the 102 mm hole.
3. Pull **perpendicular to the arm, slowly** (static, no jerking) until the latch fully retracts.
4. Read the held peak. **kg = Nm** at the 102 mm hole.
5. Measure the WORST case: door closed, latch riding the strike plate, light pressure on the door.
   Repeat 5×, keep the max.

## Print target & toolchain (inherited from finnish-doors)

- **Printer**: Bambu Lab A1, 0.4 mm nozzle, generic PLA. Min printable feature **0.6 mm**
  (Arachne smooths anything thinner). 0.16–0.20 mm layers are fine for this part.
- **Modeling**: parametric Python — `trimesh` + `manifold3d` + `shapely` (all installed via
  `pip3 install --user`). Write a single `build.py` with a PARAMETERS block at the top that
  exports `torque_lever.stl`. No OpenSCAD (not installed on this machine).
- Verify the STL is watertight and visually check a render/screenshot before calling it done.
- Optional: the `bambu-3mf-export` skill can bake a ready-to-slice `.3mf` project.

## Conventions

- Git: commit after every meaningful change, plain messages, **no AI attribution lines**.
- Keep the whole thing small: one build script, one STL, a README with the protocol and the
  decision table. This is a one-evening tool, not a platform.
