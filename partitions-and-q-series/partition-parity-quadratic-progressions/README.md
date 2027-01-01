# Parity of the partition function in quadratic progressions

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Ken Ono, Ashvin Swaminathan | arXiv [2509.09553v4](https://arxiv.org/abs/2509.09553v4) | Sep 11, 2025 | 18 | CC0 1.0 |

## Abstract

The parity of the partition function $`p(n)`$ is one of the most stubborn problems in number theory. In 2010, the first author conjectured, for square-free $`1<D\equiv 23\pmod{24}`$, that the values $`p\!\left(\frac{Dm^2+1}{24}\right)`$, as $`m`$ ranges over positive integers with $`(m,6)=1`$, include infinitely many even and infinitely many odd terms. We prove this conjecture. The key new idea is geometric. Logarithmic derivatives of twisted Borcherds products built from Ramanujan's third-order mock theta functions recast the problem in terms of CM points of discriminant $`-D`$ on $`X_0(6)`$. The uniqueness of canonical lifts from characteristic $`2`$ to characteristic zero shows that the CM points supporting the poles remain distinct after reduction modulo $`2`$. This fact, combined with an Eisenstein series comparison and a Galois representation argument, rules out constant parity and gives infinitely many values of each parity. The method applies to the coefficients of analogous generalized twisted Borcherds products. These results imply that 

```math
\#\{0\leq n\leq X: p(n)\text{ is odd}\}\gg\sqrt X,
```

 which is now the best known lower bound for odd values of $`p(n)`$. The algebraic identities at the heart of this paper, as well as the improved lower bound for odd partition numbers, have been formalized in Lean by AxiomProver.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{ono2026paritypartitionfunctionquadratic,
      title={Parity of the partition function in quadratic progressions}, 
      author={Ken Ono and Ashvin Swaminathan},
      year={2026},
      eprint={2509.09553},
      archivePrefix={arXiv},
      primaryClass={math.NT},
      url={https://arxiv.org/abs/2509.09553}, 
}
```
