# Changes from orig.tex to main.tex

## Results, before → after

| Result | Before | After | Where |
|---|---|---|---|
| Lower log density of {X : N(X) ≥ X^{R − c/log log X}}, R = (1+√5)/4 | ≥ d_* = μ/(1+φμ) = 0.06524758… | ≥ (23−8√5)/33 = 0.15489261… | Abstract; Thm 1.1 (1.3); proof in §8 |
| Density for X^{0.809} (abstract and intro) | > 6.5% | > 15% (d(0.809) > 0.1552) | Abstract; §1.1 |
| Lower log density of {X : N(X) ≥ X^ρ}, 3/4 < ρ < R | ≥ d_* (via ρ < R − c/log log X) | ≥ d(ρ) (explicit formula); d(4/5) = 3/10, d(0.79) = 50/129 | New Thm 1.2; proof in §8 |
| Lower mean A(r) | > 0.79059 | > 0.790739 | Thm 1.3 (1.4); proof in §10.3 |
| A(r) when Λ ≤ 49/60 | ≥ 2160583/2700000 = 0.8002159… | > 0.800657 | Thm 1.3 (1.5); §10.3 |
| Dichotomy | Λ > 49/60 or A(r) > 4/5 | Λ > 0.8173 or A(r) > 4/5 | Thm 1.3 and the text after it; §10.3 |
| Comparisons H (Thms 1.4, 2.1) | density d_* | d_* in general; (23−8√5)/33 and d(ρ) when the multipliers of each comparison have rational-square quotients (e.g. {1}, {1,25}) | Thms 1.4, 2.1; Cor. on parity patterns |
| Figure | only Fig. 1 (λ, Λ) | new Fig. 2: intercepts (R−3/4)/R = 0.072949… (monotonicity) and (R−3/4)/(R−1/2) = 1−R = 0.190983… (interval lemma) | §8 |

Unchanged: the uniform bound, (1.2) Λ ≥ 1/2 + 1/(4λ), A(log r) ≥ log√(5/8), A(r₀) ≥ R, and Theorem 1.5.

The two values in the notes, 0.15489261… and (23−8√5)/33, are the same number. Exact algebra: β_R = 1−R and d₂(R) = (17−20R)/(15−12R) = (23−8√5)/33.

## New material

- **Lemma 8.1 (covering lemma).** The rising-sun argument formerly inside the proof in §8, now stated and proved as a lemma.
- **Proposition 8.2.** Two coverings giving the lower density max{β/(1+Ψβ), d₂}. This is the "covering argument applied twice" from the notes.
- **Lemma 8.3.** If the multipliers of each comparison have rational-square quotients, then all shifts in J_F share one squarefree part.
- **§8 frequency proofs.**
  - General case: Prop. 7.1 plus monotonicity, giving d_* as before.
  - Square-class case: Lemma 9.3 plus Prop. 8.2, giving d(ρ) and (23−8√5)/33.
- **Lemma 9.2, generalized in place.**
  - Covers restricted data with a common squarefree part c, as well as F = {1}.
  - Column (Bt+u²)/J in a residue class mod 6JM; all positive jBℓ − v².
  - U in [S/(log Z)^{C₄}, S] and Z^{1/2−x}/4 ≤ B ≤ Z^x.
  - Character estimate extended to h ≤ Z²; the partial-summation step is now written out.
- **Lemma 9.3 (interval lemma, new §9.4).** Gives log H(Z^w) ≥ (w/2 + g_ρ(u₀) − 8η) log Z for all w in [u₀, 2ρ]. It uses Prop. 7.1's proof through (7.2), Thm 4.1 (4.6) and Lemma 6.1, via that proof.
- **§10.3, replaced.**
  - Rule (10.5) on the mean scale.
  - Inequalities (10.7)–(10.9).
  - Bound (10.10), the notes' (*).
  - The t-scale gain κ₂ (the notes' k₊).
  - Exact-arithmetic cell evaluation with a table of sums.
- **§10.2.** Now only proves A(log r), with Φ = identity. The old exponential case and the old §10.3 (A = 0.7989, J = 0.8065) are removed.

## Verification

- `VerifyIntervalRefinements.py` passes.
- An independent check (sympy and mpmath quadrature) reproduces:
  - d(ρ) at all six table points;
  - (23−8√5)/33;
  - the integrals 0.7907397, 0.8006581 and 0.8000051, which lie above the rigorous cell sums;
  - all side conditions (m_L < x_L < R, b_L ≤ 0, branch of u_L).
- An independent referee checked every new statement and proof line by line. Its first pass found one gap (§10.3 applied Lemma 9.3 to "F = {1}" without going through the restricted data of Lemma 2.2) and several minor items; all are fixed. On the second pass the referee signed off.

## From the notes, not implemented or changed

- **Improved density for general families.** Not implemented. Lemma 9.2 needs sieve dimension 1/2, which requires all shifts j ∈ J_F to share a squarefree part. The notes assert this for every family, but it fails when a comparison mixes square classes (e.g. F = {29,149}). Such families keep d_*.
- **Notes' (*)-only values** (0.790737 and 0.800638, and the 0.81728 dichotomy). Superseded, because both refinements were implemented: 0.790739, 0.800657, and 0.8173.
- **The draft's 0.790734 / 0.800636.** Superseded by the stronger values above.
- **Retitling, external citation of this paper, the "AI assistance" and "archive the code" suggestions, the Liuquan Wang citation.** Not applied. Wang is already cited, and retitling was not needed.
- **Declaration section.** It still says AxiomProver "has formalized the results in this paper in Lean". The new results (Thm 1.2, the new constants, Lemmas 8.1–8.3 and 9.3, generalized Lemma 9.2, §10.3) are not formalized. This sentence needs the author's attention.
