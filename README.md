# AP Physics C Mechanics TI-Nspire Solver

This folder contains a pasteable TI-Nspire CX II CAS program:

- `physc_chained_solver.ti.txt`

It is designed for AP Physics C Mechanics only: kinematics, Newton's laws, work/energy/power, momentum/systems, rotation/circular motion, oscillations, gravitation, and simple time-dependent functions.

## Install in TI-Nspire CX CAS Student Software

1. Open the TI-Nspire CX CAS Student Software.
2. Create a new document with a Calculator page.
3. Open `Menu > Functions & Programs > Program Editor > New`.
4. Name the program `physc`.
5. Choose `Program`.
6. Replace the generated code with the contents of `physc_chained_solver.ti.txt`.
7. Check syntax.
8. Run it from a Calculator page with:

```text
physc()
```

## Important use notes

- Use SI units unless the problem clearly says otherwise.
- Use radians for angles.
- For function prompts, enter expressions using `u`, for example:

```text
3*u^2+4
```

- The program does not read word problems automatically. It helps after you identify the model, then it asks what you know and routes you to missing variables.

## Example chained workflow

Target: final velocity from

```text
v^2=v0^2+2a(x-x0)
```

If you do not know acceleration, select `0` when asked if you know `a`. The program offers routes such as:

- `Fnet=m*a`, then asks for `Fnet` and `m`
- incline acceleration, then asks for angle and friction coefficient
- given directly

It then feeds the acceleration back into the kinematics equation.

## Scope and limitations

This is a practical calculator helper, not a full symbolic AI tutor. AP Physics C problems often require choosing the correct physical model first. The program covers the common core equations and gives missing-variable routes, but unusual multi-stage problems may still need manual setup.
