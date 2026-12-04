# Scope

**Type: tool** ([repository types](https://github.com/samhughes-fea/repository-guidelines/blob/main/standards/repo-types.md)),
layer 7 of the suite: it takes the blade modes a structural tool produces and the
loads a blade-element momentum tool returns, as plain arrays, and imports neither.

`rotor-dynamics` assembles a rotor from blade modal models, a hub and shaft, the
rotor speed and an aerodynamic load series.

## In scope

- Rotor assembly in modal coordinates: mass, stiffness and gyroscopic matrices
  from blade modal models and the hub and shaft.
- Assembled rotor frequencies, including rotation.
- The participation of each blade mode in each rotor mode.
- The modal response of the assembled rotor to an aerodynamic load series.

## Out of scope

| Topic | Where it belongs |
| --- | --- |
| Blade modes, centrifugal stiffening, the blade eigenproblem | [1d-fem](https://github.com/samhughes-fea/1d-fem), later [shell-fem](https://github.com/samhughes-fea/shell-fem) |
| Section stiffness and mass | [anisotropic-section-model](https://github.com/samhughes-fea/anisotropic-section-model) |
| Aerodynamic loads | [bem](https://github.com/samhughes-fea/bem) |
| Blade geometry and frames | [implicit-geometry-kernel](https://github.com/samhughes-fea/implicit-geometry-kernel) |
| End-to-end design runs for one application | the orchestrator |

## Deciding whether something belongs here

Ask in order:

1. Does it need the blade's geometry, sections or elements? It belongs to the
   tool that owns them.
2. Does it compute the flow? bem.
3. Does it combine blades, hub, shaft and rotation into one system, or report how
   that system responds? Here.
