# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The R and V manuals: R0 notation and bibliography, R1 rotor assembly in blade modal
  coordinates (with its assumptions and limits: no Coriolis coupling, no hub or shaft
  degrees of freedom), R2 the average-acceleration modal response, with V1 and V2 and
  two tests: projection on mass-matrix modes and the step response against the
  discrete and exact closed forms (#10).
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
