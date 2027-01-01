# ABC implies that Ramanujan's tau function misses almost all primes

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| David Kurniadi Angdinata, Evan Chen, Chris Cummins, Ben Eltschig, Dejan Grubisic, Leopold Haller, Letong Hong, Andranik Kurghinyan, Kenny Lau, Hugh Leather, Seewoo Lee, Simon Mahns, Aram H. Markosyan, Rithikesh Muddana, Ken Ono, Manooshree Patel, Gaurang Pendharkar, Vedant Rathi, Alex Schneidman, Volker Seeker, Shubho Sengupta, Ishan Sinha, Jimmy Xin, Jujian Zhang | arXiv [2603.29970v3](https://arxiv.org/abs/2603.29970v3) | Mar 31, 2026 | 12 | CC BY 4.0 |

## Abstract

Lehmer conjectured that Ramanujan's tau-function never vanishes. In a related direction, a folklore conjecture asserts that infinitely many primes arise as absolute values of Ramanujan's tau-function. Recently, Xiong showed that these prime values form a subset of the primes with density at most $`2/11`$. Assuming the $`abc`$ Conjecture, we prove the stronger upper bound 

```math
S(X):=\#\{\ell\le X:\ \ell\ \text{prime and } |τ(n)|=\ell \text{ for some } n\ge 1\} = O(X^{13/22}),
```

 which implies that Ramanujan's tau-function misses a density 1 subset of the primes. We give a heuristic suggesting that $`S(X)`$ should nevertheless be infinite, with predicted order of magnitude 

```math
S(X)\asymp \frac{C X^{\frac{1}{11}}}{(\log X)^2}.
```

 The main engine in this note was formalized and produced automatically in Lean/Mathlib by AxiomProver from a natural-language statement of the problem.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{angdinata2026abcimpliesramanujanstau,
      title={ABC implies that Ramanujan's tau function misses almost all primes}, 
      author={David Kurniadi Angdinata and Evan Chen and Chris Cummins and Ben Eltschig and Dejan Grubisic and Leopold Haller and Letong Hong and Andranik Kurghinyan and Kenny Lau and Hugh Leather and Seewoo Lee and Simon Mahns and Aram H. Markosyan and Rithikesh Muddana and Ken Ono and Manooshree Patel and Gaurang Pendharkar and Vedant Rathi and Alex Schneidman and Volker Seeker and Shubho Sengupta and Ishan Sinha and Jimmy Xin and Jujian Zhang},
      year={2026},
      eprint={2603.29970},
      archivePrefix={arXiv},
      primaryClass={math.NT},
      url={https://arxiv.org/abs/2603.29970}, 
}
```
