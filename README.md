# Alext512's Research Lab

An independent, human-directed AI research laboratory in mathematics and computer science.

**Founder and Research Director** · [alext512](https://github.com/alext512)

[Formal Languages and Combinatorics](#formal-languages-and-combinatorics) · [Word Separation](#word-separation) · [Combinatorial Number Theory](#combinatorial-number-theory) · [BibTeX catalogue](CITATION.bib) · [Publication practices](#publication-practices)

## Formal Languages and Combinatorics

### [Primitive words at every fixed separator count](https://projectdiderot.com/papers/83a4d7f7-a099-4a68-acd7-47d37873566b)

For each positive integer *n*, the paper gives a context-free grammar for primitive binary words that begin with A and contain exactly *n* copies of A. The construction also gives a grammar for a more general problem on signed lists.

19 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/83a4d7f7-a099-4a68-acd7-47d37873566b) · [PDF](https://github.com/alext512/primitive-words-fixed-count/blob/f49f13eb042eea96c8adcfc42cf3ceac4fb79702/paper/primitive-words-fixed-count.pdf) · [Lean 4 proofs and verification](https://github.com/alext512/primitive-words-fixed-count/tree/f49f13eb042eea96c8adcfc42cf3ceac4fb79702/lean) · [Repository](https://github.com/alext512/primitive-words-fixed-count)

## Word Separation

The [Word Separation project](https://github.com/alext512/word-separation-notes) asks how many states an automaton needs to accept one word and reject another.

### [Superpolylogarithmic lower bounds for nondeterministic word separation](https://projectdiderot.com/papers/0fe4f54d-47ee-458a-80a8-12151476b6a9)

For every sufficiently large length $L$, one pair with matching bit counts needs at least $\exp(c(\log L/\log\log L)^{1/4})$ states in either NFA direction, with arbitrary transitions and unrestricted paths. This improves the numerical bound in *Short identities for relations* beyond every fixed power of $\log L$. The transfer from permutations to relations is unconditional. The rate uses Xu and Regan’s classification-dependent permutation estimate. The sharp growth remains open. Written proof and four finite checks.

21 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/0fe4f54d-47ee-458a-80a8-12151476b6a9) · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.8.0/Superpolylogarithmic-lower-bounds-for-nondeterministic-word-separation.pdf) · [Editable text](https://github.com/alext512/word-separation-notes/blob/v1.8.0/Superpolylogarithmic-lower-bounds-for-nondeterministic-word-separation.md) · [Reproducible checks](https://github.com/alext512/word-separation-notes/tree/v1.8.0/checks/traces) · [Release v1.8.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.8.0)

### [Short identities for relations and the cost of NFA separation](https://projectdiderot.com/papers/17d04487-6655-4c59-8109-8fa12bebe9a4)

Can guessing always separate two known binary words with logarithmically many states? For every sufficiently large length $L$, one pair with matching bit counts needs at least order $`(\log L)^2/\log\log L`$ states in either direction, even with arbitrary transition relations. This improves the earlier logarithmic lower bound and removes the path restriction from the lower bound in the ambiguity paper. The numerical rate uses Xu and Regan’s Theorem 1.2. A weaker result avoiding the classification of finite simple groups also rules out logarithmic size. The sharp rate remains open. Written proof and four finite checks.

21 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/17d04487-6655-4c59-8109-8fa12bebe9a4) · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.5.0/Short-identities-for-relations-and-the-cost-of-NFA-separation.pdf) · [Editable text](https://github.com/alext512/word-separation-notes/blob/v1.5.0/Short-identities-for-relations-and-the-cost-of-NFA-separation.md) · [Reproducible checks](https://github.com/alext512/word-separation-notes/tree/v1.5.0/checks/relations) · [Release v1.5.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.5.0)

### [Two small NFAs and the cost of deterministic separation](https://github.com/alext512/word-separation-notes/blob/v1.6.0/Two-small-NFAs-and-the-cost-of-deterministic-separation.pdf)

How much can guessing save when both answers must be cheap? For every sufficiently large budget $q$ and every length above a threshold depending on $q$, both directed NFA minima are exactly $q$ on one pair, while a complete deterministic separator needs nearly $2^q$ states. The two tables exchange the bits. A separate construction with one shared table and different final states attains a quarter of that scale. The leading fraction sharpens the exponential separation obtained by reversing words. The optimal ratio as a function of length alone remains open. Written proofs and six finite checks. The strongest length estimate uses classification-dependent group theory.

21 December 2026 · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.6.0/Two-small-NFAs-and-the-cost-of-deterministic-separation.pdf) · [Editable text](https://github.com/alext512/word-separation-notes/blob/v1.6.0/Two-small-NFAs-and-the-cost-of-deterministic-separation.md) · [Reproducible checks](https://github.com/alext512/word-separation-notes/tree/v1.6.0/checks/paired) · [Release v1.6.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.6.0)

### [The power of ambiguity in binary word separation](https://projectdiderot.com/papers/17ad9e6c-65fc-4af2-b574-1b119e58663f)

If only two answers are prescribed, can limiting the number of accepting paths still be costly? For every sufficiently large $q$ and every length above a threshold depending on $q$, one decision costs exactly $q$ unrestricted NFA states and at least $(1-o(1))2^q$ under polynomial ambiguity. On another pair both unrestricted decisions fit on one table with at most $q$ states, while each restricted direction costs at least $(1-o(1))2^{q-2}$. Version 2 includes Lean proofs of all six statements. The lower bound at every sufficiently large length uses a sufficient identity estimate proved without classification data. A [separate paper](https://github.com/alext512/word-separation-notes/releases/tag/v1.5.0) removed the path restriction from that lower bound. Its proof remains outside this verification.

21 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/17ad9e6c-65fc-4af2-b574-1b119e58663f) · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.7.0/The-power-of-ambiguity-in-binary-word-separation.pdf) · [Lean proof](https://github.com/alext512/word-separation-notes/tree/v1.7.0/lean/ambiguity) · [Python checks](https://github.com/alext512/word-separation-notes/tree/v1.7.0/checks/ambiguity) · [Release v1.7.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.7.0)

### [Boolean identities and common returns](https://projectdiderot.com/papers/849a3760-7e4c-4535-ba8b-06f0b5d4b5da)

For every sufficiently large length, one pair of binary words is hard to separate in either direction with a nondeterministic automaton. The second edition raises the leading coefficient in the lower bound from about 1.03904 to 1.13459. This edition includes finite Python checks and has no Lean verification.

19 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/849a3760-7e4c-4535-ba8b-06f0b5d4b5da) · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.3.0/Boolean-identities-and-common-returns.pdf) · [Python checks](https://github.com/alext512/word-separation-notes/tree/v1.3.0/checks) · [Release v1.3.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.3.0)

### [Separating words before and after reversal](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-before-and-after-reversal.pdf)

Some word pairs are hard to distinguish from left to right and easy to distinguish in reverse. Lean verifies the elementary bound. **The stronger bound is conditional** on classification data for finite nonabelian simple groups.

19 December 2026 · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-before-and-after-reversal.pdf) · [Lean 4 proofs and assumptions](https://github.com/alext512/word-separation-notes/tree/v1.2.0/lean/reversal) · [Supplement v1.2.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.2.0)

### [Separating words by a test on the last gap](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-by-a-test-on-the-last-gap.pdf)

Comparing gaps between occurrences of a short pattern reduces the logarithmic exponent in a deterministic separation bound from 8 to 19/4. The Lean supplement verifies the bound.

19 December 2026 · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-by-a-test-on-the-last-gap.pdf) · [Lean 4 proofs](https://github.com/alext512/word-separation-notes/tree/v1.2.0/lean/last-gap) · [Supplement v1.2.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.2.0)

## Combinatorial Number Theory

The [Littlewood polynomials series](https://github.com/alext512/littlewood-polynomials/tree/v1.17.0) studies how to split consecutive integers into two sets with equal size, equal sums, equal sums of squares and so on. [GitHub v1.17.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.17.0) adds the second edition of Paper XII with Lean proofs of Theorems 1–5. [A worked example](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/GUIDE.md) introduces the problem. The [Lean proof guide](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/lean/README.md) lists the statements checked for each paper. The original papers present the general asymptotic arguments in writing. The [companion to III](https://projectdiderot.com/papers/ce42b40a-e657-4cda-a311-08076bc832f4) disproves the Symmetry Conjecture in Lean.

### [I. High-order zeros of Littlewood polynomials at one](https://projectdiderot.com/papers/0d719b89-81f3-438d-890a-cab568874f9a)

Two divisibility tests bound the maximum number of matching power sums at length $n$. When the bound is positive, the maximum attains it up to relative error $O(\log\log n/\log n)$ as $n$ grows. Lean verifies the interpolation step and a phase argument under explicit hypotheses.

19 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/0d719b89-81f3-438d-890a-cab568874f9a) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/order/maximum-order.pdf) · [Lean 4 proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/lean/OrderInterpolation) · [Finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/order)

