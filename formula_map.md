# Formula Map

Mapping of every formula the program covers, grouped by AP Physics C: Mechanics unit. Items marked **[Sheet]** are on the official AP Physics C: Mechanics equation sheet; **[Extra]** are commonly tested but not printed on the sheet.

## 1. Kinematics

- **[Sheet]** `v = v0 + a*t`
- **[Sheet]** `x = x0 + v0*t + (1/2)a*t^2`
- **[Sheet]** `v^2 = v0^2 + 2a(x-x0)`
- **[Extra]** `x = x0 + ((v+v0)/2)*t`
- **[Sheet]** `v = dx/dt`, `a = dv/dt = d^2x/dt^2`  (Calculus tools menu)
- **[Sheet]** `Δv = ∫ a(t) dt`,  `Δx = ∫ v(t) dt`  (Calculus tools menu)
- Projectile:
  - **[Extra]** Range `R = v0^2 sin(2θ)/g`
  - **[Extra]** Max height `H = (v0 sin θ)^2/(2g)`
  - **[Extra]** Time of flight `T = 2 v0 sin θ / g`
  - Components `vx = v cos θ`, `vy = v sin θ`
  - `y(t) = y0 + v0 sin θ * t − (1/2)g t^2`
  - `x(t) = x0 + v0 cos θ * t`
  - Trajectory `y(x) = x tan θ − g x^2/(2(v0 cos θ)^2)`
  - Lands from height `h` solved via CAS `solve()`

## 2. Newton's Laws / Forces

- **[Sheet]** `ΣF = m a`
- **[Sheet]** `F = dp/dt`
- **[Sheet]** `F_fric ≤ μ N`  (static max and kinetic)
- **[Sheet]** `a_c = v^2/r`
- Normal force routes: flat, incline `N = mg cos θ`, with vertical accel `N = m(g+a)`, loop top/bottom
- **[Sheet]** Spring `F_s = −k x`
- **[Extra]** Incline acceleration `a = g(sin θ − μ cos θ)`
- **[Extra]** Atwood: simple, one-on-table, one-on-incline
- **[Extra]** Banking: frictionless angle, friction max v, friction min v
- **[Extra]** Vertical loop: min top speed `v = √(gr)`, normal force at top/bottom
- **[Extra]** Linear drag terminal `v_T = mg/b`, v(t) = (mg/b)(1 − e^(−bt/m))
- **[Extra]** Quadratic drag terminal `v_T = √(mg/c)`

## 3. Work, Energy, Power

- **[Sheet]** `W = ∫ F · dr` (and `W = F d cos θ` constant-force form)
- **[Sheet]** Work–KE theorem `W_net = ΔK`
- **[Sheet]** `K = (1/2) m v^2`
- **[Sheet]** `U_g = m g y`  (near-surface)
- **[Sheet]** `U_s = (1/2) k x^2`
- **[Sheet]** `P = dW/dt`, average `P = W/t`
- **[Sheet]** `P = F · v` (constant or instantaneous)
- **[Sheet]** Conservation `K_f + U_f = K_i + U_i + W_nc`
- **[Extra]** Rolling-body total `K = (1/2) m v^2 + (1/2) I ω^2`

## 4. Momentum / Systems of Particles

- **[Sheet]** `p = m v`
- **[Sheet]** `J = ∫ F dt = Δp`
- **[Sheet]** `F = dp/dt`
- **[Sheet]** Center of mass `r_cm = Σ m_i r_i / Σ m_i`  (2- and 3-particle forms)
- `v_cm = Σ m_i v_i / Σ m_i`
- 1D elastic collision (two closed-form `v1f, v2f`)
- 1D perfectly inelastic `v_f = (m1 v1 + m2 v2)/(m1+m2)`
- **[Extra]** Coefficient of restitution `e = (v2f − v1f)/(v1i − v2i)`

## 5. Rotation / Circular Motion

- **[Sheet]** `I = ∫ r^2 dm = Σ m_i r_i^2` (point-mass form)
- **[Sheet]** `τ = r × F`  (scalar `τ = r F sin θ`)
- **[Sheet]** `Στ = I α`
- **[Sheet]** `τ = dL/dt`
- **[Sheet]** `L = r × p = I ω` (`L = m v r` and `L = m v r sin θ` for points)
- **[Sheet]** `K_rot = (1/2) I ω^2`
- **[Sheet]** Angular kinematics: `ω = ω0 + α t`, `θ = θ0 + ω0 t + (1/2) α t^2`, `ω^2 = ω0^2 + 2α(θ−θ0)`
- **[Sheet]** Parallel axis `I = I_cm + M d^2`
- **[Sheet]** Translational/rotational link `v = r ω`, **[Extra]** `a_t = r α`
- Standard inertias (point, hoop, disk, solid sphere, **[Extra]** hollow sphere, rod-center, rod-end)
- **[Extra]** Conservation of angular momentum `I_i ω_i = I_f ω_f`

## 6. Oscillations / SHM

- **[Sheet]** Spring period `T = 2π √(m/k)`,  `ω = √(k/m)`
- **[Sheet]** Simple pendulum `T = 2π √(L/g)`
- **[Extra]** Physical pendulum `T = 2π √(I / (m g d))`
- **[Sheet]** `ω = 2π/T = 2π f`
- **[Sheet]** `x(t) = A cos(ω t + φ)`
- **[Extra]** `v(t) = −A ω sin(ω t + φ)`,  `a(t) = −A ω^2 cos(ω t + φ)`
- **[Extra]** `v_max = A ω`,  `a_max = A ω^2`
- **[Sheet]** Total SHM energy `E = (1/2) k A^2`

## 7. Gravitation

- **[Sheet]** `F = G m1 m2 / r^2`
- **[Sheet]** `g = G M / r^2`
- **[Sheet]** `U_G = −G M m / r`
- **[Sheet]** Orbit speed `v = √(G M / r)`
- **[Sheet]** Kepler `T = 2π √(r^3/(G M))`
- **[Extra]** Escape speed `v_esc = √(2 G M / r)`
- **[Extra]** Total bound-orbit energy `E = −G M m / (2 r)`

## 8. Calculus tools (numerical + CAS)

The program uses `u` as the dummy variable. `nInt` does the integrals, the CAS `d()` does derivatives, the `|` substitution operator evaluates at a point.

- `J = ∫ F(t) dt`
- `v_f = v_0 + (1/m) ∫ F(t) dt`
- `W = ∫ F(x) dx`
- `W = ∫ F(t) v(t) dt` (plus `P_avg = W/Δt`)
- `Δv = ∫ a(t) dt`,  `Δx = ∫ v(t) dt`
- `d/du f(u)` at a point
- `U(x) = − ∫ F(x') dx'` from a reference
- `F = − dU/dx`

## Chained-solver helpers

- **GETA** (find acceleration): `Fnet=ma` · incline · `a_c=v^2/r` · `a_c=ω^2 r` · `a_t=rα` · `dv/dt` · given. Dispatches back to `KINV1_GO`, `KINV2_GO`, `KINX1_GO`, `KINT1_GO`, `KINT2_GO`.
- **GETI** (find moment of inertia): point · hoop · disk · solid sphere · hollow sphere · rod-center · rod-end · parallel axis · given. Dispatches back to `ENROLL_GO`, `ROTTAU_GO`, `ROTAL_GO`, `ROTEN_GO`, `ROTL1_GO`.
