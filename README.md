hi this is my solar system sim :)

# 2D Orbital Simulation

A simple Python simulation of a planet (Earth by default) orbiting the Sun under Newtonian gravity. It uses a step-by-step numerical integrator and shows the result as an animated Plotly chart, with a Play/Pause button, the planet's position, and its orbit trail.

## Physics

The Sun stays fixed at the origin, and the planet feels only the Sun's gravity:

$$\vec{a} = -\frac{G M_\odot}{r^2}\,\hat{r} = -\frac{G M_\odot}{r^3}\,\vec{r}$$

Split into x and y components:

$$a_x = -\frac{G M_\odot\, x}{r^3}, \qquad a_y = -\frac{G M_\odot\, y}{r^3}, \qquad r = \sqrt{x^2 + y^2}$$

### Integration method

Each time step Δt updates the velocity first, then uses that **new** velocity to update the position:

```
v ← v + a(x) · Δt
x ← x + v · Δt
```

This is the **semi-implicit (symplectic) Euler** method. Unlike basic Euler, it keeps energy bounded over long runs, so the orbit stays closed instead of slowly spiraling outward.

## Default parameters

| Parameter | Value | Meaning |
|---|---|---|
| `G` | 6.67430 × 10⁻¹¹ m³ kg⁻¹ s⁻² | Gravitational constant |
| `SUN_MASS` | 1.989 × 10³⁰ kg | Mass of the Sun |
| `planet_mass` | 5.972 × 10²⁴ kg | Mass of Earth (not used yet; kept for future multi-body versions) |
| `initial_position` | [1.496 × 10¹¹, 0] m | 1 AU from the Sun on the x-axis |
| `initial_velocity` | [0, 29.78 × 10³] m/s | Earth's mean orbital speed, perpendicular to the radius |
| `time_step` | 3600 s | 1 hour |
| `steps` | 500 | Number of integration steps |

All units are SI (meters, seconds, kilograms).

## Requirements

```
pip install plotly
```

## Usage

Run the script or notebook cell. `fig.show()` opens the animation in your browser or notebook. Press **Play** to watch the planet move along its orbit.

To use the simulation on its own, without the animation:

```python
trajectory = simulate_orbit(position, velocity, time_step, steps)
x_coords, y_coords = zip(*trajectory)
```

`simulate_orbit` returns a list of `(x, y)` positions, one per step.

**Note:** `position` and `velocity` are **changed in place**. Pass in copies (e.g. `list(initial_position)`) if you want to run the simulation more than once from the same starting conditions.

## Tuning

- **Simulated time** = `time_step × steps`. A full Earth year is about 31.6 million seconds, so with 1-hour steps you need about 8,766 steps.
- **Accuracy:** smaller time steps are more accurate. One hour is already plenty for a near-circular orbit at 1 AU.
- **Animation performance:** each frame redraws the whole trail so far, so the amount of data grows with the square of the frame count. Keep the animation to a few hundred frames by plotting only every *n*-th step (`frame_skip`), even if the simulation itself uses many more steps.

## Limitations / possible extensions

- Two bodies only, with the Sun fixed in place (no barycentric motion). The planet's mass has no effect.
- 2D only.
- Possible next steps: multiple planets with planet–planet gravity, a Velocity Verlet or RK4 integrator, and plots of energy and angular momentum to check the integrator's accuracy.
