# R2 · Modal response by the average-acceleration method

## 1. Problem

Given nodal aerodynamic forces on each blade at a series of times, find the modal
coordinates of each blade at those times.

## 2. Definitions and assumptions

1. The assembly of [R1](R1_rotor_assembly.md), with its assumptions: diagonal modal
   mass and stiffness, no gyroscopic term, no damping.
2. The forces $\mathbf f_b(t_n)$ are given at strictly increasing times $t_n$, in the
   DOF order of $\boldsymbol\Phi_b$. Every blade has the same number of DOFs and modes.
3. The rotor starts at rest: $\mathbf q(t_0) = \mathbf 0$, $\dot{\mathbf q}(t_0) = \mathbf 0$.

## 3. Derivation

Project the forces on each mode, the right-hand side of (R1.2):

\begin{equation*}
Q_{bj}(t_n) = \boldsymbol\phi_{bj}^\mathsf T \mathbf f_b(t_n) .
\tag{R2.1}
\end{equation*}

By [R1](R1_rotor_assembly.md) every modal coordinate obeys its own undamped equation,
dropping the indices $b, j$,

\begin{equation*}
m \ddot q + k q = Q(t) .
\tag{R2.2}
\end{equation*}

Newmark's method {cite:p}`newmark1959` advances displacement and velocity over a step
$\Delta t = t_{n+1} - t_n$ with

\begin{equation*}
q_{n+1} = q_n + \Delta t\, \dot q_n + \Delta t^2 \bigl[(\tfrac12 - \beta)\, \ddot q_n + \beta\, \ddot q_{n+1}\bigr],
\qquad
\dot q_{n+1} = \dot q_n + \Delta t \bigl[(1 - \gamma)\, \ddot q_n + \gamma\, \ddot q_{n+1}\bigr],
\tag{R2.3}
\end{equation*}

and the code takes the average-acceleration member, $\beta = \tfrac14$, $\gamma = \tfrac12$.
Solve the first of (R2.3) for $\ddot q_{n+1}$,

\begin{equation*}
\ddot q_{n+1} = \frac{q_{n+1} - q_n}{\beta \Delta t^2} - \frac{\dot q_n}{\beta \Delta t} - \Bigl(\frac{1}{2\beta} - 1\Bigr) \ddot q_n ,
\tag{R2.4}
\end{equation*}

and substitute it in (R2.2) at $t_{n+1}$ to get one linear equation for $q_{n+1}$,

\begin{equation*}
\Bigl(\frac{m}{\beta \Delta t^2} + k\Bigr) q_{n+1}
= Q_{n+1} + m \Bigl[\frac{q_n}{\beta \Delta t^2} + \frac{\dot q_n}{\beta \Delta t} + \Bigl(\frac{1}{2\beta} - 1\Bigr) \ddot q_n\Bigr] .
\tag{R2.5}
\end{equation*}

The step closes with (R2.4) for $\ddot q_{n+1}$ and the second of (R2.3) for
$\dot q_{n+1}$. The start follows from assumption 3 and (R2.2),

\begin{equation*}
q_0 = 0, \qquad \dot q_0 = 0, \qquad \ddot q_0 = Q_0 / m ,
\tag{R2.6}
\end{equation*}

so a load that is non-zero at $t_0$ is a step applied to a rotor at rest. With a single
sample there is no step to take, and the code returns the static answer $q_0 = Q_0 / k$
instead of (R2.6).

**Accuracy and stability.** With $\beta = \tfrac14$, $\gamma = \tfrac12$, (R2.3) is the
trapezoidal rule applied to $(q, \dot q)$ {cite:p}`hughes2000`. For the free problem,
write $x = \omega \Delta t$ with $\omega^2 = k/m$. In the variables
$(q, \dot q / \omega)$ one step is the Cayley transform of a rotation generator,

\begin{equation*}
\begin{pmatrix} q \\ \dot q/\omega \end{pmatrix}_{n+1}
= \begin{pmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{pmatrix}
\begin{pmatrix} q \\ \dot q/\omega \end{pmatrix}_{n},
\qquad
\theta = 2 \arctan\frac{x}{2} ,
\tag{R2.7}
\end{equation*}

an exact rotation: the amplitude is kept for every $\Delta t$ (unconditional stability,
no numerical damping) and only the phase is wrong. The discrete frequency
$\theta/\Delta t$ is low, a period elongation of

\begin{equation*}
\frac{\omega - \theta/\Delta t}{\omega} = \frac{x^2}{12} - \frac{x^4}{80} + O(x^6) .
\tag{R2.8}
\end{equation*}

A limiting case follows from (R2.7). A constant load $Q$ from rest is free vibration
about $Q/k$ starting at $q - Q/k = -Q/k$, $\dot q = 0$, so the discrete solution is
exactly

\begin{equation*}
q_n = \frac{Q}{k} \bigl(1 - \cos n\theta\bigr),
\tag{R2.9}
\end{equation*}

against the exact $\frac{Q}{k}(1 - \cos \omega t_n)$; the two differ by at most
$\frac{Q}{k}\,(\omega - \theta/\Delta t)\, t_n$.

The physical displacement of blade $b$ at $t_n$ is $\boldsymbol\Phi_b \mathbf q_b(t_n)$, (R1.1).

## 4. Algorithm

| Step | Operation |
|---|---|
| Validate | equal DOF and mode counts on every blade; loads of shape $(n_t, B, n_\mathrm{dof})$ |
| Project | (R2.1) for every sample, blade and mode |
| One sample | $q_0 = Q_0/k$ |
| Several samples | (R2.6), then (R2.5), (R2.4) and (R2.3) per step, each modal coordinate independently; $\Delta t$ may vary from step to step |

## 5. Implementation

{py:func}`~rotor_dynamics.assemble_rotor` with `loads` set to an
{py:class}`~rotor_dynamics.AerodynamicLoadSeries`; the private `_modal_response` does
(R2.1) and `_newmark_modal` (R2.4)–(R2.6). The result is
{py:attr}`RotorResult.modal_response <rotor_dynamics.RotorResult.modal_response>`.

## 6. Limits

- **Undamped.** With no structural or aerodynamic damping and (R2.7) keeping the
  amplitude, a transient started by (R2.6) rings for the whole series. A steady load
  applied from rest oscillates about its static answer between $0$ and $2Q/k$ and never
  settles. Ramp the load in, or read the mean, until damping is added.
- **Phase error.** By (R2.8) use $\omega \Delta t \lesssim 0.3$ for 1 % accuracy in the
  period of the highest mode that matters.
- **Truncation.** Only the supplied modes respond; a load that excites a mode left out
  is lost.
- No gyroscopic, centrifugal or aeroelastic feedback: the forces are given, not
  computed from the motion.

## 7. Verification

Static answer, projection on mass-matrix modes, the first step by hand, the step
response (R2.9) and the period elongation (R2.8): [V2](../v/V2_modal_response.md).

## 8. References

{cite:t}`newmark1959` for the method; {cite:t}`hughes2000`, chapter 9, for its accuracy
and stability.