### [II. Littlewood polynomials of least length for a prescribed order at one](https://projectdiderot.com/papers/97585bde-7aa1-45cc-bf73-373cc578a49e)

How short can the interval be if the first $k$ power sums must agree, starting at degree zero? For the minimum $N(k)$ and a computable lower bound $L(k)$ from odd prime powers, the limit points of $N(k)/(kL(k))$ form exactly $[0,2]$. Every point occurs along a sequence of orders for which the paper gives the exact minimum. Lean verifies arithmetic tests and the deduction of minimality from stated assumptions, including the existence of a suitable partition.

19 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/97585bde-7aa1-45cc-bf73-373cc578a49e) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/minimum/least-length.pdf) · [Lean 4 proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/lean/ForcedLength) · [Finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/minimum)

### [III. When equal-moment partitions cannot be symmetric](https://projectdiderot.com/papers/50df3b76-709b-4fe2-aec9-4fb5de3b0372)

At some lengths, imposing reflection symmetry rules out every partition attaining the maximum number of matching moments. This disproves the Symmetry Conjecture of Buhler, Golan, Pratt and Wagon. Lean verifies the upper bound and the obstruction to symmetry. The written proof establishes that a partition attains the bound. The [companion](https://projectdiderot.com/papers/ce42b40a-e657-4cda-a311-08076bc832f4) proves existence in Lean for a different family of lengths.

19 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/50df3b76-709b-4fe2-aec9-4fb5de3b0372) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/reflection/reflection.pdf) · [Lean 4 proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/lean/SymmetryObstruction) · [Finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/reflection)

