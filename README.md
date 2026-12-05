# Finite Difference Modeling of Diffusion and Ambipolar Diffusion

Numerical solvers, analytical notes, and visualization scripts for **diffusion** and **ambipolar diffusion** in plasmas using **finite difference methods**.

## Overview

In a plasma, unequal electron and ion mobility or diffusion coefficients ($D_e \neq D_i$, $\mu_e \neq \mu_i$) initially drive different particle fluxes. Charge separation sets up a self-consistent ambipolar electric field that slows the faster species and accelerates the slower species so that both diffuse at a common effective rate—**ambipolar diffusion**.

This repository implements finite difference schemes to study:
- **Standard Diffusion:** 1D Fickian and collisional diffusion of neutral or single-species profiles.
- **Drift–Diffusion & Ambipolar Coupling:** Coupled electron and ion continuity equations with self-consistent electrostatic fields ($\mathbf{E} = -\nabla \phi$).

## Governing Equations

### 1. Continuity and Particle Flux

For species $\alpha \in \{e, i\}$, the 1D continuity equation is:

$$\frac{\partial n_\alpha}{\partial t} + \frac{\partial \Gamma_\alpha}{\partial x} = S_\alpha - L_\alpha$$

with drift–diffusion flux:

$$\Gamma_\alpha = -D_\alpha \frac{\partial n_\alpha}{\partial x} + \mu_\alpha n_\alpha E$$

### 2. Ambipolar Condition

Setting equal electron and ion fluxes ($\Gamma_e \approx \Gamma_i = \Gamma_a$) under quasi-neutrality ($n_e \approx n_i = n$) yields the ambipolar diffusion coefficient $D_a$:

$$D_a = \frac{\mu_i D_e + \mu_e D_i}{\mu_i + \mu_e}$$

For isothermal electrons and ions with Einstein relations ($\mu_\alpha / D_\alpha = q_\alpha / k_B T_\alpha$), this reduces to:

$$D_a = \frac{D_i T_e + D_e T_i}{T_e + T_i}$$

## Planned / Included Features

* Finite difference discretization (forward/backward/central differences)
* Density profile evolution $n(x, t)$ and self-consistent potential / electric field tracking
* Comparison between uncoupled diffusion and ambipolar diffusion regimes
* Grid-convergence and stability checks ($\Delta t$, $\Delta x$)
