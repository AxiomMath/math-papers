# Rogers–Ramanujan identities from the geometry of Xᵃ = Yᵇ

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Yifeng Huang, Kenny Lau, Ken Ono | arXiv [2609.20567v2](https://arxiv.org/abs/2609.20567v2) | Sep 17, 2026 | 38 | CC0 1.0 |

## Abstract

We prove the conjecture of Huang, Jiang, and Oblomkov (HJO) giving a geometric extension of the Rogers--Ramanujan and Andrews--Gordon identities for every torus-knot singularity $`X^a=Y^b`$ with coprime $`1<a<b.`$ For a prime power $`q`$, let $`\mathcal{NC}_n^{a,b}(\mathbb F_q)`$ denote the set of pairs of commuting nilpotent $`n\times n`$ matrices $`(A,B)`$ over $`\mathbb F_q`$ satisfying $`A^a=B^b`$. We establish the threefold equality between their normalized counts, the HJO $`q`$-series $`Z_{a,b}`$, and the explicit infinite product $`P_{a,b}`$: 

```math
\underbrace{\vphantom{\Bigg|} \prod_{m\geq1}(1-q^{-m}) \Biggl(\sum_{n=0}^{\infty} \frac{\lvert\mathcal{NC}_n^{a,b}(\mathbb F_q)\rvert} {\lvert\operatorname{GL}_n(\mathbb F_q)\rvert}\Biggr) }_{\text{point count}} = \underbrace{\vphantom{\Bigg|}Z_{a,b}(q^{-1}) }_{\text{$q$-series}} = \underbrace{\vphantom{\Bigg|}P_{a,b}(q^{-1}) }_{\text{infinite product}}.
```

 Our main result is a stronger finite identity: the rank $`N`$ HJO sum equals $`(q;q)_N`$ times the generating function for balanced cylindric partitions with entries bounded by $`N`$. Taking $`N\to\infty`$ yields the HJO conjecture. The proof combines the compositional rational shuffle theorem of Bergeron--Garsia--Leven--Xin and Mellit with a multiplicativity theorem for slope operators and a determinantal model for bounded cylindric partitions, linked by a common $`q`$-difference equation. The finite identity and the HJO conjecture have been formalized unconditionally in Lean by AxiomProver.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{huang2026rogersramanujanidentitiesgeometryxayb,
      title={Rogers--Ramanujan identities from the geometry of $X^a=Y^b$}, 
      author={Yifeng Huang and Kenny Lau and Ken Ono},
      year={2026},
      eprint={2609.20567},
      archivePrefix={arXiv},
      primaryClass={math.NT},
      url={https://arxiv.org/abs/2609.20567}, 
}
```
