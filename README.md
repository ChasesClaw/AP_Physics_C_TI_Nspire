# AP Physics C: Mechanics — TI-Nspire CX II CAS Solver

A single pasteable TI-Nspire CX CAS program that walks you through every Mechanics formula on the AP equation sheet, plus the high-yield extras (Atwood, banking, loop, rolling, physical pendulum, drag, etc). It runs as a chained solver: pick a target variable, the program asks for inputs, and if you don't have one it offers routes through other equations to compute it for you.

Two files:

- [physc_chained_solver.ti.txt](physc_chained_solver.ti.txt) — the pasteable program source
- [formula_map.md](formula_map.md) — every formula the program implements, tagged **[Sheet]** vs **[Extra]**

## Install in TI-Nspire CX CAS Student Software

1. Open the TI-Nspire CX CAS Student Software.
2. Create a new document → add a Calculator page.
3. `Menu → Functions & Programs → Program Editor → New…`
4. Name it `physc`, Type = Program, Library Access = None.
5. **Important:** the editor pre-fills `Define physc()=`, `Prgm`, and `EndPrgm`. The file `physc_chained_solver.ti.txt` already contains those wrappers, so you have to **clear the editor first** or you'll have them twice and get a syntax error.
   - Click anywhere in the program area.
   - `Ctrl+A` (Select All) → `Delete`. The editor will be completely empty.
   - Paste the full contents of `physc_chained_solver.ti.txt`.
6. `Menu → Check Syntax & Store` (or `Ctrl+B`).
7. From a Calculator page, run with:

```
physc()
```

## Usage rules

- **SI units only.** Convert before entering.
- **Angles in radians.** The program never converts.
- **Function entries use `u` as the variable.** Example: when asked for `F(u)`, enter `3*u^2+4`.
- The program does not read word problems. You identify the physical model; the program handles the algebra and any missing-variable chase.

## Main menu (areas)

1. Kinematics — `v`, `x`, `a`, `t`, projectile
2. Forces / Newton — Fnet, normal, friction, incline, spring, Atwood, banking, loop, drag
3. Energy / Work / Power — W, K, U_g, U_s, P, energy conservation, work–KE theorem, rolling K
4. Momentum / Systems — p, J, vf, CoM (2/3 particles), v_cm, elastic, inelastic, restitution, F=dp/dt
5. Rotation / Circular — I (7 shapes + parallel axis), τ, α, angular kinematics, circular motion, K_rot, L, conservation of L
6. Oscillations / SHM — spring, pendulum, **physical pendulum**, ω from k/m or T/f, x(t)/v(t)/a(t), vmax/amax, total energy
7. Gravitation / Orbits — F, g, U, v_orbit, T_orbit, v_esc, total bound-orbit energy
8. Calculus tools — ∫F(t)dt, ∫F(x)dx, ∫F(t)v(t)dt, ∫a(t)dt, ∫v(t)dt, d/du f(u), U from F, F from U

## Chained solver — how it works

Whenever an equation needs a variable you haven't entered, the program asks "Know `a`? 1=yes" (or `I`, etc.). If you say no, it drops into a sub-menu of *every way to find that variable*, runs the side calculation, displays the intermediate value, and feeds it back into the main equation automatically.

There are two centralized helpers:

- **`GETA`** — find acceleration via `Fnet=ma`, incline, centripetal `v^2/r`, centripetal `ω^2 r`, tangential `rα`, calculus `dv/dt`, or given.
- **`GETI`** — find moment of inertia via point mass, hoop, disk, solid sphere, hollow sphere, rod-center, rod-end, parallel-axis, or given.

Both helpers route back to the right call site using a `retv` dispatch.

### Worked example — your `v² = v0² + 2a(x−x0)` case

```
You want: v
Menu → Kinematics → v final → v^2=v0^2+2a*dx
Prompts: v0, x0, x, Know a? → 0
GETA menu → Fnet=m*a → enter Fnet, m → program prints a = Fnet/m
Then prompts: sign → program prints dx, then v
```

## CAS features it relies on

- `nInt(expr, u, a, b)` for definite integrals.
- `d(expr, u)` for symbolic derivatives.
- `expr | u = t` substitution operator for evaluating at a point.
- `solve(equation, var)` for the position-equation quadratic (find time) and "lands from height h" projectile.

These all require the CAS edition (CX CAS or CX II CAS).

## Scope and limits

- Vectors are scalar-componentized — the user has to project onto axes before plugging in.
- No symbolic free-body diagram. You decide what model applies.
- Multi-stage problems (e.g., collision then incline then spring) require running the relevant menu in sequence, copying intermediate values between menus.
- Numerical answers use `g = 9.8 m/s²` and `G = 6.674e−11`. Edit the constants at the top of the program to change them.
