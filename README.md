# rotor-dynamics

[![tests](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/tests.yml)
[![CodeQL](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/codeql.yml)
[![docs](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/docs.yml/badge.svg?branch=main)](https://samhughes-fea.github.io/rotor-dynamics/)
[![docs audit](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/doc-audit.yml/badge.svg?branch=main)](https://github.com/samhughes-fea/rotor-dynamics/actions/workflows/doc-audit.yml)
[![release](https://img.shields.io/github/v/tag/samhughes-fea/rotor-dynamics?label=release&sort=semver)](https://github.com/samhughes-fea/rotor-dynamics/releases)
[![python](https://img.shields.io/python/required-version-toml?tomlFilePath=https://raw.githubusercontent.com/samhughes-fea/rotor-dynamics/main/pyproject.toml)](pyproject.toml)
[![licence](https://img.shields.io/github/license/samhughes-fea/rotor-dynamics?label=licence)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

Assembles a rotor. It does not compute blade modes or blade sections.

**Documentation: <https://samhughes-fea.github.io/rotor-dynamics/>** (use and
development manuals, and the API reference). What belongs here: [SCOPE.md](SCOPE.md);
rules for changing it: [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Contract

**Input**

- One or more blade modal models, as plain arrays of the kind 1d-fem already produces for a single blade: natural frequencies, mode shapes (`n_dof` by `n_modes`, one mode per column), and mass (a diagonal of generalized modal masses, or the constrained mass matrix in those degrees of freedom).
- A hub and shaft description.
- Rotor speed.
- An aerodynamic load series of the kind a BEM tool returns: sample times and nodal forces on each blade.

**Output**

- The assembled rotor frequencies, including rotation.
- The participation of each blade mode in each rotor mode.
- The modal response of the assembled rotor to those loads. Physical displacement of a blade is `mode_shapes @ q`.

Blade frequencies are data. Centrifugal stiffening and the blade eigenproblem stay in the tool that produced the modes (1d-fem or, later, shell-fem). This package does not import implicit-geometry-kernel, anisotropic-section-model, or shell-fem.

Root-fixed cantilever modes have no hub motion, so the blades do not couple through the hub or the shaft and the gyroscopic matrix is zero. For a non-rotating rotor the assembled frequencies are the blade frequencies, once per blade. The same uncoupled frequencies are returned at any rotor speed, because the speed multiplies that zero gyroscopic matrix. A blade model that already includes rotation keeps the frequencies it was given. Each rotor mode is then one supplied blade mode: `participation[i, b, j]` is 1 for that pair and 0 elsewhere.

## Install

Python 3.11 or later.

```bash
pip install -e ".[dev]"
pytest
```

## Public API

`assemble_rotor(blades, hub_shaft, rotor_speed_rad_s, loads=None)` in `rotor_dynamics`.

## Licence

MIT, see [LICENSE](LICENSE).
