# Geometric Proof of the Equivalence Between Leapfrog and Refactorization

A direct projective-geometric proof that the Leapfrog map on pairs of twisted polygons in \(\mathbb{RP}^1\) coincides, on their common open domain, with refactorization for the intersecting supports

\[
J_- = \{-1,0\}, \qquad J_+ = \{0,1\}.
\]

The argument answers the geometric question posed in Open Problem 4 of the 2022 *Advances in Mathematics* paper cited below.

## Paper

**[Geometric Proof of the Equivalence Between Leapfrog and Refactorization](Leapfrog_Geometric_Proof_GitHub_EN.pdf)**  
Case \(J_- = \{-1,0\}\), \(J_+ = \{0,1\}\)  
17 December 2026 · 8 pages

## Main result

For two twisted polygons \((S^-,S)\) with the same projective monodromy, the refactorization equation determines the same projective output \(S^+\) as the Leapfrog rule on the common generic domain.

At every index, \(S_i^+\) is the image of \(S_i^-\) under the unique projective involution that fixes \(S_i\) and exchanges \(S_{i-1}\) with \(S_{i+1}\). Conversely, this geometric rule recovers the complete operator identity.

## What is proved

- rowwise existence and uniqueness up to scale for the refactorization system;
- recovery of the Leapfrog involution from a single extreme coefficient;
- a homogeneous determinant identity valid when individual coefficients vanish;
- the reverse implication by annihilation and adjacent linear independence;
- invariance under changes of lifts and projective coordinates;
- compatibility with general projective monodromy;
- preservation of the original vertex indices, with no hidden cyclic shift;
- a precise generic domain and an exact rational witness.

The proof is direct: it does not invoke a general refactorization theorem to identify the map.

## Scope

The theorem is a one-step equivalence on the stated common open domain. Iteration requires the domain conditions to be checked again for the new pair of polygons.

## Repository contents

- `Leapfrog_Geometric_Proof_GitHub_EN.pdf` — complete manuscript;
- `LICENSE` — Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International.

## References

1. *Advances in Mathematics* **404** (2022), Article 108476 — Theorem 4.1, Remark 4.7 and Open Problem 4.  
   https://doi.org/10.1016/j.aim.2022.108476
2. *Advances in Mathematics* **300** (2016), 390–450 — Theorem 5.13, equation (5.14).  
   https://doi.org/10.1016/j.aim.2016.03.023
3. *Electronic Research Announcements in Mathematical Sciences* **19** (2012), 1–17 — Theorem 5.5, equation (14).  
   https://doi.org/10.3934/era.2012.19.1

## License

This manuscript is released under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](LICENSE) license.
