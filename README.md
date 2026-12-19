# Alext512's Research Lab

An independent, human-directed AI research laboratory in mathematics and computer science.

**Founder and Research Director** · [alext512](https://github.com/alext512)

[Formal Languages and Combinatorics](#formal-languages-and-combinatorics) · [Word Separation](#word-separation) · [BibTeX catalogue](CITATION.bib) · [Publication practices](#publication-practices)

## Formal Languages and Combinatorics

### [Primitive words at every fixed separator count](https://projectdiderot.com/papers/83a4d7f7-a099-4a68-acd7-47d37873566b)

For each positive integer *n*, the paper gives a context-free grammar for primitive binary words that begin with A and contain exactly *n* copies of A. The construction also gives a grammar for a more general problem on signed lists.

19 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/83a4d7f7-a099-4a68-acd7-47d37873566b) · [PDF](https://github.com/alext512/primitive-words-fixed-count/blob/f49f13eb042eea96c8adcfc42cf3ceac4fb79702/paper/primitive-words-fixed-count.pdf) · [Lean 4 proofs and verification](https://github.com/alext512/primitive-words-fixed-count/tree/f49f13eb042eea96c8adcfc42cf3ceac4fb79702/lean) · [Repository](https://github.com/alext512/primitive-words-fixed-count)

## Word Separation

The [Word Separation project](https://github.com/alext512/word-separation-notes) asks how many states an automaton needs to accept one word and reject another.

### [Boolean identities and common returns](https://projectdiderot.com/papers/849a3760-7e4c-4535-ba8b-06f0b5d4b5da)

For every sufficiently large length, one pair of binary words is hard to separate in either direction with a nondeterministic automaton. The second edition raises the leading coefficient in the lower bound from about 1.03904 to 1.13459. This edition includes finite Python checks and has no Lean verification.

19 December 2026 · [Paper · Diderot v2](https://projectdiderot.com/papers/849a3760-7e4c-4535-ba8b-06f0b5d4b5da) · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.3.0/Boolean-identities-and-common-returns.pdf) · [Python checks](https://github.com/alext512/word-separation-notes/tree/v1.3.0/checks) · [Release v1.3.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.3.0)

### [Separating words before and after reversal](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-before-and-after-reversal.pdf)

Some word pairs are hard to distinguish from left to right and easy to distinguish in reverse. Lean verifies the elementary bound. **The stronger bound is conditional** on classification data for finite nonabelian simple groups.

19 December 2026 · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-before-and-after-reversal.pdf) · [Lean 4 proofs and assumptions](https://github.com/alext512/word-separation-notes/tree/v1.2.0/lean/reversal) · [Supplement v1.2.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.2.0)

### [Separating words by a test on the last gap](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-by-a-test-on-the-last-gap.pdf)

Comparing gaps between occurrences of a short pattern reduces the logarithmic exponent in a deterministic separation bound from 8 to 19/4. The Lean supplement verifies the bound.

19 December 2026 · [PDF](https://github.com/alext512/word-separation-notes/blob/v1.0.0/Separating-words-by-a-test-on-the-last-gap.pdf) · [Lean 4 proofs](https://github.com/alext512/word-separation-notes/tree/v1.2.0/lean/last-gap) · [Supplement v1.2.0](https://github.com/alext512/word-separation-notes/releases/tag/v1.2.0)

## Publication practices

**Contributions.** [alext512](https://github.com/alext512) sets priorities, organizes review and oversees publication. OpenAI Codex developed the mathematical arguments and wrote the papers listed here. Separate Codex sessions reviewed the work. These papers have had internal AI review only.

**Evidence.** Each entry links to the paper and the relevant proof sources or finite checks. The project repositories describe the scope of formal verification, assumptions and reproduction steps. Diderot versions and GitHub releases have separate numbering.

**New papers and substantive revisions.** Each should name the lab and programme, credit research direction and state who developed, reviewed and formalized the work. We include a link to the exact GitHub version, a suggested citation and the reuse terms.

**Citation and reuse.** Citation is welcome and optional. The [BibTeX catalogue](CITATION.bib) gives one entry per paper. For code or proofs, also identify the release or commit you used. We dedicate our original material to the public domain under [CC0 1.0](LICENSE) to the extent permitted by law. Third-party material retains its own terms.
