# R1 · Rotor assembly in blade modal coordinates

## 1. Problem

Given the modes of each blade, a hub and shaft and the rotor speed, write the rotor's
equations of motion in the blades' modal coordinates, find the assembled rotor's
undamped frequencies, and say which blade mode each rotor mode is made of.

## 2. Definitions and assumptions

1. Each blade $b$ is described by $n_b$ modes: mode shapes $\boldsymbol\Phi_b$
   ($n_\mathrm{dof} \times n_b$), natural frequencies $f_{bj} > 0$ and either the
   generalised masses $m_{bj}$ or the mass matrix $\mathbf M_b$ in the same DOFs.
2. **The modes are mass-orthogonal**: $\boldsymbol\phi_{bj}^\mathsf T \mathbf M_b
   \boldsymbol\phi_{bk} = 0$ for $j \ne k$. Only the diagonal is used.
3. **The modes are root-fixed** (cantilever): the blade root does not move, so a blade
   mode moves neither the hub nor the shaft.
4. The supplied frequencies already contain any effect of rotation the producing tool
   modelled (centrifugal stiffening). They are data here.
5. **The gyroscopic matrix is zero**, $\mathbf G = \mathbf 0$ ([Limits](#6-limits)).
6. No damping.

## 3. Derivation

Write the motion of blade $b$ in its modes,

\begin{equation*}
\mathbf u_b(t) = \boldsymbol\Phi_b\, \mathbf q_b(t) .
\tag{R1.1}
\end{equation*}

The linearised equations of a blade in the rotating frame are
$\mathbf M_b \ddot{\mathbf u}_b + \Omega \mathbf G_b \dot{\mathbf u}_b + \mathbf K_b \mathbf u_b = \mathbf f_b$
{cite:p}`genta2005`. Substitute (R1.1) and premultiply by $\boldsymbol\Phi_b^\mathsf T$:

\begin{equation*}
\boldsymbol\Phi_b^\mathsf T \mathbf M_b \boldsymbol\Phi_b\, \ddot{\mathbf q}_b
+ \Omega\, \boldsymbol\Phi_b^\mathsf T \mathbf G_b \boldsymbol\Phi_b\, \dot{\mathbf q}_b
+ \boldsymbol\Phi_b^\mathsf T \mathbf K_b \boldsymbol\Phi_b\, \mathbf q_b
= \boldsymbol\Phi_b^\mathsf T \mathbf f_b .
\tag{R1.2}
\end{equation*}

By assumption 2 the modal mass matrix is diagonal, with entries

\begin{equation*}
m_{bj} = \boldsymbol\phi_{bj}^\mathsf T \mathbf M_b \boldsymbol\phi_{bj} ,
\tag{R1.3}
\end{equation*}

and, because each $\boldsymbol\phi_{bj}$ solves the blade eigenproblem at $\omega_{bj}$,
the modal stiffness matrix is diagonal too, with

\begin{equation*}
k_{bj} = m_{bj}\, \omega_{bj}^2, \qquad \omega_{bj} = 2\pi f_{bj} .
\tag{R1.4}
\end{equation*}

The rotor's coordinates are the blades' coordinates stacked,
$\mathbf q = (\mathbf q_1; \dots; \mathbf q_B)$. A hub or shaft term would couple two
blades only through motion of the root; by assumption 3 there is none, so the stacked
mass and stiffness matrices are block diagonal and, by (R1.3) and (R1.4), diagonal. The
free motion $\mathbf q = \hat{\mathbf q}\, e^{\lambda t}$ then gives, for each coordinate
on its own,

\begin{equation*}
m_{bj} \lambda^2 + \Omega\, g_{bj} \lambda + k_{bj} = 0 ,
\tag{R1.5}
\end{equation*}

where $g_{bj}$ is the diagonal of the modal gyroscopic matrix. A gyroscopic matrix is
skew-symmetric, so its diagonal is zero, and by assumption 5 its off-diagonal is zero
as well. With $g_{bj} = 0$, (R1.5) has the roots $\lambda = \pm \mathrm i\, \omega_{bj}$:
the rotor frequencies are the blade frequencies,

\begin{equation*}
\omega_i \in \{\omega_{bj}\}, \qquad \text{at every } \Omega ,
\tag{R1.6}
\end{equation*}

each blade's frequencies once per blade. Each eigenvector of the diagonal system is a
unit vector, so rotor mode $i$ is exactly one blade mode $(b, j)$:

\begin{equation*}
\Pi_{ibj} = \begin{cases} 1 & \text{if rotor mode } i \text{ is blade } b \text{ mode } j, \\ 0 & \text{otherwise.} \end{cases}
\tag{R1.7}
\end{equation*}

A limiting case checks (R1.6): $B$ identical non-rotating cantilevers give each blade
frequency $B$ times.

## 4. Algorithm

| Step | Operation |
|---|---|
| Validate | shapes 2-D; frequencies finite and positive, one per mode; mass of shape $(n_b)$ or $(n_\mathrm{dof}, n_\mathrm{dof})$ and symmetric; (R1.3) positive; azimuths, when given, one per blade |
| Modal mass | (R1.3), or the supplied $m_{bj}$ |
| Frequencies | (R1.4) and (R1.5) with $g = 0$ |
| Order | sort ascending with a stable sort, so equal frequencies keep blade order |
| Participation | (R1.7), rows permuted with the frequencies; padded with zeros to the largest mode count |

## 5. Implementation

{py:func}`~rotor_dynamics.assemble_rotor` runs the steps and returns a
{py:class}`~rotor_dynamics.RotorResult`; {py:class}`~rotor_dynamics.BladeModalModel` and
{py:class}`~rotor_dynamics.HubShaft` validate the inputs. The private
`generalized_modal_mass` evaluates (R1.3).

## 6. Limits

- **No Coriolis coupling.** Assumption 5 drops $\mathbf G$. Its diagonal is zero in any
  case, but in a rotating blade Coriolis forces couple flapwise and edgewise modes in
  proportion to $\Omega$ and split their frequencies {cite:p}`genta2005`. That coupling is
  not modelled: the returned frequencies do not depend on $\Omega$, which is recorded
  but does not enter.
- **No hub or shaft degrees of freedom.** By assumption 3 the hub mass, hub inertia,
  shaft stiffness and azimuths are validated and do not enter the result. Rotor modes
  in which the hub moves (drivetrain torsion, whirl) are not found.
- **No rotational effects beyond the inputs.** Centrifugal stiffening is whatever the
  producing tool put in the frequencies.
- Off-diagonal modal masses are ignored, not checked; shapes that are not
  mass-orthogonal give wrong results without an error.

## 7. Verification

Identical cantilevers, unequal mode counts and the participation:
[V1](../v/V1_rotor_assembly.md).

## 8. References

The modal reduction (R1.2) and the structure of the gyroscopic matrix are standard;
{cite:t}`genta2005`, chapters 3 and 4.
