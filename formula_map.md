# Formula Map

Use this as the extension map for `physc_chained_solver.ti.txt`.

## Kinematics

- `v=v0+a*t`
- `x=x0+v0*t+.5*a*t^2`
- `v^2=v0^2+2*a*(x-x0)`
- `x=x0+((v+v0)/2)*t`
- Projectile:
  - `R=v0^2*sin(2*theta)/g`
  - `H=(v0*sin(theta))^2/(2g)`
  - `T=2v0*sin(theta)/g`

Missing acceleration routes:

- `a=Fnet/m`
- `a=g(sin(theta)-mu*cos(theta))`
- `a_c=v^2/r`
- `a_c=omega^2*r`

## Newton's Laws / Forces

- `Fnet=m*a`
- `N=mg`
- `N=mg*cos(theta)`
- `f=mu*N`
- `F_s=-k*x`
- `F_c=m*v^2/r`

## Work, Energy, Power

- `W=F*d*cos(theta)`
- `K=.5*m*v^2`
- `Ug=m*g*y`
- `Us=.5*k*x^2`
- `P=W/t`
- `P=F*v*cos(theta)`
- `Kf+Uf=Ki+Ui+Wnc`

## Systems / Momentum

- `p=m*v`
- `J=Favg*dt`
- `J=pf-pi`
- `vf=v0+J/m`
- `xcm=(m1*x1+m2*x2)/(m1+m2)`
- 1D elastic collision formulas
- Perfectly inelastic collision formula

## Rotation / Circular Motion

- `I=mr^2`
- `I=MR^2`
- `I=.5MR^2`
- `I=(2/5)MR^2`
- `I=(1/12)ML^2`
- `I=(1/3)ML^2`
- `I=Icm+Md^2`
- `tau=rFsin(theta)`
- `tau=I*alpha`
- `omega=omega0+alpha*t`
- `theta=theta0+omega0*t+.5*alpha*t^2`
- `omega^2=omega0^2+2alpha*(theta-theta0)`
- `v=r*omega`
- `Krot=.5Iomega^2`
- `L=Iomega`

## Oscillations

- `T=2pi*sqrt(m/k)`
- `T=2pi*sqrt(L/g)`
- `omega=2pi/T`
- `x=A*cos(omega*t+phi)`
- `vmax=A*omega`
- `E=.5*k*A^2`

## Gravitation

- `F=Gm1m2/r^2`
- `g=GM/r^2`
- `U=-GMm/r`
- `v_orbit=sqrt(GM/r)`
- `T=2pi*sqrt(r^3/(GM))`
- `vesc=sqrt(2GM/r)`

## Time-dependent Functions

The calculator program uses `nInt` with variable `u`.

- `J=integral F(t) dt`
- `vf=v0+(1/m)integral F(t) dt`
- `W=integral F(x) dx`
- `W=integral F(t)*v(t) dt`
- `Delta v=integral a(t) dt`
