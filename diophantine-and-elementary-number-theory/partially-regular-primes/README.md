# Almost all primes are partially regular

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Evan Chen, Chris Cummins, Ben Eltschig, Dejan Grubisic, Leopold Haller, Letong Hong, Andranik Kurghinyan, Kenny Lau, Hugh Leather, Seewoo Lee, Aram Markosyan, Ken Ono, Manooshree Patel, Gaurang Pendharkar, Vedant Rathi, Alex Schneidman, Volker Seeker, Shubho Sengupta, Ishan Sinha, Jimmy Xin, Jujian Zhang | arXiv [2602.05090v1](https://arxiv.org/abs/2602.05090v1) | Feb 4, 2026 | 12 | CC BY 4.0 |

## Abstract

For odd primes $`p`$, we let $`K_p:=\mathbb{Q}(ζ_p)`$ be the $`p`$th cyclotomic field and let $`ω`$ denote its Teichmuller character. For $`α>1/2`$, we say that an odd prime $`p`$ is partially regular if the eigenspaces of the $`p`$-Sylow subgroup of $`\operatorname{Cl}(K_p)`$ under the Galois action vanish for all characters $`ω^{p-2k}`$ with 

```math
2\le 2k \le \frac{\sqrt{p}}{(\log p)^α}.
```

 Equivalently, $`p\nmid \operatorname{num}(B_{2k})`$ throughout this range. We prove that a density-one subset of primes is partially regular in this sense. By Leopoldt reflection, this yields a partial Vandiver Theorem: for a density-one set of primes $`p`$, the even eigenspaces $`A_p(ω^{2k})`$ vanish for all even $`2k`$ satisfying the inequality above. This result has consequences for Kubota-Leopoldt $`p`$-adic $`L`$-functions, congruences between cusp forms and Eisenstein series, and $`p`$-torsion in algebraic $`K`$-groups. The theorem proving partial regularity for almost all $`p`$ is fully formalized in Lean/Mathlib and was produced automatically by AxiomProver from a natural-language statement of the conjecture.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{chen2026primespartiallyregular,
      title={Almost all primes are partially regular}, 
      author={Evan Chen and Chris Cummins and Ben Eltschig and Dejan Grubisic and Leopold Haller and Letong Hong and Andranik Kurghinyan and Kenny Lau and Hugh Leather and Seewoo Lee and Aram Markosyan and Ken Ono and Manooshree Patel and Gaurang Pendharkar and Vedant Rathi and Alex Schneidman and Volker Seeker and Shubho Sengupta and Ishan Sinha and Jimmy Xin and Jujian Zhang},
      year={2026},
      eprint={2602.05090},
      archivePrefix={arXiv},
      primaryClass={math.NT},
      url={https://arxiv.org/abs/2602.05090}, 
}
```
