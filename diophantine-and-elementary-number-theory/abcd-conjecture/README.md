# The abc…d-conjecture and beyond

| Authors | Venue | Posted | Pages | License |
|---|---|---|---|---|
| Andrew Granville | Hexagon [2612.06917v2](https://hexagonmath.org/2612.06917v2) | Dec 24, 2026 | 31 | CC BY 4.0 |

## Abstract

Fix integer $`n\ge2`$ and $`\varepsilon\in(0,1)`$. There exists a nonzero homogeneous polynomial $`P=P_{n,\varepsilon}\in\mathbb Q[x_1,\dots,x_n]`$ such that if

```math
a_0+a_1+\cdots+a_n=0
```

in nonzero integers $`a_0,\dots,a_n`$ satisfying  $`\gcd(a_0,\dots,a_n)=1`$ and $`P(a_1,\dots,a_n)\ne0`$  then 

```math
\text{each } \ \ |a_i|  \ll_{n,\varepsilon} \bigg( \prod_{p\mid a_0\cdots a_n}p \bigg)^{1+\varepsilon}.
```

This was more-or-less, a conjecture of Vojta \cite{Vo} though he formulated the exceptional set of solutions (that is, the solutions to $`P=0`$) rather differently. In general it is difficult to identify the polynomial $`P`$, though for $`n=2`$ we may take $`P=1`$, giving the usual $`abc`$-conjecture.

We can avoid the exceptions from the polynomials $`P`$ at the expense of a weaker exponent: If $`a_0+a_1+\cdots+a_n=0`$  in nonzero integers with $`\gcd(a_0,\dots,a_n)=1`$ and no vanishing proper subsum then 

```math
\text{each } \ \ |a_i|  \ll_{n,\varepsilon} \bigg( \prod_{p\mid a_0\cdots a_n}p \bigg)^{\binom n2+\varepsilon}.
```

This was a conjecture of Wooley   \cite{W94}. For $`n=3`$, four terms,   this was a conjecture of Browkin and Brzezi\'nski, and the exponent $`3`$ is best possible in general, though if $`a_0,\dots,a_3`$ are pairwise coprime then we can improve the exponent to $`2+\varepsilon`$.  
We also consider further refinements.  To control points satisfying $`P=0`$ we prove a logarithmic Brownawell--Masser inequality in arbitrary dimension. We prove the extended $`abc`$-conjecture of \cite{G} for four terms, and a slightly weaker form of it for five terms.
 
 As an application we establish a multi-term Fermat's Last theorem:   If $`r+s\geq 3`$ and $`k>3\binom{r+s}3`$ then there are only finitely many non-zero integer solutions to

```math
x_1^k+\dots+x_r^k = y_1^k+\dots+y_s^k
```

where  no proper subsum of the   terms vanishes and $`\gcd(x_1,\dots,x_r,y_1,\dots,y_s)=1`$. Another application is a finiteness criterion for rational points in terms of the lattice width of a Newton polytope.

All of this follows from Vojta's conjecture, which was proved in the December 2026 OpenAI manuscript \cite{OAI}  and its Lean formalization \cite{Lean}. Vojta already observed in 1998 that his conjecture implies the first result above; for the others we combine it with  inequalities in function fields going back to Brownawell and Masser. We explain what the OpenAI proof gives beyond what was implicit in  Vojta's 1998 paper.

The results of this paper were formalized in Lean by AxiomProver \cite{AX}.

## Files

- [`paper.pdf`](paper.pdf): the posted PDF
- [`source/`](source/): the posted source, unpacked from Hexagon

## BibTeX

```bibtex
@misc{hexagon:2612.06917v2,
  title={The $abc\ldots d$-conjecture and beyond},
  author={{Andrew Granville}},
  key={hexagon:2612.06917v2},
  howpublished={Hexagon preprint hexagon:2612.06917v2},
  year={2026},
  note={Contributor credit: Andrew Granville. Text origin: Primarily human-written. All parts of this contribution have been checked and understood by a human},
  url={https://hexagonmath.org/2612.06917v2}
}
```
