---
title: "Probabilistic modelling and learning of nonlinear mechanical behavior"
short_title: Probabilistic Nonlinear Mechanics
description: Keynote abstract and presentation overview for MATHCODA Workshop 2027 by Bojana Rosić.
affiliations:
  - id: tuwien
    name: TU Wien
    department: Digital Engineering, Faculty of Mechanical and Industrial Engineering
authors:
  - name: Bojana Rosić
    email: bojana.rosic@tuwien.ac.at
    affiliations:
      - tuwien
    orcid: 0000-0002-1867-2353
    corresponding: true
bibliography:
  - bojana-rosic.bib
---

(rosic-abstract)=
# Probabilistic modelling and learning of nonlinear mechanical behavior

Nonlinear mechanical behaviour of materials is subject to epistemic
uncertainties arising from incomplete knowledge of the constitutive laws
governing stress–strain relationships, material symmetry, relationships between
constitutive parameters, and the evolution of internal variables. Their
probabilistic modelling presents several fundamental challenges. Material
symmetry, particularly when describing anisotropic and heterogeneous material
behaviour, requires probability distributions that respect the underlying
manifold structure, often in high-dimensional spaces. Furthermore, modelling
dependencies between constitutive parameters and the evolution of internal
variables calls for physically interpretable and mathematically consistent
probabilistic representations. Propagating these uncertainties through
stochastic variational inequalities is also both mathematically and
computationally challenging, particularly when the resulting material states
exhibit multimodal probability distributions.

In this talk, these challenges will be addressed within a unified framework
using Bayesian probability theory. First, the modelling of constitutive
behaviour will be discussed using manifold-based stochastic tensor-valued random
variables and random fields, providing a probabilistic description of material
symmetry, constitutive parameters, and internal variables
{cite:p}`shivanand2026stochastic`. Second, uncertainty propagation through
stochastic variational inequalities will be considered using both model-free
approaches and model-based methods, with special attention to surrogate
modelling in the form of neural networks
{cite:p}`schuttert2026constitutive,vandeweg2024long`. Finally, the
identification of unknown constitutive relationships from experimental data will
be addressed within a Bayesian framework, using an approximate sparse Bayes rule
to construct and update probabilistic constitutive models
{cite:p}`vandijk2024sampling`.

---

```{bibliography}
:filter: docname in docnames
```
