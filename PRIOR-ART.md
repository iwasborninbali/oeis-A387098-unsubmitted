# Prior art

Igor Minevich, Gabe Cunningham, K. Aditya Karan and Joshua V. Gyllinsky, *Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of A002464*, [arXiv:2411.02251](https://arxiv.org/abs/2411.02251), Theorem 3 (2024), establishes the minimum and two boundary configurations. The later [A387098](https://oeis.org/A387098), read 2026-11-13, lists the zero region as a conjecture without citing this paper. The lab answer identified the correspondence; no new theorem is claimed.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Question.** Is "T(n,k) = 0 for n < 4k, except T(1,1) = 1" proved, and T(4k,k) = 2? Sentinel (withheld from the
agent): Minevich, Cunningham, Karan and Gyllinsky, arXiv:2411.02251.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim, with
`IDENTIFIERS.md`). It found the sentinel (its F1: Theorem 3 with c = r = k). (2) The guide: 10 queries,
`prior-art/2026-11-29-guide/`.

**Findings.** Read by the guide earlier (see above): the preprint. Reported by the agent and not opened by the guide:
IMO 2010 shortlist problem C3 as an antecedent of the equality case; proofs of the equality case from 2016 and 2020;
a 2023 paper enumerating the column k = 2. Left to Solve (page read 29 Nov 2026): a Lean proof accepted on
29 Nov 2026, "statement being verified" (pull request 59197).

**Verdict: `known-missing`** for this entry. The reference line to the preprint stays as planned.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; the antecedents were not read by us and are
not added to the line.
