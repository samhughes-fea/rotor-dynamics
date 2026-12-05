# R · Reference theory

The R manual derives what rotor-dynamics computes. Each R document states the problem,
the definitions and assumptions, the derivation equation by equation, the algorithm,
the function that implements it, its limits, the V document that checks it and its
references. Equations are numbered by document, (R1.2), and symbols are listed in
[R0](R0_notation.md).

The blade modes are inputs. Their derivation (the blade eigenproblem, centrifugal
stiffening, the section stiffness and mass) belongs to the tool that produced them,
[1d-fem](https://github.com/samhughes-fea/1d-fem) or later
[shell-fem](https://github.com/samhughes-fea/shell-fem), and is not repeated here.

## Documents

| Key | Title | Implemented in | Checked in |
|---|---|---|---|
| [R0](R0_notation.md) | Notation, abbreviations and bibliography | – | – |
| [R1](R1_rotor_assembly.md) | Rotor assembly in blade modal coordinates | `assemble_rotor`, `BladeModalModel`, `RotorResult` | [V1](../v/V1_rotor_assembly.md) |
| [R2](R2_modal_response.md) | Modal response by the average-acceleration method | `assemble_rotor` with `AerodynamicLoadSeries` | [V2](../v/V2_modal_response.md) |

```{toctree}
:maxdepth: 1
:caption: R documents

R0_notation
R1_rotor_assembly
R2_modal_response
```
