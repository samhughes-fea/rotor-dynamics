# R0 · Notation, abbreviations and bibliography

This document fixes the symbols, units and conventions used by every R document,
expands the abbreviations of all four manuals, and holds the bibliography. A symbol
defined here keeps its meaning everywhere; a document that needs a new symbol adds it
here in the same change.

## Conventions

1. **Units.** SI: metres, kilograms, seconds. Frequencies are given in hertz to and
   from every public function; equations use circular frequency in rad/s.
2. **Vectors and matrices.** Bold lower case for column vectors ($\mathbf q$), bold
   upper case for matrices ($\mathbf M$). A superscript T is the transpose.
3. **Indices.** $b = 1, \dots, B$ numbers the blades, $j$ a blade's modes, $i$ the
   assembled rotor modes and $n$ the time samples. Arrays in the code count from 0.
4. **Equations and figures** are numbered within their document and carry its key:
   (R2.4), Figure R2.1.
5. **Citations** are author and year, for example {cite:t}`newmark1959`; the entries
   are listed at the end of this document.

## Symbols

| Symbol | Meaning | Unit | Defined in |
|---|---|---|---|
| $B$ | Number of blades | – | [R1](R1_rotor_assembly.md) |
| $\mathbf u_b$ | Nodal degrees of freedom of blade $b$, in its mode shapes' order | m, rad | R1 |
| $\boldsymbol\Phi_b$, $\boldsymbol\phi_{bj}$ | Mode-shape matrix of blade $b$ (one mode per column) and its column $j$ | – | (R1.1) |
| $\mathbf q_b$, $q_{bj}$ | Modal coordinates of blade $b$ | – | (R1.1) |
| $\mathbf M_b$ | Mass matrix of blade $b$ in the degrees of freedom of $\boldsymbol\Phi_b$ | kg | R1 |
| $m_{bj}$ | Generalised modal mass $\boldsymbol\phi_{bj}^\mathsf T \mathbf M_b \boldsymbol\phi_{bj}$ | kg | (R1.3) |
| $f_{bj}$, $\omega_{bj}$ | Natural frequency of blade $b$ mode $j$, in Hz and in rad/s | Hz, rad/s | (R1.4) |
| $k_{bj}$ | Modal stiffness $m_{bj}\,\omega_{bj}^2$ | N/m | (R1.4) |
| $\Omega$ | Rotor speed | rad/s | R1 |
| $\mathbf G$ | Gyroscopic (Coriolis) matrix in modal coordinates | kg | (R1.2) |
| $\lambda$ | Eigenvalue of the rotor equations | 1/s | (R1.5) |
| $\Pi_{ibj}$ | Participation of blade $b$ mode $j$ in rotor mode $i$ | – | (R1.7) |
| $\mathbf f_b(t)$ | Nodal aerodynamic forces on blade $b$ | N | [R2](R2_modal_response.md) |
| $Q_{bj}(t)$ | Modal force $\boldsymbol\phi_{bj}^\mathsf T \mathbf f_b$ | N | (R2.1) |
| $t_n$, $\Delta t$ | Sample time and step | s | R2 |
| $\beta, \gamma$ | Newmark parameters | – | (R2.3) |
| $\theta$ | Phase advanced per step by the discrete free vibration | rad | (R2.9) |

## Abbreviations

| Abbreviation | Meaning |
|---|---|
| BEM | Blade-element momentum |
| DOF | Degree of freedom |
| U, R, V, D | The use, reference, validation and development manuals |

## Bibliography

```{bibliography}
:all:
```
