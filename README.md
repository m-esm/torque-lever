# torque-lever

A 3D-printable lever for measuring the operating torque of a door lock tailpiece with a
cheap digital luggage scale.

Built to answer one question: how many Nm does it take to retract an **Abloy 4190** latch?
That number selects the motor for a DIY smart-lock actuator (see the parent project,
a printed spur + sector-gear lock drive).

## How it works

The lever slots onto the lock's flat blade tailpiece (7.2 × 2.0 mm). A string/hook hole sits
at exactly **102 mm** from the shaft axis, so:

```
torque [Nm] = luggage-scale reading [kg] × 9.81 × 0.102 ≈ reading × 1.00
```

**1 kg on the scale = 1 Nm.** A second hole at 51 mm gives ×0.5 for finer resolution.

## Measuring

1. Expose the tailpiece blade, slide the lever on.
2. Hook a digital luggage scale (max-hold function) through the 102 mm hole.
3. Pull perpendicular to the arm, slowly, until the latch fully retracts.
4. The held peak in kg is your torque in Nm.
5. Measure the worst case (door closed, latch on the strike plate). 5 pulls, keep the max,
   add ~50% margin before sizing a motor.

## Building

```bash
python3 build.py   # exports torque_lever.stl
```

Parametric Python (trimesh + manifold3d + shapely). Print flat on a Bambu A1 or any FDM
printer, PLA, solid or high infill.
