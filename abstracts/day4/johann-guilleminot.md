---
title: "Stochastic modeling, efficient propagation, and sensitivity analysis of model-form and parametric uncertainties in computational models"
short_title: Model-Form & Parametric Uncertainties
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Johann Guilleminot.
affiliations:
  - id: duke
    name: Duke University
    department: Department of Mechanical Engineering and Materials Science
authors:
  - name: Johann Guilleminot
    email: johann.guilleminot@duke.edu
    affiliations:
      - duke
    orcid: 0000-0003-3738-4370
    corresponding: true
---

(guilleminot-abstract)=
# Stochastic modeling, efficient propagation, and sensitivity analysis of model-form and parametric uncertainties in computational models

In this talk, we discuss the construction of admissible and identifiable
stochastic models for quantifying parametric and model-form uncertainties in
computational science and engineering. A central goal is to develop uncertainty
models that respect mathematical and physical constraints while remaining
computationally tractable, experimentally verifiable, and suitable for
predictive simulations.

We first consider parametric uncertainties in PDE-governed systems, focusing on
infinite-dimensional random fields whose values lie in constrained spaces
described by smooth manifolds and that are defined over geometrically complex,
nonconvex domains. We present theoretical and computational approaches based on
fractional stochastic differential equations, with applications to as-built
additively manufactured structures, phase-field models, and multiscale
simulations of heterogeneous materials.

We then address model-form uncertainty in settings where multiple models are
consistent with available data but yield different predictions. Using tools from
optimization on Riemannian manifolds, we construct probabilistic measures of
model uncertainty and introduce an adaptive sample-space partitioning strategy
for efficient uncertainty propagation. This framework provides a quantitative
basis for asking: *What matters most—uncertainty in the models or in their
parameters?*

Joint work with Senou Kounouho, Ariana Quek, and Hao Zhang (Duke University, USA).
