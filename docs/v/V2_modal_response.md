# V2 · Modal response

## Scope

Checks [R2](../r/R2_modal_response.md): the projection (R2.1), the start (R2.6), one
Newmark step (R2.5), and the accuracy statements (R2.7)–(R2.9).

## Method

Single-mode blades, with the modal force known by hand, and one two-DOF blade with a
full mass matrix:

- **Static answer.** One sample of a load $F$ gives $q = F/k$.
- **Projection.** A blade with $\mathbf M = \operatorname{diag}(2, 3)$ and mass-orthogonal
  shapes $(1, 1)$ and $(3, -2)$, so $m = 5$ and $30$ kg by (R1.3); one sample of
  $\mathbf f = (5, -2)$ gives $q_j = \boldsymbol\phi_j^\mathsf T \mathbf f / (m_j \omega_j^2)$.
- **Uncoupled blades.** Loading one blade leaves the other at rest.
- **First step.** (R2.5) evaluated by hand for one step from rest.
- **Step response.** $m = 2$ kg, $f = 0.5$ Hz, $F = 4$ N, $\Delta t = 0.05$ s
  ($\omega \Delta t = 0.157$), 400 steps (20 s, ten periods), against the discrete
  closed form (R2.9) and the exact $\frac{F}{k}(1 - \cos\omega t)$.

## Results

| Check | Result |
|---|---|
| Static answer, single mode and through $\boldsymbol\Phi$ | $10^{-12}$ relative |
| Projection on mass-matrix modes | $10^{-12}$ relative |
| Unloaded blade | exactly zero |
| First Newmark step against (R2.5) | $10^{-12}$ relative |
| Step response against (R2.9) | within $10^{-10} F/k$ over 400 steps: the method is the rotation (R2.7) to rounding |
| Step response against the exact solution | within $\frac{F}{k}(\omega - \theta/\Delta t)\,t$ at every sample; the period elongation is $0.21\,\%$ |
| Period elongation against $x^2/12$ | within $x^4/40$, confirming the series (R2.8) |

## Limits

No check has damping, varying time steps or a load from a BEM tool; the series used
are constant or single samples.

## In CI

| Check | Tolerance in the test |
|---|---|
| Static answer | $10^{-12}$ relative (`test_one_sample_load_is_the_static_modal_coordinate`) |
| Projection | $10^{-12}$ relative (`test_one_sample_load_projects_onto_mass_matrix_modes`) |
| Unloaded blade | exact (`test_unloaded_blade_stays_at_rest_when_the_other_is_forced`) |
| First step | $10^{-12}$ relative (`test_newmark_first_step_matches_average_acceleration`) |
| Step response and elongation | $10^{-10} F/k$; the bound above; $x^4/40$ (`test_step_load_follows_the_discrete_closed_form`) |

All in `tests/test_modal_response.py`.
