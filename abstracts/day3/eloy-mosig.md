---
title: "How Fast Do Wide Networks Become Gaussian? Quantitative Limits of Tensor Programs from Initialization to Training"
short_title: Quantitative Limits of Tensor Programs
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Eloy Mosig García.
affiliations:
  - id: unipi
    name: University of Pisa
    department: Department of Mathematics
authors:
  - name: Eloy Mosig García
    email: eloy.mosig@phd.unipi.it
    affiliations:
      - unipi
    corresponding: true
---

(mosig-abstract)=
# How Fast Do Wide Networks Become Gaussian? Quantitative Limits of Tensor Programs from Initialization to Training

Tensor programs express essentially every neural architecture as a composition
of random matrix multiplications and coordinatewise nonlinearities. This
includes feed-forward, recurrent and attention-based networks, with weight
sharing. The framework identifies the infinite-width limits of these
architectures, but gives no rates. In this talk I present a quantitative theory
of these limits, from initialization to training.

At initialization, we consider programs that contain both the forward pass and
the backward passes, in which the same Gaussian matrices act from one side to
define the hidden states and from the other side to propagate gradients. We
construct a coupling between the finite-width tensor program and its Gaussian
limit in which all suitably normalized forward and backward variables are
jointly within $C\sum_m m^{-1/2}$ in $L^p$, the sum running over the hidden
widths. This rate is optimal, and it carries over to the empirical kernels and
to the neural tangent kernel at initialization.

We then consider $T$ steps of gradient descent in the NTK parametrization. Let
$N$ be the smallest hidden width, let $y_t$ be the output of the trained
network, and let $\bar{y}_t$ follow the limiting kernel dynamics started from
the Gaussian initial outputs. We prove

$$
\Bigl\|\max_{t\le T}\max_{x\in\mathcal{X}}\,\bigl|y_t(x)-\bar{y}_t(x)\bigr|\Bigr\|_{L^p}
\le C\sqrt{\frac{\log N}{N}},
$$

jointly over a finite set of inputs $\mathcal{X}$. Along the trajectory, the
hidden variables and the tangent kernel stay within the same distance of their
limits at initialization. The result holds for every architecture expressible as
a tensor program whose activations have bounded and Lipschitz derivatives. Up to
a logarithm, training therefore preserves the rate of initialization.

Joint work with Andrea Agazzi (Universität Bern, Switzerland) and Dario Trevisan (Università di Pisa, Italy).
