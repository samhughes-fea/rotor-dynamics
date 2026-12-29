# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- CI: the API check moves to guidelines b823667, so a corrected type hint no longer counts as a break (#PRNUM).
- The public API is checked by the suite's shared script (guidelines decision G-0031): `tests/golden/public-api.json` records every public name in full, and a pull request that removes or changes one needs the `breaking` label. The repository's own snapshot script and test are gone (#24).
- CI: moves the shared test workflow to guidelines 2df95cc (decision G-0030, samhughes-fea/repository-guidelines#78), which carries the geometry kernel's CI speed-ups: one maths thread per pytest worker, better balanced workers, Python 3.11 before a merge and the other versions nightly, coverage on full runs only. (#21)
- Shared workflows re-pinned to guidelines 795bd94: the bug-log check also takes a bug log split into a folder of area pages (#19).

### Added

- The R and V manuals: R0 notation and bibliography, R1 rotor assembly in blade modal
  coordinates (with its assumptions and limits: no Coriolis coupling, no hub or shaft
  degrees of freedom), R2 the average-acceleration modal response, with V1 and V2 and
  two tests: projection on mass-matrix modes and the step response against the
  discrete and exact closed forms (#10).

## [0.1.0] - 2026-12-05

### Added

- `tests/test_import_boundary.py`: the package imports no other tool and nothing but NumPy and the standard library, and its modules import down-only layers (#14).
- A public-API snapshot: `tests/golden/api.json` holds every public name and signature, `tests/test_api_snapshot.py` fails when one is removed or changed without a deprecation, and `python scripts/snapshots.py --update` rewrites it after a deliberate change (#14).
- A typing table in D1 (the whole package at mypy level 3); `disallow_incomplete_defs` is now set, as level 3 asks (#14).
- The D manual has a bug log, D6, as the shared standard asks (#11).
- `assemble_rotor`: a rotor from blade modal models, a hub and shaft and the rotor
  speed, with the assembled frequencies, blade-mode participation and the modal
  response to an aerodynamic load series (#3).
- The U and D manual, published to GitHub Pages (#4).
- The MIT licence, named in the PEP 639 form (#5).
- The shared development standard: rotor-dynamics is a tool in layer 7 of the
  suite. Synced workflows (PR title and authorship, labels, the shared tests, CodeQL,
  release), issue forms, Dependabot, community files and the shared `AGENTS.md`
  block; the documentation audit (manifest 2027-q2); `SCOPE.md`, `CONTRIBUTING.md`,
  `RELEASING.md`, `CITATION.cff`, this changelog and README badges; ruff and mypy
  settings, a `dev` extra, docstring coverage, doctests and a link check (#6).

### Changed

- Shared standard re-pinned: AGENTS rule 14 (log a bug when you find it) and the `conventional / bug-log` check; this repository's own rules now number from 15 (#12).
- `__version__` in `rotor_dynamics` is the one home of the version;
  `pyproject.toml` reads it. The `test` extra is now `dev` (#6).
- Public text names no private repository (#6).

### Documentation

- `ARCHITECTURE.md` at the root draws the modules, the data flow from blade modes to the assembled rotor and the import rules, as the guidelines' architecture standard asks; D2 includes it. U3 says what is public and holds the "Currently deprecated" table (none at present). The docs build renders Mermaid diagrams (`sphinxcontrib-mermaid` in the docs extra) (#15).
