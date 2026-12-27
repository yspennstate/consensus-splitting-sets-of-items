# Four questions on consensus splitting of sets of items

[Paper (PDF)](paper/main.pdf)

Yitzchak Shmalo, December 2026.

Zenodo: https://doi.org/10.5281/zenodo.24793474

Goldberg, Hollender, Igarashi, Manurangsi and Suksompong (Consensus halving for sets of items, Math. Oper. Res. 47
(2022), 3357-3379) studied consensus halving and consensus k-splitting for a set of divisible items and asked several
questions in their concluding section. The paper answers three of them and gives partial answers to the fourth.

- Approximate consensus halving with at most n cut items is PPAD-hard already for separable piecewise-linear concave
  utilities, sums of terms s min(x, b) with b in {1/3, 2/3, 1}.
- For linear utilities and values outside the zero set of a nonzero polynomial, every consensus k-splitting uses at
  least (k-1) min(n, m) cuts, and this many always suffice; so for independent atomless values the minimum number of
  cuts is almost surely (k-1) min(n, m).
- For n agents with independent uniform values, with probability tending to one as the number of items grows there
  is a consensus k-splitting that cuts exactly n items, as conjectured.
- For nonlinear utilities in which every item carries a transform shared by all agents (including CES utilities with
  a common exponent), exact consensus splittings with at most (k-1) rank(A) cuts exist for all target ratios. For
  general continuous monotone utilities the sharp worst-case error in normalized shares is
  D(alpha) = min over nonempty S of || alpha - Unif(S) ||_inf.

- `paper/main.tex`, `paper/main.pdf`: the paper.
- `CREDITS.md`: the earlier results the paper uses.
- `SHA256SUMS`: checksums of the files above.

The proofs use no computation.