### [IV. Sharp thresholds for equal-moment partitions](https://projectdiderot.com/papers/86622ea5-208c-4d73-a498-ec090d6a2b99)

For a prescribed number of matching moments, the paper estimates the last admissible length where a partition fails to exist. For $k\ge6$, Lean verifies the optimization modulo nine using the largest absolute class sum. It also checks the sum of absolute values for $k\equiv1,3\bmod 6$. The existence and asymptotic arguments are written proofs.

19 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/86622ea5-208c-4d73-a498-ec090d6a2b99) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/threshold/thresholds.pdf) · [Lean 4 proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/lean/ProfileMinima) · [Finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/threshold)

### [Companion to III. Effective counterexamples to symmetry for Littlewood polynomials](https://projectdiderot.com/papers/ce42b40a-e657-4cda-a311-08076bc832f4)

[The Lean proof](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/lean/SymmetryFailure/Symmetry/Original.lean#L32-L53) disproves both formulations of the Symmetry Conjecture. For infinitely many lengths, it proves that a sign sequence attains the maximum order of vanishing at 1, that this order is even and that every maximizer breaks reflection symmetry.

Lean also proves that at least $cX/\log X$ lengths up to $X$ have this property for a fixed $c>0$ and all sufficiently large $X$. At each constructed length $n$, the sums of signs in residue classes modulo 29 follow four equally frequent patterns. Each occurs in at least $2^{\lfloor n/8\rfloor}$ maximizing sequences.

The paper also specifies an 87-digit length with maximum order 1,628. Lean verifies the upper bound and rules out symmetry at this order. The proof that signs attain it uses the written argument and two exact polynomial calculations.

20 December 2026 · [Paper · Diderot v1](https://projectdiderot.com/papers/ce42b40a-e657-4cda-a311-08076bc832f4) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/companion/counterexample.pdf) · [Lean 4 proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/lean/SymmetryFailure) · [Finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/companion) · [GitHub v1.8.1](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1)

### [V. Reflection at the shortest length for Littlewood polynomials](https://projectdiderot.com/papers/3680587d-08b3-4212-8bc4-e345156a55dc)

For 1,093 even orders of vanishing at one, requiring a palindrome doubles the shortest length. In a separate interval of 29,791 consecutive orders, even allowing either reflection and higher orders raises the minimum from $3B$ to $4B$ for an explicit $B$. Version 2 includes Lean proofs of both comparisons, a table for 893,730 requests and a realization theorem with prescribed signs.

21 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/3680587d-08b3-4212-8bc4-e345156a55dc) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/shortest-reflection/shortest-reflection.pdf) · [Lean proof](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/shortest-reflection/lean/Full) · [Source and finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/shortest-reflection) · [Release v1.8.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.8.1)

