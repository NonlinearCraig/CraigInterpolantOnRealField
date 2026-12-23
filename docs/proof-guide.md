# A guide to the proofs

[Paper](../paper/flat-craig-decision.pdf) · [Source](../paper/flat-craig-decision.tex) · [Overview](../README.md)

The page numbers refer to the included 52-page preprint of 24 December 2026. The links below point to the corresponding lines of the source.

## Reading paths

| Question | Read in this order |
| --- | --- |
| How can one certify the failure of all flat separators? | [Algorithm 1](../paper/flat-craig-decision.tex#L234) → [synchronized arcs](../paper/flat-craig-decision.tex#L652) → [the finite test](../paper/flat-craig-decision.tex#L1324) → [termination](../paper/flat-craig-decision.tex#L2645) |
| How can one compute all polynomial relations of an implicitly defined tuple? | [Theorem 11](../paper/flat-craig-decision.tex#L2541) → [Theorem 7](../paper/flat-craig-decision.tex#L1554) → [Algorithm 2](../paper/flat-craig-decision.tex#L2461) → [worked example](../paper/flat-craig-decision.tex#L2594) |
| How much arithmetic can a separation problem encode? | [Two disjoint curves](../paper/flat-craig-decision.tex#L2707) → [the degree measure](../paper/flat-craig-decision.tex#L2803) → [the exact lower bound](../paper/flat-craig-decision.tex#L2818) |
| How does a bound on argument degree change decidability? | [Monomial lift](../paper/flat-craig-decision.tex#L297) → [seven-variable reduction](../paper/flat-craig-decision.tex#L3172) → [no computable bound](../paper/flat-craig-decision.tex#L3674) |
| What happens on the line? | [Contact points](../paper/flat-craig-decision.tex#L2940) → [finite tests at each depth](../paper/flat-craig-decision.tex#L2979) → [Theorem 15(i)](../paper/flat-craig-decision.tex#L2917) |

## 1. From infinitely many tests to one certificate

[Theorem 1](../paper/flat-craig-decision.tex#L163) gives the three possible outcomes of the decision procedure. [Algorithm 1](../paper/flat-craig-decision.tex#L234), p. 3, first detects a common point and then alternates the search for a separator with the search for a certificate of nonseparation.

A finite family of polynomials partitions the lifted space by sign. If every sign class misses at least one projection, the union of the classes that meet the first projection separates. If every finite family fails, compactness gives two lifts with the same ordered-field type over the rationals.

Theorem 3 turns this type into two definable arcs. The quantifiers are important. Each polynomial has its own threshold of agreement. A threshold valid for every polynomial at once would force equality of the two real points, since rational boxes separate distinct points.

| Step | Location | What must survive |
| --- | --- | --- |
| Specialize a tuple | [Lemma 2](../paper/flat-craig-decision.tex#L495), p. 6 | The full rational ideal, including the absence of new identities. |
| Construct an implicit chart | [Lemmas G1, G2 and 4](../paper/flat-craig-decision.tex#L593), pp. 8–11 | All identities in the exponential-polynomial kernel and a prescribed finite sign list. |
| Pass to residues | [Lemmas G3, 5 and G4](../paper/flat-craig-decision.tex#L837), pp. 11–12 | A common ordered field with a separate interpretation of each exponential table. |
| Restore the tables | [Lemmas G5 and G6](../paper/flat-craig-decision.tex#L1143), pp. 15–16 | Each side recovers its own equations. The first surviving term of each test has the same sign on both sides. |
| Check the sample | [Proposition 6](../paper/flat-craig-decision.tex#L1336), pp. 17–19 | The sample ideal accounts for exact zeros. A first-order sentence handles arbitrarily high precision. |

In [equation (6)](../paper/flat-craig-decision.tex#L1324), the precision is universally quantified. The two witnesses may depend on it. For any proposed finite separator, one sufficiently high precision settles all its tests simultaneously.

**Which coefficients are allowed?** Every polynomial row and gate input uses rational coefficients in the listed coordinates. Additional definable constants must be named in the prefix. If two coordinates coincide at the sample, the sample ideal forces them to move together. [Section 4.4](../paper/flat-craig-decision.tex#L1460), p. 19, shows how an unrecorded constant would let a purported certificate pass even for the two half-lines separated by $x>0$.

## 2. Where the short-relation bound comes from

Let $a$ be the ordinary coordinates of a regular exponential zero. Theorem 7 takes a rational system and an isolating box as input. If a nonzero integer row annihilates $a$, some such row has sup norm at most

$$
 N=\max\{2,R_*,N_W\}.
$$

The proof studies a minimizing relation space with basis size $R$. The computation of $N$ does not require this space, $R$, or its transverse sample.

| Quantity | Location | Uniformity argument |
| --- | --- | --- |
| $C_z$ | [Lemma 8](../paper/flat-craig-decision.tex#L1597), pp. 21–25 | A search for a finite cover ends by compactness. Each further proper section decreases dimension. |
| $C_B$ | [Lemma A4](../paper/flat-craig-decision.tex#L1948), p. 26 | A degree recurrence bounds constant characters. The unknown row entries occur as scalars in the cuts. |
| $C_{\mathrm{pr}}$ | [Lemma 9](../paper/flat-craig-decision.tex#L1936), pp. 25–29 | Isolated lifts are counted on graphs, and [Lemma A5](../paper/flat-craig-decision.tex#L2075) proves local constancy of the chosen projection. |
| $C_u$ | [Lemma A6](../paper/flat-craig-decision.tex#L2196), pp. 29–30 | One rational grid point avoids exceptional characters and fiber jumps for all candidate descent matrices at once. |
| $R_*$ | [Equation (13)](../paper/flat-craig-decision.tex#L2386), p. 31 | The preceding constants give height and degree bounds for the projection, hence rows of size at most $\sqrt R$ above the threshold. |
| $N_W$ | [End of the descent](../paper/flat-craig-decision.tex#L2461), p. 32 | Rational linear identities on the components of the original algebraic variety cover the zero-dimensional relation-space case. |

The [recursion table](../paper/flat-craig-decision.tex#L1867), p. 25, tracks equation format, height multipliers and the field degree of the chosen coefficients. That last quantity is separate from the degree of the marked sample.

**Why project?** The transverse samples $(0,0,2^{1/m},2)$ have bounded height but degree $m$. In the example on p. 29 the selected projection is just $2$, of degree one. A bound for the whole sample would fail.

**Why is one relation enough?** A relation allows substitution into a regular system with fewer coordinates. If the bounded search finds none, the new coordinates are rationally independent. The resulting rank determines the dimension of the required rational component. Theorem 11 then obtains the point ideal by elimination.

## 3. The outer degree of a flat test

Section 8 encodes $D_0=2$ and $D_{k+1}=2^{D_k}$ by a linear number of constraints using private variables. With $c_k=2^{1/D_k}$ and $t\ge 1$, the two projections are

$$
 x=c_k t,\qquad x=c_k t+t^{-1}.
$$

The equality $x^{D_k}=2t^{D_k}$ separates them. For lower-degree tests, the largest exponential slope and its leading polynomial coefficient give the same eventual sign on both curves. Every finite Boolean combination therefore fails.

[Theorem 14](../paper/flat-craig-decision.tex#L2818), pp. 37–38, measures the degree of the outer polynomial in $(e,t,x,\exp t,\exp x)$. Even with shared subexpressions this gives a lower bound on the number of multiplication gates. The complexity of deciding **flat** existence remains a separate question.

## 4. Computing minimum depth on the line

[Theorem 15(i)](../paper/flat-craig-decision.tex#L2917), pp. 39–42, allows arbitrary finite nesting. The input projections need not be bounded. After ruling out intersection, list the finitely many points of $C=\overline P\cap\overline Q$. At each $c\in C$ let $\ell(c)$ be the least depth at which a term vanishing at $c$ is not identically zero. Use $\infty$ if none exists.

- **Necessity.** Below $\ell(c)$ every test is identically zero or has locally constant nonzero sign near $c$. Each finite formula is therefore constant on a neighborhood meeting both sides.
- **Construction.** If a witnessing term has a zero of order $m$, its derivative of order $m-1$ has a simple zero at $c$. Differentiation preserves exponential depth. The sign distinguishes the two sides and the point. Finitely many rational cuts handle the remaining pieces.
- **Termination.** [Lemma 16](../paper/flat-craig-decision.tex#L2979), pp. 39–41, computes finite lists of tests. A common denominator controls the rational powers that enter the finite calculation. After the accessible rational subspace stabilizes, the last list controls all higher depths.

The global minimum is $\max_{c\in C}\ell(c)$, with zero for an empty contact set. The cut at $\log\log 2$ requires depth two. The cut at $\log 2+\log 3\,\log 5$ admits no separator of any finite depth.

## 5. Why seven shared variables suffice

[Equation (19)](../paper/flat-craig-decision.tex#L3176), p. 42, relates machine halting to two existence questions. A halting run yields a single comparison at depth one. A nonhalting run precludes every formula of every finite depth. The two directions together give undecidability for every fixed positive depth bound and for arbitrary finite nesting.

| Step | Location | Point to check |
| --- | --- | --- |
| Compare two perturbed values | [Lemma 17](../paper/flat-craig-decision.tex#L3192), pp. 42–44 | Equal scales are combined exactly. The group comparison for a new exponential uses only previous expansions. |
| Encode the run | [Lemma 18](../paper/flat-craig-decision.tex#L3351), p. 44 | Taylor coefficients encode edge weights. Entire functions give absolute summability, so the balance equations cannot lose a unit of flow at infinity. |
| Record the equations | [Lemma 19](../paper/flat-craig-decision.tex#L3424), p. 45 | Values and first derivatives at interpolation nodes enforce the branch equations and normalization. |
| Supply seven coordinates | [Section 10.4](../paper/flat-craig-decision.tex#L3442) and [Lemma 20](../paper/flat-craig-decision.tex#L3522), pp. 45–47 | Congruences modulo cubes lift the required polynomial. The perturbed coordinate replaces the seventh polynomial coordinate. |
| Build the two inputs | [Equation (28)](../paper/flat-craig-decision.tex#L3560), p. 47 | Each side uses a single private variable after clearing positive denominators. The two projections are disjoint and unbounded. |
| Separate in the halting case | [Equation (31)](../paper/flat-craig-decision.tex#L3614), p. 48 | A Taylor correction bounds the error over the entire domain and leaves the only exponential argument unchanged. |
| Rule out all depths | [Section 10.7](../paper/flat-craig-decision.tex#L3626), p. 48 | After one parameter specialization, each candidate formula agrees on a pair of actual points. The threshold may depend on the formula. |

## 6. Why there is no computable stopping degree

[Corollary 1.1](../paper/flat-craig-decision.tex#L297), p. 3, explains why the flat decision algorithm is useful beyond affine arguments. For a given $d\ge1$, adjoining every monomial of degree $2$ through $d$ gives $\binom{n+d}{d}-1$ shared coordinates in total. The same graph equations are imposed on both inputs. Lifting and substituting back preserve the two separation implications. The number of coordinates can grow with $d$, so the proof uses the uniformity in [Theorem 1](../paper/flat-craig-decision.tex#L163).

[Corollary 21](../paper/flat-craig-decision.tex#L3674), p. 49, concerns the degree **inside** an exponential. On the reduction family the test for each $d$ is a rational linear system. In [equation (32)](../paper/flat-craig-decision.tex#L3677), substitute the unperturbed center $J$ before differentiating with respect to $t$. The columns are the coefficients of the resulting derivatives for all monomials of degree at most $d$.

A total computable function bounding the degree needed on every positive instance would let us run this finite test once and decide halting. The [run length bound](../paper/flat-craig-decision.tex#L3730) makes the link explicit. For a program with $b$ instructions whose initial address carries an instruction, a successful test guarantees termination within $b\binom{d+3}{2}$ steps.

## External inputs

[Section 1.5](../paper/flat-craig-decision.tex#L367), pp. 4–5, explains how the flat algorithm, point ideals and the one-variable algorithm use the real Schanuel inequality. The [external verification record](https://math.mit.edu/~drew/schanuel/) concerns the Schanuel statement cited in the paper. The seven-variable reduction and the proof of Corollary 21 use neither that inequality nor first-order decidability of the real exponential field.
