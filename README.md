# The list multigraph Erdős–Nešetřil conjecture for large maximum degree: exact parity-sharp strong list edge coloring

Qian Peng (corresponding author, [qianpeng@student.unimelb.edu.au](mailto:qianpeng@student.unimelb.edu.au)) and Peiwei Wu

December 13, 2026 · [Preprint](main.pdf) · [LaTeX source](main.tex) · [Citation](CITATION.cff) · [CC BY 4.0](LICENSE)

## Strong list edge coloring

**Theorem 1.** Let $\Delta\ge 10^{1000000}$ be an integer. In every finite loopless multigraph $G$ of maximum degree at most $\Delta$, arbitrary lists of size at least $K$ on the individual edge copies admit a strong edge coloring, where

$$
\chi'_{s,\ell}(G)\le K=\Delta^2+\lfloor\Delta/2\rfloor^2
\le \lfloor5\Delta^2/4\rfloor .
$$

Degrees count multiplicities. Two distinct copies conflict if they meet or some edge joins their endpoints. Thus each copy is a vertex of the simple conflict graph $H=L(G)^2$. The bound has no additive error, no dependence on the graph order or color alphabet, and no further multiplicity restriction.

Complete five-cycle blow-ups attain $K$ for both parities. For $\Delta=2a$ use five parts of size $a$. For $\Delta=2a+1$ use cyclic sizes $(a,a,a+1,a+1,a)$. The odd bound saves $a$ colors over $\lfloor5\Delta^2/4\rfloor$. Adding a disjoint bundle of $\Delta$ copies gives equality with parallel edges in either case. Section 13 also gives a connected nonsimple example for odd degree.

## Strong correspondence coloring

**Theorem 2.** Put $D=2\Delta^2$, $\ell=\lceil\log_2 D\rceil$ and $T=10^{122}\ell$. Restrict to $K$ options per row. Suppose the restricted forbidden matchings extend simultaneously to bijections $\sigma_{xy}$ with $\sigma_{yx}=\sigma_{xy}^{-1}$ and identity transport on every simple cycle of $H$ of length at most

$$
4T+1=4\cdot10^{122}\lceil\log_2(2\Delta^2)\rceil+1.
$$

A choice avoiding all forbidden pairs exists, and $K$ is sharp. Parallel copies form distinct adjacent vertices of $H$. Triangles through them count. Multiple witnesses for one conflict must admit a common extension, equivalently identity transport on their two-cycles. The unrestricted DP bound remains open here.

## Proof guide

The argument draws on the [ordinary simple-graph theorem](https://doi.org/10.5281/zenodo.25125693), the [simple-graph list theorem](https://doi.org/10.5281/zenodo.25127746), and the [ordinary multigraph theorem](https://doi.org/10.5281/zenodo.25128587) of Peng and Wu. The weighted position counts build on [Lu, Qiao, Ying and Song](https://arxiv.org/abs/2611.38638v1).

- **Sections 1–2** prove a reciprocal inequality for strong cliques by six integer identities. Near equality forces five large complete links in the support.
- **Sections 3–5** keep one ordinary copy per occupied link pair. Each surplus copy uses two internal incidences. At an exterior vertex $w$, crossing multiplicity $a_w$ and the number $c_w$ of distinct inside neighbors enter the loss estimate differently, giving $\sum_v t_v=\sum_w c_w(\Delta-a_w)\le\sum_w a_w(\Delta-a_w)$. Nonconflicting pairs either share a color or force an omission from a deficient set in Hall's condition.
- **Sections 6–9** explain why counting four-cycles in the support or with multiplicities fails. Lemma 7.1 uses two minimum-degree prunings around a slowly growing support ball. The groups are disjoint in copies, have minimum degree at least $10^{-12}\Delta$ and lie within conflict radius $\ell+1$. Every set of at most $5\cdot10^6\Delta$ host vertices spans at most $10^{-4}\Delta^2$ ungrouped copies. This gives the ordering of requests after the uncolored rows are dispersed.
- **Sections 10–11** round a rank-1001 fractional matching of independent offers. The local lemma controls uncovered requests and conflicts between different owners.
- **Sections 12–13** give the local correspondence argument and the sharpness examples.

## Reproducing the finite calculation

The [standalone verifier](verify_exact_list_multigraph_en.py) uses only the Python 3 standard library. Its compressed integer appendix is embedded in the program. From the repository directory run either command.

~~~sh
python3 -W error -I -B verify_exact_list_multigraph_en.py
python3 -O -W error -I -B verify_exact_list_multigraph_en.py
~~~

The recorded runs exited successfully with byte-identical standard output (819 bytes ending in **PASS**). Peak RSS was 105,693,184 bytes and 105,824,256 bytes respectively, both below 105 MiB.

| SHA-256 input | Digest |
| --- | --- |
| Program | `0b985642f519f5bff95f81271b11f72d49ff3e7bb0ed21091419b5839226994a` |
| Decoded integer data (6,412,487 bytes) | `370fed35f57c6c7dd52f6b2194acc0ec0632d111d62c62d691323efe42ee2240` |
| Standard output | `5b00abad7393347715a75dbec7b8566459c73c1b74f0729ab668bfb944478af5` |

The computer-checked part of the proof is the finite integer certificate in Section 1.4. The six columns share a catalog of 379,707 state classes. Each has zero negative coefficients and meets the eight defect margins. The data contain 12,789 degree rows, 4,151 square vectors in 153 groups, 627 lower and 680 upper interval rows, and 21 auxiliary polynomial rows.

Section 14 distinguishes the general proof from the additional arithmetic and finite tests.

| Check | Scope |
| --- | --- |
| Size identities and odd parity | Formal signed variables and $5+35+126=166$ profiles with $\Delta=2a+1$ symbolic |
| Exterior incidences and odd links | 7,988 exterior incidence profiles, 11 five-cycle covers, 18 odd double-link extensions |
| Variable lists | 241 list extensions, 350 pairs given a common color, 130 skipped pairs |
| Local reserves | 7 reduced partition tests yielding 13 groups (including active second pruning) |
| Correspondence transport | 8,748 local DP comparisons and a long-cycle twist |
| Paths and owners | 1,212 maximum partial states, 4,788 path prefixes, 5,988 owner incidences |
| Offers and survival | 64 four-request offer and forest distributions, 256 one-round outcomes |
| Negative controls | 61 named semantic mutations rejected for their specified reasons |

The graph-theoretic and probabilistic arguments are analytic. The program neither searches all multigraphs nor simulates the entire rounding process. No Lean 4 formalization is claimed.

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, shaped the mathematical framework and proof strategy, and take responsibility for the content of the paper. An AI assistant (Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
