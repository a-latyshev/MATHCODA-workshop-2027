---
title: "Risk-averse estimates of effective material behavior through convex duality"
short_title: Risk-averse effective material behavior
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Jérémy Bleyer.
affiliations:
  - id: navier
    name: École Nationale des Ponts et Chaussées, IP Paris
    department: Laboratoire Navier
authors:
  - name: Jérémy Bleyer
    email: jeremy.bleyer@enpc.fr
    affiliations:
      - navier
    orcid: 0000-0001-8212-9921
    corresponding: true
bibliography:
  - jeremy-bleyer.bib
---

(bleyer-abstract)=
# Risk-averse estimates of effective material behavior through convex duality

In this work, we develop a theoretical formulation for describing uncertain
material behaviors, using the framework of Generalized Standard Materials
{cite:p}`halphen1975`. In this framework, a material model is entirely
characterized by two convex potentials, a free energy $\psi$ and a dissipation
pseudo-potential $\phi$, from which the constitutive response follows by a
minimization principle. When the material parameters are random, one is
therefore faced with a random family of convex potentials, and our goal is to
replace this family by a single deterministic pair of potentials, representing
the material at a prescribed level of confidence while ensuring thermodynamic
consistency. We formulate this question using the mathematical framework of
stochastic programming.

We first show how average behaviors can be computed using the expected values
$\mathbb{E}[\psi]$ and $\mathbb{E}[\phi]$ of both potentials. We then introduce
the concept of a risk-averse effective behavior, which provides both an
optimistic and a pessimistic estimate of the uncertain material behavior. To
this end, we utilize the Conditional Value-at-Risk {cite:p}`rockafellar2000`, a
widely used risk measure in mathematical finance, whose variational
characterization guarantees that convexity, and hence thermodynamic
admissibility, is preserved. We show that the pessimistic estimate cannot be
obtained from the usual Legendre transform, which degenerates for positively
homogeneous potentials, and that the correct construction relies instead on the
polar transform of convex functions {cite:p}`rockafellar1970,artstein2011`:

$$
\mathrm{d}\mathcal{R}_\beta(f) = \big(\mathcal{R}_\beta(f^\circ)\big)^\circ,
\qquad
f^\circ(y) = \inf\{\mu \geq 0 \;:\; \mu f^*(y/\mu) \leq 1\}.
$$

We also demonstrate how these concepts can be extended to variational problems at the structure scale {cite:p}`bleyer2025`, and how they can be generalized to constitutive models which do not derive from convex potentials.

---

```{bibliography}
:filter: docname in docnames
```