### [VI. An arithmetic test for Littlewood orders](https://projectdiderot.com/papers/68d96db0-d8d2-4741-b381-b03435c52616)

For sufficiently large lengths, the outer test is necessary for order at least $k$ and the inner test suffices for order exactly $k$. At most $X^{1/8+o(1)}$ lengths through $X$ have a gap for at least one combination of order and reflection rule. Version 2 includes Lean proofs of both theorems and the count in each successful class.

21 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/68d96db0-d8d2-4741-b381-b03435c52616) · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/arithmetic-test/arithmetic-test.pdf) · [Lean proof](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/arithmetic-test/lean/Full) · [Source and finite checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/arithmetic-test) · [Release v1.8.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.8.1)

### [VII. Computing individual signs of high-order Littlewood polynomials](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/individual-signs/individual-signs.pdf)

Can we read one sign without constructing the whole word? For $2^{v_2(n)}>k$ and $n\ge S E^{240}$ with $S,E$ defined in §1, an algorithm gives any requested sign of a length-$n$ word of exact order $k$, with the prescribed reflection or neither symmetry. Its bit cost is polynomial in the numerical order $k$ and $\log n$, including setup. The construction complements the feasibility test in VI. Failure of the size condition alone leaves feasibility undecided. The paper includes written proofs, four reproducible checks and Lean proofs for finite moment identities under explicit hypotheses.

First published 21 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/individual-signs/individual-signs.pdf) · [Editable text](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/individual-signs/individual-signs.md) · [Code and examples](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/individual-signs) · [Lean proofs and scope](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/individual-signs/lean) · [Release v1.8.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.8.1)

### [VIII. Exact arithmetic criteria and verification of Littlewood orders](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/exact-orders/exact-orders.pdf)

Two arithmetic criteria decide feasibility at every length using compatible residue data at one common real point. A small uncertainty bound can also allow recovery on a fixed branch. Where the cheaper bounds in Paper VI can disagree, these tests remain exact but can require a large search. Paper VII still supplies direct access to individual signs in its stated range.

For equal splits, checking a positive certificate costs $O(n^{1-c})$ bit operations after reading the input, for an absolute $c>0$ at every order. The bound includes reading the certificate. There is no matching bound for finding a certificate or proving absence. The paper gives written proofs and nine reproducible finite checks. No Lean verification is claimed.

First published 21 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/exact-orders/exact-orders.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/exact-orders/exact-orders.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/exact-orders/exact-orders.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/exact-orders) · [Release v1.8.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.8.1)

### [IX. Deciding Littlewood orders through the binary logarithmic range](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/binary-range/binary-range.pdf)

