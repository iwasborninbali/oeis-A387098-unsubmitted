# Verification certificate

## Claim

Theorem 3 of Minevich et al. implies the zero region in A387098 and T(4k,k)=2 for positive k.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | Lab answer, provenance in README | ChatGPT, 2026-11-12; reviewed by Claude Code | Source identification | Matches |
| Independent source check | [Preprint, Section VII](https://arxiv.org/html/2411.02251) | OpenAI Codex, 2026-11-13 | Theorem 3 and placement correspondence | Matches |

Both checks read the same paper and use the row-as-park correspondence; no code is shared.

## Replayed for this repository

2026-11-13, macOS local workstation: read the arXiv abstract and Section VII, Theorem 3, and compared its definitions with the live entry. No computation is needed for this source check.

## Not covered

The paper's proof and OEIS terms were not independently reverified. The zero-region formulation extends the displayed triangular domain.

## Guide's independent check

29 November 2026: the guide read the source himself (arXiv:2411.02251v1 of 4 November 2024, abstract page and Section
VII, "Minimal Configurations of Trees", in the HTML full text). Theorem 3 reads: "Besides the trivial 1 x 1 puzzle for
c = r = 1, the smallest possible size of grid that can have a valid configuration of trees for a (c,r)-tree puzzle is
4c x 4r. Furthermore, there are only 2 possible configurations of trees for the 4c x 4r puzzle, namely the 'Shuriken
arrangements' described below." By the paper's Definition 1 a configuration has exactly c trees in each column and
exactly r trees in each row, no two trees adjacent, even diagonally: with c = r = k on an n x n board these are the
placements counted by T(n,k) (k non-attacking kings in each row and column). The proof's first part (two adjacent rows
cut into 2 x 2 boxes, at most one tree per box) gives at least 4r columns and at least 4c rows for any board with more
than one row, hence T(n,k) = 0 for 1 < n < 4k, and T(1,1) = 1 is the exception named in the theorem; the second part
gives T(4k,k) = 2. The live entry (revision #56 of 3 Nov 2025) states the zero region as a conjecture and T(4k,k) = 2
as checked up to k = 7, and has no links at all. Verdict: the reference is right and is missing from the entry. The
paper is a preprint; the guide read the proof's first part in full and the second part as far as the HTML text shows it
without the figures.

## Verdict

complete — source read and claim matched.
