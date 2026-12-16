# Well-posedness and Stability of Endogenous Default Cascades via the Supercooled Stefan Problem

**[Zhouding Liu](https://github.com/ffxrqyzby954-create)** · 2026 · Research preprint

[Read the paper (PDF, 46 pages)](./Stefan_Default_Cascades_Preprint.pdf) · [Zenodo DOI 10.5281/zenodo.25305555](https://doi.org/10.5281/zenodo.25305555) · [BibTeX](./paper.bib) · [Citation metadata](./CITATION.cff)

Two banking systems start with the same average capital buffer and the same 10% of banks in default. After the first cascade, **50% of banks have failed in one system and 10% in the other**. What determines where the cascade stops? And does the model give a unique forecast when further failures occur?

## Conjecture 6.10 and the source of the problem

Christa Cuchiero, Stefan Rigger and Sara Svaluto-Ferro asked whether the minimal loss curve varies continuously when every initial capital buffer is shifted by the same amount. In their notation, the question is whether $x \mapsto \underline{\Lambda}(x)$ is continuous from $\mathbb{R}$ into the loss-CDF space $M$ for the initial condition $X_{0-}-x$.

- **Original statement** in [arXiv:2010.03580v2, §6, p. 25, Conjecture 6.10](https://arxiv.org/pdf/2010.03580v2#page=25), immediately after Theorem 6.9.
- **Journal article** by Cuchiero, Rigger and Svaluto-Ferro (2023), [*Propagation of minimality in the supercooled Stefan problem*](https://doi.org/10.1214/22-AAP1850), *The Annals of Applied Probability* **33**(2), 1588–1618.
- **Connection to this preprint** in Theorem 2.1 (p. 8) and Appendix E (pp. 38–39). Taking the initial laws to be translations of a single distribution yields the conjectured continuity from the joint weak stability result.

## A stress test with three groups of banks

In Example 3.5, each bank loses one unit of capital per unit fraction of banks that default. The initial shock therefore costs every surviving bank 0.10. Moving a small amount of capital to the vulnerable group changes whether that group survives.

| Initial capital or outcome | System A | System B |
| --- | ---: | ---: |
| Capital of the initially insolvent 10% | 0 | 0 |
| Capital of the vulnerable 40% | 0.080 | 0.120 |
| Capital of the remaining 50% | 0.600 | 0.568 |
| Mean capital per bank | 0.332 | 0.332 |
| Default fraction after the initial cascade | **50%** | **10%** |
| Loss on the 15–35% tranche, as a share of its notional | **100%** | **0%** |

The vulnerable banks in A start with 0.08 and fail when the first loss hits. In B they have 0.12 and survive. This calculation concerns the initial cascade. Later losses depend on the evolution of the surviving banks.

## Main result

The paper studies a homogeneous banking system with independent Brownian shocks and linear contagion. A representative bank with initial capital $X_{0-}$ defaults the first time its capital reaches zero or falls below it.

$$
X_t=X_{0-}+B_t-\alpha L_t,\qquad
\tau=\inf\{t\geq 0:X_t\leq 0\},\qquad
L_t=\mathbb P(\tau\leq t).
$$

At a cascade, the physical rule follows the losses triggered by each successive group of defaults until the remaining vulnerable banks can no longer sustain a larger cascade.

**Theorem 2.1** establishes a unique physical loss history for every positive contagion coefficient and every initial probability law on the real line. It coincides with the minimal weak fixed point. The result covers empirical capital distributions, atoms and distributions without a finite first moment.

The default-time distribution varies weakly continuously when the initial law converges weakly and the contagion coefficient converges to a positive limit. Losses at an individual jump time can still change discontinuously.

## How the proof handles jumps

The proof compares a physical loss boundary with a weak boundary lying below it. Between cascades, the heat equation controls the difference in cumulative enthalpy. At a jump, the argument accounts for all the capital levels crossed by the moving boundary. This correction lets the comparison survive a cascade and rules out a gap between the physical solution and the minimal one.

## Reading guide

| Question | Location in the PDF |
| --- | --- |
| Which solution does the cascade rule select? | Theorem 2.1, p. 8 |
| How does input error affect forecasts under weak feedback? | Proposition 3.3, p. 11 |
| Which discounted payments are stable? | Proposition 3.4, p. 12 |
| How does capital allocation change tranche losses? | Examples 3.5–3.7, pp. 14–16 |
| How does the comparison handle simultaneous jumps? | Theorem B.1, p. 34 |
| How does the proof cover arbitrary initial laws? | Appendix E, p. 38 |
| What converges as the number of banks grows? | Corollary F.1, p. 41 |

Section 4 discusses nonlinear feedback, common market shocks and heterogeneous exposure networks as open directions. The stress tests are analytical examples in the homogeneous model.

**Keywords** · supercooled Stefan problem · Cuchiero–Rigger–Svaluto-Ferro Conjecture 6.10 · stability under additive perturbations · uniqueness of physical solutions · minimal solutions · McKean–Vlasov equations with positive feedback · propagation of chaos · endogenous default cascades · systemic risk · free boundary problems

## Citation

Liu, Zhouding (2026). *Well-posedness and Stability of Endogenous Default Cascades via the Supercooled Stefan Problem*. Preprint. Zenodo. [https://doi.org/10.5281/zenodo.25305555](https://doi.org/10.5281/zenodo.25305555)

## Related papers by Zhouding Liu

- [The Fundamental Limits of Relative Arbitrage](https://github.com/ffxrqyzby954-create/fundamental-limits-of-relative-arbitrage) asks how long a sufficiently volatile equity market can prevent a portfolio from beating its index.
- [The Long-Run Value of Initial Holdings under Proportional Transaction Costs](https://github.com/ffxrqyzby954-create/long-run-value-of-initial-holdings) studies when equally wealthy investors agree on the long-run value of their starting portfolios across different settlement rules.
