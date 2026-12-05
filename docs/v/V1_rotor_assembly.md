# V1 · Rotor assembly

## Scope

Checks [R1](../r/R1_rotor_assembly.md): that the assembled frequencies are the blade
frequencies (R1.6), once per blade and in ascending order, and that the participation
(R1.7) names the right blade mode for each rotor mode.

## Method

- **Euler-Bernoulli cantilevers.** Each blade carries the first three bending modes of
  a uniform fixed-free beam with $EI = \mu = L = 1$: $\beta_n L = 1.8751, 4.6941,
  7.8548$ and $\omega_n = (\beta_n L)^2$ {cite:p}`blevins1979`, sampled at four free
  stations with a lumped mass matrix. Two identical blades sit on a hub with mass,
  inertia, shaft stiffness and azimuths $0$ and $\pi$, at $\Omega = 0$.
- **Unlike blades.** Two blades with frequencies $\{1, 4\}$ and $\{2, 3\}$ Hz at
  $\Omega = 5$ rad/s, and two with one and two modes, check the sorting and the zero
  padding of the participation.

## Results

| Check | Result |
|---|---|
| Assembled frequencies of two identical cantilevers | each $\omega_n / 2\pi$ twice, to $10^{-12}$ relative |
| Frequencies ascending | yes |
| Ties keep blade order | rotor modes $2n$ and $2n+1$ are blade 0 and blade 1 of mode $n$ |
| Participation, unlike blades | slow-0, fast-0, fast-1, slow-1 at 1, 2, 3, 4 Hz; each row sums to 1 |
| Unequal mode counts | shape $(3, 2, 2)$, unused slot zero |
| Rotor speed | recorded; the frequencies at $\Omega = 5$ rad/s are the blade frequencies, as R1's limits state |
| Docstring example | $[1, 1, 3, 3]$ Hz for two blades with modes at 1 and 3 Hz |

## Limits

These checks confirm the uncoupled model of R1, including its independence of $\Omega$.
They cannot show that the model is adequate for a real rotor: that needs a comparison
with a code that keeps the Coriolis and hub terms.

## In CI

| Check | Tolerance in the test |
|---|---|
| Identical cantilevers | $10^{-12}$ relative; participation exact (`tests/test_uncoupled_cantilever_rotor.py`) |
| Unlike blades and participation | $10^{-12}$ relative; participation exact (`test_participation_is_one_blade_mode_per_rotor_mode`) |
| Unequal mode counts | exact (`test_unequal_mode_counts_pad_participation`) |
| Docstring example | exact, as a doctest in `docs.yml` |
