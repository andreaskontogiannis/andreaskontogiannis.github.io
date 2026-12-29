---
permalink: /research_/
title: ""
author_profile: true
redirect_from: 
  - /research
  - /research.md
---

In general, my research spans algorithmic game theory, online learning, optimization, multi-agent reinforcement learning, and computational complexity, as well as their applications to AI, machine learning, and economics. 
The ultimate goal of my research is to develop theoretically principled solutions to algorithmic challenges, drawing inspiration from modern decision-making environments and AI, in order to bridge the gap between real-world application and fundamental computational understanding.
Below, I outline the main research pillars of my work.

### _<font color="MediumSeaGreen">Equilibrium computation, fixed point problems & complexity </font>_

This research pillar investigates the complexity of fundamental problems in algorithmic game theory, equilibrium complexity, and fixed point problems.

<details class="research-toggle" markdown="1">
<summary><span style="color:blue">Equilibrium Selection, Positive Index Nash Equilibria & PPADS</span> <span class="toggle-symbol"></span></summary>

Nash’s theorem guarantees that every finite game has an equilibrium, but it leaves open which equilibrium should be selected when several exist. Our goal is to understand the computational complexity of making this selection. A classical criterion comes from the Shapley index: in a *nondegenerate* two-player game, each equilibrium carries a topological sign, either +1 or −1. Since these indices sum to +1, an equilibrium of positive index always exists. This leads to a fundamental research question:

> *What is the computational complexity of finding a Nash equilibrium with positive index, and how does it compare with finding an arbitrary equilibrium?*

#### _<font color="blue">Our contribution and its significance</font>_

We prove that finding an exact positive-index Nash equilibrium in a nondegenerate bimatrix game is complete for the complexity class PPADS. Our result answers an open question posed by Constantinos Daskalakis in his Nevanlinna Prize lecture at the 2018 International Congress of Mathematicians: identifying a natural complete problem for PPADS whose input contains neither circuits nor Turing machines.

<div style="clear: both; width: 100%; margin: 20px 0;">
  <img
    src="{{ site.baseurl }}/images/positive-index.png"
    alt="Reduction from Sink-of-Line to positive-index Nash equilibria"
    style="display: block; width: 100%; height: auto; border-radius: 5px;">
</div>

Our result reveals a computational distinction between equilibrium existence and equilibrium selection. Finding an arbitrary Nash equilibrium is PPAD-complete; requiring positive index captures the potentially larger class PPADS. These classes reflect two versions of the same directed parity principle: given a source, PPAD allows finding another source or a sink, whereas PPADS requires finding a sink. Our result also establishes a *parsimonious reduction*: the endpoints representing solutions of the underlying directed graph correspond one-to-one with the Nash equilibria of the constructed game. Our construction preserves the index—sources correspond to negative-index equilibria and sinks to positive-index equilibria—and produces globally nondegenerate games.

<div style="clear: both;"></div>
</details>

<details class="research-toggle" markdown="1">
<summary><span style="color:blue">Markov Games</span> <span class="toggle-symbol"></span></summary>

We study the computational complexity of equilibria in *Markov games*; i.e., the game-theoretic framework capturing the setting of *multi-agent reinforcement learning*. The ultimate goal here is to identify the computational barriers of computing equilibria in Markov games and further explore settings where we can provably escape the PPAD-hardness inherent in general normal-form games.

*What does an equilibrium look like?* To define an equilibrium notion in a Markov game, it is crucial to define (i) how strategies for the game are encoded; and (ii) what deviations from a putative equilibrium one considers. A policy is *Markovian* if its prescription depends only on the current state, rather than on the full history of play. Policies can also be *nonstationary*, allowing this prescription to vary with time, or *stationary*, using the same prescription whenever the same state is visited.  For finite discounted stochastic games, stationary Markov Nash equilibria (NE) are known to exist; however, they are computationally intractable due to the PPAD-hardness of NE in normal-form games. *Stationary Markov coarse correlated equilibria (CCE)* also exist as a superset of stationary Markov NE. Stationary Markov CCE provide a natural solution concept: they give a compact, time-homogeneous description of behavior, and their incentive constraints can be expressed entirely in terms of the same stationary policy.

Prior work has established PPAD-hardness for computing stationary Markov CCE in two-player general-sum discounted stochastic games. The reductions used in these hardness results rely on turn-based constructions in which each state is controlled by a single player, with control alternating across states, so that every player controls both rewards and transitions at some states. This structure effectively collapses Markov CCE to NE, thereby allowing hardness for NE to immediately transfer to CCE. A fundamental subclass of stochastic games not captured by the above negative results is that of *single-controller Markov games*, a model which goes back to classical work on stochastic games from the 80s and generally does not satisfy this equilibrium collapse property. Therefore, a key open question is the following:

