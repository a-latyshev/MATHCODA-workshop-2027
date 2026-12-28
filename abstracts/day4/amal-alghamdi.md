---
title: "Bayesian inference of transport model in the cochlear aqueduct using CUQIpy"
short_title: Bayesian Inference with CUQIpy
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Amal M. Alghamdi.
affiliations:
  - id: kfupm
    name: King Fahd University of Petroleum and Minerals
    department: College of Computing and Mathematics
authors:
  - name: Amal M. Alghamdi
    email: amal.ghamdi@kfupm.edu.sa
    affiliations:
      - kfupm
    orcid: 0000-0003-0145-5296
    corresponding: true
bibliography:
  - amal-alghamdi.bib
---

(alghamdi-abstract)=
# Bayesian inference of transport model in the cochlear aqueduct using CUQIpy

Recent studies in mice have demonstrated that molecules injected into the
cerebrospinal fluid can reach the inner ear through the cochlear aqueduct.
Understanding the mechanisms governing this transport is of particular interest
for the delivery of therapeutic agents to the inner ear. However, the relative
contributions of advection and diffusion to this transport remain incompletely
understood.

In this talk, we present a computational framework for the Bayesian inference of
transport model parameters from time-dependent computed tomography (CT) imaging
data of tracer transport in the mouse inner ear {cite:p}`alghamdi2026cochlear`.
We model the transport using an advection–diffusion partial differential
equation and formulate a Bayesian inverse problem to infer the advective
velocity and spatially varying diffusivity while quantifying the associated
uncertainties.

A particular focus of this talk is on the computational aspects of the inverse
problem, including the parameterization of the unknowns, the specification of
prior distributions, the hierarchical modeling of measurement noise to enable
inference of the noise level alongside the transport parameters, and the
numerical approximation of the posterior distribution. We also discuss how
different modeling assumptions affect the inference and the interpretation of
the results.

The computational framework is implemented using CUQIpy (Computational
Uncertainty Quantification for Inverse Problems in Python), an open-source
software package for Bayesian inverse problems. We demonstrate how CUQIpy
facilitates the integration of PDE-based forward models into a Bayesian
inference framework and provides flexibility in exploring different modeling and
computational choices.

Joint work with Peter A. R. Bork (University of Copenhagen, Denmark), Barbara K. Mathiesen (Nykøbing F. Hospital, Denmark), and Jakob S. Jørgensen (Technical University of Denmark, Denmark).

---

```{bibliography}
:filter: docname in docnames
```