For all sufficiently large $n$ and $1\le k\le\lfloor\log_2 n\rfloor$, the order bound modulo two decides existence except at $k=\lfloor\log_2 n\rfloor=2^{\nu_2(n)}-1$. There an explicit sum or one cyclic integer test suffices. The result covers exact order and order at least $k$, each with arbitrary signs, prescribed reflection or both reflections forbidden.

In this range Paper IX resolves the uncertainty of Paper VI. Paper VIII gives general criteria for arbitrary orders. Positive certificates can be checked in time polynomial in the binary input length. The proof gives no effective starting length or comparable bound for finding a certificate or certifying absence. The proofs use finite computations. No Lean verification of IX is claimed.

22 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/binary-range/binary-range.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/binary-range/binary-range.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.8.1/papers/binary-range/binary-range.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.8.1/papers/binary-range) · [Release v1.8.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.8.1)

### [X. Littlewood orders just below the binary bound](https://github.com/alext512/littlewood-polynomials/blob/v1.9.0/papers/dyadic-thresholds/dyadic-thresholds.pdf)

Fix the exact power of two $T$ dividing the length $n$. For sufficiently large $T$, the first length in this class admitting order $T-3$ is the first multiple of $765765$ in the class at or above an explicit sum. The answer holds for exact order and order at least that requested, with arbitrary signs, prescribed reflection or neither reflection.

These transitions occur beyond the logarithmic range of IX. For $15\mid n$ the paper gives further comparisons for orders $T-2,T-3,T-4$, leaving only polynomially many lengths undecided per order. At the even orders a cubic correction can change the decision at exponentially many lengths. There is no effective starting exponent. The written proof uses a finite period calculation. No Lean verification is claimed.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.9.0/papers/dyadic-thresholds/dyadic-thresholds.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.9.0/papers/dyadic-thresholds/dyadic-thresholds.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.9.0/papers/dyadic-thresholds/dyadic-thresholds.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.9.0/papers/dyadic-thresholds) · [Release v1.9.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.9.0)

### [XI. Joint prime tests and maximum Littlewood orders](https://github.com/alext512/littlewood-polynomials/blob/v1.10.0/papers/joint-primes/joint-primes.pdf)

A polynomial with consecutive signs and order at least $k$ at one must pass an integral test on its residue sums. For every fixed $d\ge2$ the paper gives infinitely many instances where $d$ primes are jointly essential. A passing word exists for any modulus in the indicated range that omits a selected prime. No one word passes all $d$ tests.

For two close primes, a different progression gives exact maximum orders. Across four residue choices, at most $O(P)$ lengths remain undecided in the range of Theorem 5, where $P$ is the smaller prime. These results are eventual, with no prescribed symmetry. The written proofs include a finite computation at primes 19 and 23. Separate internal Lean proofs cover only the lower bounds for orders 111 and 113.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.10.0/papers/joint-primes/joint-primes.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.10.0/papers/joint-primes/joint-primes.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.10.0/papers/joint-primes/joint-primes.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.10.0/papers/joint-primes) · [Release v1.10.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.10.0)

### [XII. From prescribed remainders to individual Littlewood signs](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/remainder-rounding.pdf)

Under explicit size and margin conditions, an odd integral lift vanishing to order at least $k$ and a real lift of the same class yield sign words of exact order $k$. The class prescribes Taylor coefficients at roots of unity of prime-power and selected mixed orders. Deleting a fixed mixed order can obstruct a prescribed class even at a feasible length.

A constructive argument gives individual signs with separate length costs for the elementary lower bound and an auxiliary polynomial. One short input per order gives query cost polynomial in $\log(2n)$ at every eligible length $n$. The uniform construction uses a larger bound.

