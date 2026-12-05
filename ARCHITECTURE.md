# Architecture

How rotor-dynamics is put together: what each module does, how blade modes, a hub
and shaft and a load series become an assembled rotor, and the rules that keep its
imports pointing down. Scope (what belongs here at all) is in
[SCOPE.md](https://github.com/samhughes-fea/rotor-dynamics/blob/main/SCOPE.md); the
reasons behind the big choices are in [docs/decisions/](docs/decisions/README.md).

## Data flow

```mermaid
flowchart LR
    B[BladeModalModel<br/>frequencies, mode shapes, modal mass] --> A[assemble_rotor]
    H[HubShaft<br/>hub mass and inertia, shaft stiffness, azimuths] --> A
    W[rotor speed] --> A
    L[AerodynamicLoadSeries<br/>time, loads] -. optional .-> A
    A --> R[RotorResult<br/>frequencies, participation, modal response]
```

1. **Inputs.** Each blade arrives as the plain arrays a single-blade modal analysis
   produces (`BladeModalModel`), with the hub and shaft (`HubShaft`), the rotor
   speed and, optionally, a load series from a blade-element momentum tool
   (`AerodynamicLoadSeries`). rotor-dynamics forms no blade stiffness and solves no
   blade eigenproblem.
2. **Assemble.** `assemble_rotor` makes each supplied blade mode one rotor degree of
   freedom and builds the modal mass, stiffness and gyroscopic matrices. Root-fixed
   blade modes do not move the hub, so today the blades do not couple and the
   gyroscopic matrix is zero.
3. **Solve.** It returns the assembled frequencies and the participation of each
   blade mode in each rotor mode and, when loads are given, integrates the modal
   response in time (Newmark).
4. **Report.** `RotorResult` holds the results; each step is timed on the shared
   stage logger.

## Modules

| Module | Role | Depends on |
|--------|------|------------|
| `stage_log` | Wall-clock stage reports on one shared logger. | standard library |
| `assemble` | The input records, `assemble_rotor`, participation and the modal response. | `stage_log`, NumPy |

The package's `__init__.py` re-exports every public name (its `__all__`); import from
`rotor_dynamics`, not from a module.

## Layering rules

- Inside the package, `assemble` imports `stage_log`; `stage_log` imports nothing of
  rotor-dynamics.
- `src/` needs NumPy and the standard library only. Across the suite it imports no
  tool: blade modes and loads come in as plain arrays, so the structural and
  aerodynamic tools stay below it without being imported. `tests/test_import_boundary.py`
  checks this and the inner layers, `stage_log` (0) < `assemble` (1).
- Blade modes are an input, never computed here; the blade eigenproblem belongs to
  the structural tools named in the scope.

## Where to look

| To change | Start in |
|-----------|----------|
| What a blade, hub or load series must hold | `assemble.py`, the input records' `__post_init__` checks |
| The rotor matrices and frequencies | `assemble.py`, `assemble_rotor` |
| Blade-mode participation | `assemble.py`, `_blade_mode_participation` |
| The time response | `assemble.py`, `_modal_response` and `_newmark_modal` |
| Stage timing | `stage_log.py` |
