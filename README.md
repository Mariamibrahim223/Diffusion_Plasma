# Finite Difference Modeling of Diffusion and Ambipolar Diffusion

Numerical solvers, analytical notes, and visualization scripts for **diffusion** and **ambipolar diffusion** in plasmas using **finite difference methods**.

## Overview

In a plasma, unequal electron and ion mobility or diffusion coefficients ($D_e \neq D_i$, $\mu_e \neq \mu_i$) initially drive different particle fluxes. Charge separation sets up a self-consistent ambipolar electric field that slows the faster species and accelerates the slower species so that both diffuse at a common effective rate—**ambipolar diffusion**.

This repository implements finite difference schemes to study:
- **Standard Diffusion:** 1D Fickian and collisional diffusion of neutral or single-species profiles.
- **Drift–Diffusion & Ambipolar Coupling:** Coupled electron and ion continuity equations with self-consistent electrostatic fields ($\mathbf{E} = -\nabla \phi$).
