# One shock, many futures

Companion notes for the 105-second animation `shock.html`. Written for newcomers.

**The story in one sentence:** the frictionless equations allow many answers from one flat shock, while the limit of a certain kind of slightly viscous flow leaves only the flat one.

## Key terms

| Term | Meaning |
|---|---|
| Density, ρ | How much gas is packed into a given space |
| Velocity, v | Speed and direction of the gas |
| Shock | A moving front where density and velocity jump |
| Viscosity | Friction inside the gas. It rounds off sharp changes |
| Euler equations | Gas motion **without** viscosity |
| Navier–Stokes equations | Gas motion **with** viscosity |
| Weak solution | A solution tested through averages, so jumps are allowed |
| Entropy condition | Mechanical energy may be lost at a shock, never created |

## Scene 1: The jump (0:00–0:15)

Dense gas pushes into still, thinner gas. A tagged parcel of gas is squeezed to half its width as the front passes, so its density doubles.

At the jump the slope is unbounded, so ∂ρ/∂x does not exist there.

## Scene 2: Weak solution (0:15–0:40)

Mass conservation is used as the example. Momentum works the same way.

1. Original equation: ∂ₜρ + ∂ₓ(ρv) = 0
2. Multiply by a smooth **test function** φ and integrate
3. Integrate by parts, so the derivatives move onto φ:

   ∬ (ρ ∂ₜφ + ρv ∂ₓφ) dx dt + ∫ ρ₀ φ₀ dx = 0

Step 3 defines a weak solution. It must hold for **every** test function.

The **window** is the region where φ is above zero. With φ held still, step 3 says that the weighted mass in the window grows as fast as the net inflow:

d/dt ∫ ρφ dx = ∫ ρv ∂ₓφ dx

## Scene 3: Entropy filter (0:40–0:55)

| Candidate | Conserves mass and momentum | Creates no energy | Kept |
|---|---|---|---|
| Compression shock | Yes | Yes | Yes |
| Expansion "shock" | Yes | No | No |

The expansion shock passes the weak test but creates energy. Physically, gas that is pulling apart forms a smooth, spreading rarefaction wave.

## Scene 4: Many futures (0:55–1:20)

Three solutions start from the same flat jump.

- **A** keeps a single front.
- **B and C** have two fronts. On a position–time plot, the region between them is a widening **wedge**.

Inside the wedge, density and speed are uniform, but the direction of motion flips on finer and finer scales. B and C mix different angles that have the same average.

These solutions satisfy the weak equations and the entropy condition, so those rules cannot choose between them. They are built by a method called **convex integration**.

## Scene 5: Which is real? (1:20–1:45)

Add viscosity, and the sharp jump becomes a smooth ramp. Turn the viscosity down, and the ramp approaches the flat shock A.

**Precise claim:** the planar shock is unique and stable within a particular class of vanishing-viscosity limits, up to a shift in position.

Conditions in the theorem:

- Isentropic gas with pressure ρ^γ, where 1 < γ ≤ 2
- Viscosity μ = ρ and λ = 0
- A small density jump
- Nearly planar initial data, on a strip that repeats in the sideways direction

## Limits of the animation

- It is a schematic, not a numerical simulation.
- The angles in B and C are illustrative and not taken from a paper.
- Real oscillations are infinitely fine. The refinement steps are stages of the construction, not physical time.
- B and C still solve the Euler equations. That they cannot be limits of the viscous class is an inference from the uniqueness statement.
- B and C are not matched to the small-jump case of the 2026 theorem.
- The 2026 paper is a preprint, and only part of its text was checked.

## Sources

- E. Chiodaroli, C. De Lellis, O. Kreml, [Global ill-posedness of the isentropic system of gas dynamics](https://arxiv.org/pdf/1304.0123), 2015. Non-uniqueness for particular jump data with pressure ρ².
- S. Markfelder, C. Klingenberg, [The Riemann problem for the multidimensional isentropic system of gas dynamics is ill-posed if it contains a shock](https://arxiv.org/abs/1708.01063), 2018.
- G. Chen, J. Cheng, A. Vasseur, Y. Wang, [Uniqueness and stability of planar shock wave to 2D compressible Euler equations in the vanishing viscosity limit](https://arxiv.org/abs/2610.10341), 2026.
