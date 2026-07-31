# Coefficient recovery in elliptic PDEs: linear vs nonlinear finite element methods

**Grade**: 66.25

## Problem Statement
Recover $\mu$ from known $u$:

$$
-\nabla\cdot(\mu\nabla u)=f \quad \text{in } \Omega, \qquad u=0 \quad \text{on } \partial\Omega.
$$

Let $\mu_0=\mu-1$, $\mu_0|_{\partial\Omega}=0$. The weak form is:

$$
(\mu_0\nabla u,\nabla v)_\Omega = (f,v)_\Omega - (\nabla u,\nabla v)_\Omega, \quad \forall v \in H_0^1(\Omega).
$$

Equivalent transport form:

$$
(\beta\cdot\nabla\mu_0 + \sigma\mu_0,\; v)_\Omega = (f_0,\; v)_\Omega,
$$

where $\beta=-\nabla u$, $\sigma=-\Delta u$, and $f_0 = f + \Delta u$.


### 1. Galerkin Method
Find $\mu_{0h} \in V_h \subset H_0^1$:

$$
(\mu_{0h}\nabla u,\nabla v_h)_\Omega = (f_0,v_h)_\Omega, \quad \forall v_h \in V_h.
$$

**Convergence**: $O(h)$.


### 2. SUPG Stabilization
Add streamline diffusion to the test function:

$$
(\mathcal{L}\mu_{0h},\; v_h + \tau\beta\cdot\nabla v_h)_\Omega = (f_0,\; v_h + \tau\beta\cdot\nabla v_h)_\Omega,
$$

where $\mathcal{L}\mu = \beta\cdot\nabla\mu + \sigma\mu$ and $\tau = h/(2|\beta|+\varepsilon$.


### 3. Augmented Lagrangian (AL)
Introduce multiplier $z_h$. Stationary point $(\mu_{0h},z_h)\in V_h\times W_h$ satisfies:

$$
L(\mu_{0h}, z_h) = \frac{1}{2}\epsilon(\mu_{0h}) + a(\mu_{0h}, z_h) - (f_0, z_h)_\Omega - \frac{h}{2}\|\nabla z_h\|_\Omega^2,
$$

where the least-squares residual is

$$
\epsilon(\mu) = h \|\nabla\cdot(\mu\nabla u) + f_0\|_\Omega^2.
$$

**Convergence**: $O(h^2)$ in our implementation.


### 4. Nonlinear Adjoint Method
Given an approximate measurement $q \approx u$, define $u_h(\mu_h)$ by

$$
(\mu_h \nabla u_h, \nabla v_h)_\Omega = (f, v_h)_\Omega, \quad \forall v_h \in V_h.
$$

The parameter $\mu_h$ is found by minimizing

$$
J(\mu_h) = \frac{1}{2} \| q - u_h(\mu_h) \|_\Omega^2.
$$

#### Euler–Lagrange System

Define the Lagrangian functional:

$$
L(\mu_h, u_h, z_h) = \frac{1}{2} \| q - u_h \|_\Omega^2 + (\mu_h \nabla u_h, \nabla z_h)_\Omega - (f, z_h)_\Omega.
$$

Update via steepest descent: $\mu^{n+1} = \mu^n - s(\nabla u^n\cdot\nabla z^n)$.

**Convergence**: $\|\mu-\mu_h\|_\Omega \le C(h^{k+1} + h^{-1}\varepsilon)$ (smooth case). For discontinuous $\mu$: $O(h^{1/2})$.

## Contributions & Originality

1. **Refined stability condition for Galerkin method**: Proved that $|\Delta u|>0$ suffices for coercivity, refining the classical Richter assumption $\max(\{|\nabla u|,|\Delta u|\}) \ge c_0$.

2. **Systematic comparison of linear methods**: AL converges in oscillating cases where SUPG diverges.

3. **Nonlinear for discontinuous μ**: Linear methods diverge on piecewise constant `μ`; nonlinear achieves $O(h^\frac12)$.

4. **Negative result**: AL solution is a local minimum of the nonlinear functional — hybrid (AL + nonlinear) does not improve accuracy.
