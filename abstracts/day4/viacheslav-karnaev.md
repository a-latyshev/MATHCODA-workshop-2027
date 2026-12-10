---
title: "Shape Optimization under Uncertainty in Thermoelasticity"
short_title: Thermoelastic Shape Optimization
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Viacheslav Karnaev.
affiliations:
  - id: unibas
    name: University of Basel
    department: Department of Mathematics and Computer Science
authors:
  - name: Viacheslav Karnaev
    email: viacheslav.karnaev@unibas.ch
    affiliations:
      - unibas
    corresponding: true
bibliography:
  - viacheslav-karnaev.bib
---

(karnaev-abstract)=
# Shape Optimization under Uncertainty in Thermoelasticity

We consider shape optimization of a thermoelastic body under uncertainty in the
external temperature. We study a linear model and a nonlinear model with
temperature-dependent material parameters. In both models, the uncertainty
enters the heat equation through a Robin boundary condition. We derive the shape
derivative of a generic functional {cite:p}`DHK2026`.

For the linear model, we minimize the expected compliance subject to a volume
constraint. The expected objective and its shape derivative are determined by
the first two moments of the random input {cite:p}`DGHK2025`. Then we compute
them using a low-rank approximation of the covariance of the external
temperature.

For the nonlinear model, we minimize the volume subject to a constraint on the
expected $L^2$-norm of the von Mises stress. We parametrize the random input by
a truncated Karhunen–Loève expansion and express the expected functional and its
shape derivative as integrals over a finite-dimensional parameter domain. Then
we approximate them by quasi-Monte Carlo and sparse-grid quadrature.

Joint work with Helmut Harbrecht (University of Basel, Switzerland), Marc Dambrine and Giulio Gargantini (University of Pau and the Adour Region, France).

---

```{bibliography}
:filter: docname in docnames
```
