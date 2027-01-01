# A quadratic form generalization of rational dinv

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Yifeng Huang | arXiv [2604.13238v1](https://arxiv.org/abs/2604.13238v1) | Apr 14, 2026 | 11 | CC BY 4.0 |

## Abstract

We introduce a quadratic form $`Q`$ on the space of functions on the gap poset $`G`$ of the numerical semigroup $`\langle a,b\rangle`$. We prove combinatorially that when evaluated on the indicator function of an upward closed subset $`D`$, this quadratic form precisely recovers the Gorsky--Mazin $`\mathtt{dinv}`$ statistic of $`D`$, viewed as a Young subdiagram of $`G`$. Furthermore, we prove Theorem~1.2 that when evaluated on a pair of subdiagrams of $`G`$, the symmetric bilinear form associated with $`Q`$ is equal to a novel cross-$`\mathtt{dinv}`$ statistic, which is nonnegative. Combining these, we prove the inequality 

```math
Q(\mathbf{n})\geq \dfrac{1}{|G|}\,\|\mathbf{n}\|_\infty^2
```

 if $`\mathbf{n}`$ is a real-valued decreasing function on $`G`$, showing an effective positive definiteness of $`Q`$ on the corresponding cone. Theorem~1.2, the main engine of the paper, was autoformalized in Lean/Mathlib by AxiomProver.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from the arXiv e-print

## BibTeX

```bibtex
@misc{huang2026quadraticformgeneralizationrational,
      title={A quadratic form generalization of rational dinv}, 
      author={Yifeng Huang},
      year={2026},
      eprint={2604.13238},
      archivePrefix={arXiv},
      primaryClass={math.CO},
      url={https://arxiv.org/abs/2604.13238}, 
}
```
