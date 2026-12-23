# A guide to the proofs

[Paper](../paper/flat-craig-decision.pdf) · [Source](../paper/flat-craig-decision.tex) · [Overview](../README.md)

The page numbers refer to the 23 December 2026 preprint. The links below point to the corresponding lines of the source.

## Three reading paths

| Question | Read in this order |
| --- | --- |
| How can the search certify failure of every possible separator? | [Algorithm 1](../paper/flat-craig-decision.tex#L226) → [synchronized arcs](../paper/flat-craig-decision.tex#L560) → [the finite test](../paper/flat-craig-decision.tex#L1232) → [termination](../paper/flat-craig-decision.tex#L2442) |
| How can one compute all polynomial relations of an implicitly defined tuple? | [Theorem 11](../paper/flat-craig-decision.tex#L2449) → [Theorem 7](../paper/flat-craig-decision.tex#L1462) → [Algorithm 2](../paper/flat-craig-decision.tex#L2369) → [worked example](../paper/flat-craig-decision.tex#L2502) |
| How much arithmetic can a separation problem encode? | [Two disjoint curves](../paper/flat-craig-decision.tex#L2615) → [the degree measure](../paper/flat-craig-decision.tex#L2711) → [the exact lower bound](../paper/flat-craig-decision.tex#L2725) |

## 1. From infinitely many tests to one certificate

A finite family of polynomials partitions the lifted space by sign. If every sign class misses at least one projection, the union of the classes that meet the first projection separates. If every finite family fails, compactness gives two lifts with the same ordered-field type over the rationals.

Theorem 3 turns this type into two definable arcs. The quantifiers are important. Each polynomial has its own threshold of agreement. A threshold valid for every polynomial at once would force equality of the two real points, since rational boxes separate distinct points.

| Step | Location | What must survive |
| --- | --- | --- |
| Specialize a tuple | [Lemma 2](../paper/flat-craig-decision.tex#L403), p. 5 | The full rational ideal, including the absence of new identities. |
| Construct an implicit chart | [Lemmas G1, G2 and 4](../paper/flat-craig-decision.tex#L501), pp. 6–9 | All identities in the exponential-polynomial kernel and a prescribed finite sign list. |
| Pass to residues | [Lemmas G3, 5 and G4](../paper/flat-craig-decision.tex#L745), pp. 10–11 | A common ordered field with a separate interpretation of each exponential table. |
| Restore the tables | [Lemmas G5 and G6](../paper/flat-craig-decision.tex#L1051), pp. 14–15 | Each side recovers its own equations. The first surviving term of each test has the same sign on both sides. |
| Check the sample | [Proposition 6](../paper/flat-craig-decision.tex#L1244), pp. 16–18 | The sample ideal accounts for exact zeros. A first-order sentence handles arbitrarily high precision. |

In [equation (6)](../paper/flat-craig-decision.tex#L1232), the precision is universally quantified. The two witnesses may depend on it. For any proposed finite separator, one sufficiently high precision settles all its tests simultaneously.

**Which coefficients are allowed?** Every polynomial row and gate input uses rational coefficients in the listed coordinates. Additional definable constants must be named in the prefix. If two coordinates coincide at the sample, the sample ideal forces them to move together. [Section 4.4](../paper/flat-craig-decision.tex#L1368), p. 18, shows how an unrecorded constant would let a purported certificate pass even for the two half-lines separated by $x>0$.

## 2. Where the short-relation bound comes from

Let $a$ be the ordinary coordinates of a regular exponential zero. Theorem 7 takes a rational system and an isolating box as input. If a nonzero integer row annihilates $a$, some such row has sup norm at most

$$
 N=\max\{2,R_*,N_W\}.
$$

The proof studies a minimizing relation space with basis size $R$. The computation of $N$ does not require this space, $R$, or its transverse sample.

| Quantity | Location | Uniformity argument |
| --- | --- | --- |
| $C_z$ | [Lemma 8](../paper/flat-craig-decision.tex#L1505), pp. 20–24 | A search for a finite cover ends by compactness. Each further proper section decreases dimension. |
| $C_B$ | [Lemma A4](../paper/flat-craig-decision.tex#L1856), pp. 24–25 | A degree recurrence bounds constant characters. The unknown row entries occur as scalars in the cuts. |
| $C_{\mathrm{pr}}$ | [Lemma 9](../paper/flat-craig-decision.tex#L1844), pp. 24–27 | Isolated lifts are counted on graphs, and [Lemma A5](../paper/flat-craig-decision.tex#L1983) proves local constancy of the chosen projection. |
| $C_u$ | [Lemma A6](../paper/flat-craig-decision.tex#L2104), pp. 28–29 | One rational grid point avoids exceptional characters and fiber jumps for all candidate descent matrices at once. |
| $R_*$ | [Equation (13)](../paper/flat-craig-decision.tex#L2294), p. 30 | The preceding constants give height and degree bounds for the projection, hence rows of size at most $\sqrt R$ above the threshold. |
| $N_W$ | [End of the descent](../paper/flat-craig-decision.tex#L2369), p. 31 | Rational linear identities on the components of the original algebraic variety cover the zero-dimensional relation-space case. |

The [recursion table](../paper/flat-craig-decision.tex#L1775), pp. 23–24, tracks equation format, height multipliers and the field degree of the chosen coefficients. That last quantity is separate from the degree of the marked sample.

**Why project?** The transverse samples $(0,0,2^{1/m},2)$ have bounded height but degree $m$. In the example on p. 27 the selected projection is just $2$, of degree one. A bound for the whole sample would fail.

**Why is one relation enough?** A relation allows substitution into a regular system with fewer coordinates. If the bounded search finds none, the new coordinates are rationally independent. The resulting rank determines the dimension of the required rational component. Theorem 11 then obtains the point ideal by elimination.

## 3. What the lower bound measures

Section 8 encodes $D_0=2$ and $D_{k+1}=2^{D_k}$ by a linear number of constraints using private variables. With $c_k=2^{1/D_k}$ and $t\ge 1$, the two projections are

$$
 x=c_k t,\qquad x=c_k t+t^{-1}.
$$

The equality $x^{D_k}=2t^{D_k}$ separates them. For lower-degree tests, the largest exponential slope and its leading polynomial coefficient give the same eventual sign on both curves. Every finite Boolean combination therefore fails.

This is an output-degree bound. The paper also states a consequence for binary arithmetic circuits. The complexity of deciding existence alone remains open.

## External inputs

[Section 1.4](../paper/flat-craig-decision.tex#L279) separates the use of the real Schanuel inequality from the use of first-order decidability. The [external verification record](https://math.mit.edu/~drew/schanuel/) concerns the Schanuel development cited in the paper. The arguments for synchronized arcs, short relations and interpolation are given in the manuscript.
