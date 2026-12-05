# V · Validation

The V manual is the evidence that rotor-dynamics computes what the
[R manual](../r/index.md) derives. Each V document evaluates the code against a closed
form or a hand calculation, states the error measured, and names the test that keeps
the check in CI. Each R document links to the V document that checks it, and each V
document links back.

## Documents

| Key | Title | Checks | R | Tests |
|---|---|---|---|---|
| [V1](V1_rotor_assembly.md) | Rotor assembly | Identical Euler-Bernoulli cantilevers, unequal mode counts, participation, ordering of equal frequencies | [R1](../r/R1_rotor_assembly.md) | `tests/test_uncoupled_cantilever_rotor.py`, `tests/test_modal_response.py` |
| [V2](V2_modal_response.md) | Modal response | Static answer, projection on mass-matrix modes, first step by hand, step response against the discrete and exact closed forms | [R2](../r/R2_modal_response.md) | `tests/test_modal_response.py` |

No check yet compares an assembled rotor with an independent rotor code or with
measured rotor frequencies. That needs the Coriolis and hub terms that R1 leaves out.

```{toctree}
:maxdepth: 1
:caption: V documents

V1_rotor_assembly
V2_modal_response
```