Version 2 includes [Lean proofs](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/lean/GUIDE.md) of Theorems 1–5. The [bit-cost argument](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/lean/COST.md) also uses efficient deterministic arithmetic, rational feasibility, integer determinants and shared tables. The [corrected checks](https://github.com/alext512/littlewood-polynomials/tree/v1.15.1/papers/remainder-rounding) count 2 per exterior `+--+` block in the second Taylor coefficient before flips. All 48 examples in Part C §6 retain exact order two.

27 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/remainder-rounding.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/remainder-rounding.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.17.0/papers/remainder-rounding/remainder-rounding.tex) · [Sources and checks](https://github.com/alext512/littlewood-polynomials/tree/v1.17.0/papers/remainder-rounding) · [Release v1.17.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.17.0) · [Correction v1.15.1](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.15.1) · [Original release v1.11.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.11.0)

### [XIII. Arithmetic progression covers for Littlewood orders](https://github.com/alext512/littlewood-polynomials/blob/v1.12.0/papers/progression-covers/progression-covers.pdf)

A fixed order determines a set of feasible lengths. With prescribed reflection, the minimum number of arithmetic progressions covering exactly this set has upper limiting exponent $0.23811819\ldots$ in the least unrestricted length. For infinite rays with at most two step sizes it is $2-\sqrt2$. Through a length cutoff $H$, the sharp upper limiting exponent in $H$ is $1/8$ for prescribed reflection.

Paper VI counts possible test disagreements. Here the exact covers count the answers themselves. Separate algorithms compute partial tables for the six order and symmetry choices, with explicit bounds on cost and undecided lengths. There is no effective onset. The proofs are written, with nine finite checks.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.12.0/papers/progression-covers/progression-covers.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.12.0/papers/progression-covers/progression-covers.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.12.0/papers/progression-covers/progression-covers.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.12.0/papers/progression-covers) · [Release v1.12.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.12.0)

### [XIV. Cyclic tests for high-order Littlewood polynomials](https://github.com/alext512/littlewood-polynomials/blob/v1.13.0/papers/cyclic-tests/cyclic-tests.pdf)

For a sequence of lengths with maximum order $k-1$, the first failing cyclic test for order $k$ is at $2^{k+u-2}$, where $\log n\sim\sqrt{k\log k/2}$ and $u\sim(\log 2)\sqrt{2k/\log k}$. The passing words may vary with the modulus. Paper XI forces many distinct prime bases. Here a single power of two suffices, but every polynomial bound in the length fails.

For sufficiently large $k$ and $\log n\ge\frac12\sqrt{k\log(2k)}$, one test with $\log M=O_C(k\log\log(3k))$ gives a sufficient condition for exact order at every larger length satisfying the congruence and minimum increase in Theorem 4, with fixed $C\ge2$. The theorem leaves the original length undecided on a pass. Written proofs and four finite checks.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.13.0/papers/cyclic-tests/cyclic-tests.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.13.0/papers/cyclic-tests/cyclic-tests.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.13.0/papers/cyclic-tests/cyclic-tests.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.13.0/papers/cyclic-tests) · [Release v1.13.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.13.0)

### [XV. Short sign records for high-order Littlewood polynomials](https://github.com/alext512/littlewood-polynomials/blob/v1.14.0/papers/short-sign-records/short-sign-records.pdf)

A record permits polynomial-time verification of a whole word, including its exact order and symmetry. Two constructions avoid enumerating the residue period for individual sign queries. The record construction also allows fast sums over complete residue classes.

Fix an integer $C\ge1$. For sufficiently large $k$ and $\log X\ge\frac12\sqrt{k\log(2k)}$, feasible lengths in $[X,2X)$ must be multiples of an explicit $M$. Outside a set of at most $6(2k)^{-C}X/M+\Delta$ such multiples, feasibility for order at least $k$ implies a record of size polynomial in $k,\log(2X)$ for exact order $k$. Here $\log\Delta=O_C(\log^2(2k))$. The guarantee covers unrestricted words and prescribed reflection of sign $(-1)^k$.

Efficient construction uses a successful integer input and a short relation common to the order. The search for these inputs can be expensive. Written proofs and seven finite checks.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.14.0/papers/short-sign-records/short-sign-records.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.14.0/papers/short-sign-records/short-sign-records.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.14.0/papers/short-sign-records/short-sign-records.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.14.0/papers/short-sign-records) · [Release v1.14.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.14.0)