> *Is the hardness of stationary Markov CCE an artifact of alternating transition control, or does it persist even when the state dynamics have single-controller structure?*

#### _<font color="blue">Our contribution and its significance</font>_

<div style="float: right; margin: 0 0 20px 20px; width: 100%;">
<img src="{{ site.baseurl }}/images/controller.jpeg" alt="Research Figure" style="width: 100%; border-radius: 5px;">  <p style="font-size: 0.8em; line-height: 1.2; color: grey;">
    <!-- <em>Figure 1: Visualization of no-regret dynamics in polyhedral games.</em> -->
  </p>
</div>

In [(SODA 2027)](https://arxiv.org/abs/2607.10897), we proved that computing an approximate stationary Markov CCE in single-controller Markov games is PPAD-complete. Our result shows that neither the switching-controller structure nor the equilibrium collapse property are what actually drives the hardness of stationary Markov CCE; it is enough that one player solely controls the transitions while both players affect rewards. Technically, our result is the first to show PPAD-hardness for computing CCE without relying on equilibrium collapse phenomena or reductions from hard Nash instances.

<div style="clear: both;"></div>

</details>


<u><strong>Publications</strong></u>

- <i>
The True Complexity of Gradient Descent </i> 
<br/> 
[αβ] <u>A. Kontogiannis</u>, I. Panageas, C. H. Papadimitriou, V. Pollatos, and J. Yan.
<br/> 
_<font color="orange">arXiv preprint</font>_ [[paper]](https://arxiv.org/abs/2612.45146) 
- <i> Finding a Positive Index Nash Equilibrium is PPADS-Complete </i> 
<br/> 
[αβ] <u>A. Kontogiannis</u>, I. Panageas, V. Pollatos, and J. Yan.
<br/> 
_<font color="orange">arXiv preprint</font>_ [[paper]](https://arxiv.org/abs/2609.23879) 
- <i>
The Complexity of Computing Coarse Correlated Equilibria in Markov Games with a Single Controller </i> 
<br/> 
[αβ] G. Farina, <u>A. Kontogiannis</u>, I. Panageas, and V. Pollatos.
<br/> 
_<font color="red">SODA 2027</font>_ [[pdf]](https://arxiv.org/abs/2607.10897) [[slides]](https://drive.google.com/file/d/1MRk7Te5hsS4LU67MPbxhZ-XUDruYXjm9/view?usp=sharing)
- <i> 
The Complexity of Computing Nash Equilibria in Colonel Blotto Games </i> 
<br/> 
V. Pollatos and <u>A. Kontogiannis</u>.
<br/> 
_<font color="orange">arXiv preprint</font>_ [[paper]](https://arxiv.org/abs/2610.05956) 
- <i>
On The Complexity of Computing Nash Equilibria in Two-Player Colonel Blotto Games </i> 
<br/> 
V. Pollatos<sup>*</sup> and <u>A. Kontogiannis</u><sup>*</sup>.
<br/> 
_<font color="red">AAAI 2027</font>_ _<font color="purple">(Oral)</font>_ [[paper]](https://arxiv.org/abs/2610.05956) 

### _<font color="MediumSeaGreen">Nonconvex optimization, saddle-point avoidance & complexity </font>_

This research pillar investigates the complexity of fundamental problems in saddle-point avoidance and non-convex optimization.

<details class="research-toggle" markdown="1">
<summary><span style="color:blue">Second-Order Stationary Points</span> <span class="toggle-symbol"></span></summary>

Our goal is to advance the computational understanding of finding *second-order stationary points* (SOSPs) in non-convex optimization. Such points are of remarkable interest for the ML/optimization community, since widely used optimizers—including Gradient Descent—can theoretically get stuck in first-order stationary points (FOSPs) that may correspond to problematic *strict saddle points*. Therefore, our main research question is the following:

<div style="float: right; margin: 0 0 20px 20px; width: 35%;">
<img src="{{ site.baseurl }}/images/sosp_3d.png" alt="Research Figure" style="width: 100%; border-radius: 5px;">
<p style="font-size: 0.8em; line-height: 1.2; color: grey;">
  <!-- <em>Figure 1: Visualization of no-regret dynamics in polyhedral games.</em> -->
</p>
</div>

> *What is the computational complexity of avoiding strict saddle points both in unconstrained and constrained non-convex optimization?*

#### _<font color="blue">Our contribution and its significance</font>_

We proved that the problem is *PLS-complete* both in constrained [(arXiv 2026)](https://arxiv.org/abs/2604.02285) and unconstrained [(ICML 2024)](https://openreview.net/forum?id=t8WDBcegae) optimization; thereby resolving important open questions in the field. Our results imply that unless PLS $\subseteq$ PPAD (which is widely believed not to hold), there exists no iterative algorithm with a continuous, efficiently implementable update rule (such as Gradient Descent or Newton's method) for finding SOSPs! Last but not least, our result in the constrained setting yields the first problem defined in a compact domain to be shown PLS-complete beyond the canonical <span style="font-variant: small-caps;">Real-LocalOpt</span>.

<div style="clear: both;"></div>
</details>

<u><strong>Publications</strong></u>

- <i>
The Computational Complexity of Avoiding Strict Saddle Points in Constrained Optimization </i> 
<br/> 
[αβ] <u>A. Kontogiannis</u>, I. Panageas, and V. Pollatos.
<br/>
_<font color="orange">arXiv preprint</font>_ [[paper]](https://arxiv.org/abs/2604.02285) 
- <i>
The Computational Landscape of Constrained Cubic Regularization and Quadratic Programming </i> 
<br/> 
[αβ] <u>A. Kontogiannis</u>, A. Pagourtzis, and I. Panageas.
<br/>
_<font color="orange">arXiv preprint</font>_ [[paper]](https://arxiv.org/abs/2612.28880v1) 
- <i> The Computational Complexity of Finding Second-Order Stationary Points </i> 
<br/> 
<u>A. Kontogiannis</u><sup>*</sup>, V. Pollatos<sup>*</sup>, S. Kanellopoulos, P. Mertikopoulos, A. Pagourtzis, and I. Panageas.
<br/>
_<font color="red">ICML 2024</font>_ [[pdf]](https://openreview.net/forum?id=t8WDBcegae)
<br/>


### _<font color="MediumSeaGreen">Learning in Games & Online Learning</font>_

In this research pillar, we investigate the convergence properties and structural guarantees of no-regret dynamics within environments characterized by information asymmetry and partial observability. 
Specifically, I'm particularly interested in studying *decentralized online learning in games* under imperfect information, where no-regret dynamics translate to computing game-theoretic equilibrium notions—such as *Nash equilibria* or *correlated equilibria*—as well as *adversarial settings* where the learner competes against powerful, best-in-hindsight benchmarks. 

<details class="research-toggle" markdown="1">
<summary><span style="color:blue">Main results</span> <span class="toggle-symbol"></span></summary>

- **Learning under combinatorial structure**: We provided a kernelization-based algorithmic framework for learning in *polyhedral games* under imperfect information (i.e., *bandit* and *semi-bandit* feedback), which facilitates efficient implementation and sampling for the classical combinatorial bandit <span style="font-variant: small-caps;">GeometricHedge</span>/<span style="font-variant: small-caps;">ComBand</span> algorithm and the celebrated <span style="font-variant: small-caps;">Exp3-IX</span> algorithm [(NeurIPS 2025)](https://arxiv.org/abs/2509.20919). Our work establishes state-of-the-art results in terms of the game parameters for learning *coarse correlated equilibria* across a wide array of games, such as Colonel Blotto and congestion games.
Moreover, we provided the *first efficiently implementable algorithm* for *adversarial combinatorial bandits* that achieves *no swap regret* (that is, a strong notion of regret associated with correlated equilibria) with polylogarithmic dependence on the large action size of combinatorial bandits [(AISTATS 2026)](https://arxiv.org/abs/2602.02087).
- **Learning under hidden-convex structure**: We study online learning with nonconvex losses that become convex under an *unknown* nonlinear reparameterization. In [(NeurIPS 2026)](https://arxiv.org/abs/2605.26373), we prove that Online Gradient Descent achieves optimal regret $\mathcal{O}(\sqrt{T})$ in the adversarial setting, matching the classical rate for online convex optimization; thereby improving over the previous established analysis that achieved $\mathcal{O}(T^{2/3})$ regret. We also characterize the geometric compatibility needed for this equivalence, show a linear-regret barrier when it fails, and extend the framework to one-point bandit feedback with $\mathcal{O}(T^{3/4})$ expected regret.

<div style="clear: both;"></div>

</details>

<u><strong>Publications</strong></u>

- <i>
Efficient Kernelized Learning in Polyhedral Games Beyond Full-Information: From Colonel Blotto to Congestion Games </i> 
<br/> 
<u>A. Kontogiannis</u><sup>*</sup>, V. Pollatos<sup>*</sup>, G. Farina, P. Mertikopoulos, and I. Panageas.
<br/>
_<font color="red">NeurIPS 2025.</font>_ _<font color="purple">Spotlight paper at Greeks-In-AI 2026 symposium</font>_ [[pdf]](https://arxiv.org/abs/2509.20919) [[slides]](https://drive.google.com/file/d/1HllFsP5s_-DxsO8RlMZ_FQYpdqMxc8Oo/view?usp=sharing)
- <i> 
Online Learning on Hidden-Convex Losses via Algorithmic Equivalence: Optimal Regret, Geometric Barrier, and Bandit Feedback </i> 
<br/> 
A. Barakat, <u>A. Kontogiannis</u>, V. Pollatos, I. Panageas, and A. Varvitsiotis.
<br/> 
_<font color="red">NeurIPS 2026</font>_ [[pdf]](https://arxiv.org/pdf/2605.26373)
- <i> Efficient Swap Regret Minimization in Combinatorial Bandits </i> 
<br/> 
<u>A. Kontogiannis</u><sup>*</sup>, V. Pollatos<sup>*</sup>, P. Mertikopoulos, and I. Panageas.
<br/>
_<font color="red">AISTATS 2026</font>_ [[pdf]](https://arxiv.org/abs/2602.02087)


### _<font color="MediumSeaGreen">Multi-Agent Learning & Reinforcement Learning</font>_

<details class="research-toggle" markdown="1">
<summary><span style="color:blue">Main results</span> <span class="toggle-symbol"></span></summary>

<div style="float: right; margin: 0 0 20px 20px; width: 55%;">
<img src="{{ site.baseurl }}/images/lbf_results.png" alt="Research Figure" style="width: 100%; border-radius: 5px;">  <p style="font-size: 0.8em; line-height: 1.2; color: grey;">
  </p>
</div>

- A novel MARL algorithm, called SMPE, which leverages a novel state modelling framework for enhancing policy optimization and joint exploration in distributed partially observable environments where agents share no communication channels during execution [(ICML 2025)](https://www.arxiv.org/abs/2505.05262). Experimentally, we demonstrated that our method outperforms state-of-the-art MARL algorithms in complex fully cooperative tasks from the well-established MPE, LBF, and RWARE benchmarks.
- In [(AAMAS 2025)](https://www.arxiv.org/abs/2502.04773?fbclid=IwZXh0bgNhZW0CMTAAAR0STD9oKF7IUu4fKUjMA_gBtADEwmaYDnz6RXsM4IhiTAp7H4MgMGmggMQ_aem_JyMoU6wDa2iyPMa-RrUxDQ), we highlight the crucial need for expanding systematic MARL evaluation across a wider array of benchmarks by showing that many algorithms, hailed as state-of-the-art mostly on the widely used SMAC benchmark, may significantly underperform standard MARL baselines on fully cooperative testbeds.

<div style="clear: both;"></div>

</details>

<u><strong>Publications</strong></u>

- <i>
Enhancing Cooperative Multi-Agent Reinforcement Learning with State Modelling and Adversarial Exploration </i> 
<br/> 
<u>A. Kontogiannis</u><sup>*</sup>, K. Papathanasiou<sup>*</sup>, Y. Shen, G. Stamou, M. Zavlanos, and G. Vouros.
<br/>
_<font color="red">ICML 2025.</font>_ _<font color="purple">Spotlight paper at Greeks-In-AI 2026 symposium</font>_ [[pdf]](https://www.arxiv.org/abs/2505.05262) [[code]](https://github.com/ddaedalus/smpe/tree/main) [[slides]](https://drive.google.com/file/d/13LHR2YnTngitKF-fXoaUcEAX9rmblnW_/view?usp=sharing)
- <i> An Extended Benchmarking of Multi-Agent Reinforcement Learning Algorithms in Complex Fully Cooperative Tasks </i> 
<br/> 
G. Papadopoulos, <u>A. Kontogiannis</u><sup>*</sup>, F. Papadopoulou, C. Poulianou, I. Koumentis, and G. Vouros.
<br/>
_<font color="red">AAMAS 2025</font>_ [[pdf]](https://www.arxiv.org/abs/2502.04773?fbclid=IwZXh0bgNhZW0CMTAAAR0STD9oKF7IUu4fKUjMA_gBtADEwmaYDnz6RXsM4IhiTAp7H4MgMGmggMQ_aem_JyMoU6wDa2iyPMa-RrUxDQ) [[code]](https://github.com/AILabDsUnipi/pymarlzooplus)
- <i> AmongUs-X: Benchmarking Strategic Deception in LLMs via Theory-of-Mind Metrics </i> 
<br/> 
K. Mirakhor, B. Koduru, <u>A. Kontogiannis</u>, R. Zabounidis, K. Sycara, and W. Kim.
<br/>
_<font color="red">AAMAS 2027 (Findings).</font>_
