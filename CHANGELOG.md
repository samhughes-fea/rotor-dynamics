# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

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