### [XVI. Progression witnesses at every feasible Littlewood order](https://github.com/alext512/littlewood-polynomials/blob/v1.15.0/papers/progression-words/progression-words.pdf)

Suppose a Littlewood polynomial of length $n$ has order at least $k\ge1$ at one. Some such polynomial has constant signs on the parts of a partition into $O(n^{1-c})$ arithmetic progressions. A grouped description specifies all the signs in $O(n^{1-c})$ bits and can be verified in the same bit bound after reading the request. The guarantee covers every feasible length, including the possible exceptions in the band estimate of XV. The saving is asymptotic and can be tiny, with $c=2^{-1500}/10$.

One may ask for exact order, prescribe either reflection or forbid both, and fix signs at up to $P(\lceil\log_2(2n)\rceil)$ sites for any fixed polynomial $P$. The bound improves to $n^{o(1)}$ if the number $Z$ of solutions satisfies $\ln Z=n^{1-o(1)}$.

Even at a positive maximum order, one word has such a witness. Checking the word proves attainment. The proof gives no comparable search bound. Excluding solutions or establishing maximality requires separate evidence. Written proofs and five finite checks.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.15.0/papers/progression-words/progression-words.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.15.0/papers/progression-words/progression-words.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.15.0/papers/progression-words/progression-words.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.15.0/papers/progression-words) · [Release v1.15.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.15.0)

### [XVII. Testing Littlewood orders at fixed relative accuracy](https://github.com/alext512/littlewood-polynomials/blob/v1.16.0/papers/fixed-accuracy/fixed-accuracy.pdf)

For one length $n$ and sufficiently large order $k$, how many moments are needed to compare the constraints at different primes? At fixed relative accuracy the number of time moments is bounded independently of $n,k$. One bounded real function must satisfy the conditions at all selected primes. The test varies a scale while keeping the data of $n$ fixed.

With unrestricted signs or the prescribed reflection $f_{n-1-j}=(-1)^k f_j$, the algorithm can prove existence at exact order $k$, exclude order at least $k$, or locate the comparison threshold within a relative margin of $n$. In the third case the sign question can remain open. There is no effective starting order.

The test uses the sign implication of XIV after restoring omitted data. At fixed accuracy and bounded near prime bases the bit cost is polynomial in the input size, even for growing prime powers. Only the improved estimate for exponent one uses Luo’s mixed integer programming theorem. The proof gives no comparable time for finding a sign word. Written proofs and five finite checks.

26 December 2026 · [PDF](https://github.com/alext512/littlewood-polynomials/blob/v1.16.0/papers/fixed-accuracy/fixed-accuracy.pdf) · [Markdown](https://github.com/alext512/littlewood-polynomials/blob/v1.16.0/papers/fixed-accuracy/fixed-accuracy.md) · [TeX](https://github.com/alext512/littlewood-polynomials/blob/v1.16.0/papers/fixed-accuracy/fixed-accuracy.tex) · [Checks](https://github.com/alext512/littlewood-polynomials/tree/v1.16.0/papers/fixed-accuracy) · [Release v1.16.0](https://github.com/alext512/littlewood-polynomials/releases/tag/v1.16.0)

## Publication practices

**Contributions.** [alext512](https://github.com/alext512) sets priorities, organizes review and oversees publication. OpenAI Codex developed the mathematical arguments and wrote the papers listed here. Separate Codex sessions reviewed the work. These papers have had internal AI review only.

**Evidence.** Each entry links to the paper and the relevant proof sources or finite checks. The project repositories describe the scope of formal verification, assumptions and reproduction steps. Diderot versions and GitHub releases have separate numbering.

**New papers and substantive revisions.** Each should name the lab and programme, credit research direction and state who developed, reviewed and formalized the work. We include a link to the exact GitHub version, a suggested citation and the reuse terms.

**Citation and reuse.** Citation is welcome and optional. The [BibTeX catalogue](CITATION.bib) gives one entry per paper. For code or proofs, also identify the release or commit you used. We dedicate our original material to the public domain under [CC0 1.0](LICENSE) to the extent permitted by law. Third-party material retains its own terms.
