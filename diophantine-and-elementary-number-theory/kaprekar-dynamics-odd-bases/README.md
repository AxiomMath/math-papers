# Four-digit Kaprekar dynamics in odd bases

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Evan Chen, Ken Ono, Richard E. Schwartz, Dinesh S. Thakur | arXiv [2606.20439v3](https://arxiv.org/abs/2606.20439v3) | Jun 18, 2026 | 17 | CC0 1.0 |

## Abstract

Start with four digits, arrange them in both descending and ascending order, subtract, and repeat. This simple process is known as the Kaprekar routine, famous in base ten for sending every nonconstant four-digit string to $`6174`$. We show that in every odd base $`B>3`$, the four-digit Kaprekar map has an unexpectedly rigid structure. After at most three iterations, every nonconstant orbit enters an explicit triangular region $`\mathcal{T}_B`$, and on this region the map is conjugate to projective doubling: 

```math
\{[r],[s]\}\longmapsto \{[2r],[2s]\}.
```

 This gives a complete finite description of all nonconstant terminal cycles, including an explicit formula for their lengths and counts. In particular, the longest terminal cycle has length at most $`(B-1)/2`$, and equality can occur only when $`B`$ is prime. For primes $`p>5`$, equality occurs precisely when the least positive $`m`$ with $`2^m\equiv\pm1\pmod p`$ is $`m=(p-1)/2`$. The results proved here were first formulated by Schwartz and Thakur. As a test case for AI-assisted formal mathematics, AxiomProver produced Lean/mathlib formalizations of these results.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{chen2026fourdigitkaprekardynamicsodd,
      title={Four-digit Kaprekar dynamics in odd bases}, 
      author={Evan Chen and Ken Ono and Richard E. Schwartz and Dinesh S. Thakur},
      year={2026},
      eprint={2606.20439},
      archivePrefix={arXiv},
      primaryClass={math.NT},
      url={https://arxiv.org/abs/2606.20439}, 
}
```
