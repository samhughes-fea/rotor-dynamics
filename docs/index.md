# rotor-dynamics

Assembles a rotor from blade modal models, a hub and shaft, the rotor speed and an aerodynamic load series. It does not compute blade modes or blade sections.

The documentation follows the suite's shared
[documentation standard](https://github.com/samhughes-fea/repository-guidelines/blob/main/standards/documentation.md):
**U** says how to use the package, **R** derives what it computes, **V** is the
evidence that it computes it correctly, and **D** records how it is developed.

## Start here

- **Assemble a rotor and read its frequencies:** the [contract](u/U1_contract.md), the
  assembly and its assumptions [R1](r/R1_rotor_assembly.md), the evidence
  [V1](v/V1_rotor_assembly.md).
- **Respond to a load series:** [R2](r/R2_modal_response.md), with its limits on
  damping and time step, and [V2](v/V2_modal_response.md).

How rotor-dynamics fits with the other tools of the suite, and what it must never hold, is
in the shared [repository types](https://github.com/samhughes-fea/repository-guidelines/blob/main/standards/repo-types.md)
and [architecture](https://github.com/samhughes-fea/repository-guidelines/blob/main/standards/architecture.md#across-the-suite)
standards; its layer is its entry in the guidelines'
[`repos.yml`](https://github.com/samhughes-fea/repository-guidelines/blob/main/repos.yml).

```{toctree}
:maxdepth: 2

u/index
r/index
v/index
d/index
```
