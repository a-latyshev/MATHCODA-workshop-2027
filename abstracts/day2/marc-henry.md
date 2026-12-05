---
title: "Combining revealed and stated preference data"
short_title: Revealed & Stated Preferences
description: Scientific abstract and presentation overview for MATHCODA Workshop 2027 by Marc Henry.
affiliations:
  - id: psu
    name: Pennsylvania State University
    department: Department of Economics
authors:
  - name: Marc Henry
    email: marc.henry@psu.edu
    affiliations:
      - psu
    orcid: 0000-0003-1364-2187
    corresponding: true
---

(henry-abstract)=
# Combining revealed and stated preference data

Can stated preferences inform counterfactual analyses of actual choice? This
research proposes a novel approach for researchers who have access to both
stated choices in hypothetical scenarios and actual choices. The key idea is to
use stated choices to control for individual unobserved heterogeneity.

We are interested in $\mu:=\mathbb{E}[Y(x)]$, where $Y(x)$ is the random
decision or outcome of interest in case the attribute $X$ is counterfactually
set to the value $x$. States $X$ and outcomes $Y=Y(X)$ are observed, and we
further assume that $Y(x)\perp X\vert\eta$ so that the unobserved heterogeneity
vector $\eta$ summarizes the individual factors that drive both states and
outcomes. We also observe two vectors of survey responses $S_X$ (relative to the
propensity of the individual of being in each state) and $S_Y$ (relative to
choices or outcomes given the state). We assume that $S_X$, $S_Y$, $X$ and
$Y(x)$ are mutually independent given $\eta$.

We start with the representation $\mu=\mathbb{E}[\mu(\eta)\omega(\eta)\vert X=x]$,
where $\mu(\eta):=\mathbb{E}[Y(x)\vert\eta]$ governs responses and
$\omega(\eta):=\mathbb{P}(X=x)/\mathbb{P}(X=x\vert \eta)$ governs selection of
individuals into $X=x$. We construct a doubly robust estimand
$\mu_{\mathrm{DR}}:=\mathbb{E}\big[m(S_Y)\big]+\mathbb{E}\big[w(S_X)\,\big(Y-m(S_Y)\big)\mid X=x\big]$,
where, with discrete survey responses, the functions $m$ and $w$ are the unique
solutions of $\mathbb{E}[m(S_Y)\vert X=x,S_X]=\mathbb{E}[Y\vert X=x,S_X]$ and
$\mathbb{E}[w(S_X)\vert X=x,S_Y]=\mathbb{P}(X=x)/\mathbb{P}(X=x\vert S_Y)$. The
estimand $\mu_{\mathrm{DR}}$ equals $\mu$ under either of the two assumptions
(a) $\mathbb{E}[m(S_Y)\vert \eta]=\mu(\eta)$ or (b)
$\mathbb{E}[w(S_X)\vert \eta]=\omega(\eta)$.

We then consider the case where survey responses and revealed preferences come
from separate data sets, where the individuals cannot be matched. In that case,
the laws of $(Y,X)$ and of $(X,S_X,S_Y)$ are identified, but the joint law of
$(Y,X,S_X,S_Y)$ is not, and $w$ is identified, whereas $m$ is not. We derive
bounds on $\mu$ using optimal transport. In particular, we show that under
either hypothesis (a) or hypothesis (b), the parameter of interest $\mu$
satisfies $\mu=\mathbb{E}\big[w(S_X)\,Y\mid X=x\big]\in[\mu_L,\mu_U]$, with
$\mu_L=\int_0^1Q_Y(\tau)\,Q_w(1-\tau)\,d\tau$ and
$\mu_U=\int_0^1Q_Y(\tau)\,Q_w(\tau)\,d\tau$, where $Q_Y$ and $Q_w$ are the
quantile functions of $Y$ and of $w(S_X)$ given $X=x$. We also show that two
surveys $S=(S_X,S_Y)$ and $S'=(S_X',S_Y')$ can be compared in the sense that
$[\mu_L,\mu_U]\subseteq[\mu_L',\mu_U']$ for every distribution of $Y\vert X=x$
if and only if $w(S_X)$ is smaller than $w'(S_X')$ in the convex order given
$X=x$, where $w'$ and $[\mu_L',\mu_U']$ are defined for $S'$ as $w$ and
$[\mu_L,\mu_U]$ are for $S$.

Joint work with Romuald Méango (University of Oxford, UK), Ismaël Mourifié (Washington University in St Louis, USA) and Ju Hyun Oh (Penn State, USA).
