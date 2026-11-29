> **Unverified report of a ChatGPT agent** (thread `prior-art-a387098`, sent 2026-11-29T09:41:30Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll start with A387098 and its cross-references, then trace the terminology, original papers, journal versions and later citations. I’ll distinguish verified full-text results from search leads and record gaps in coverage.

I found a 4 November 2024 arXiv preprint whose Theorem 3 proves both claims in a stronger rectangular form. I also found older olympiad solutions for the equality case. I’m now checking the publication record, numerical fingerprints and OEIS cross-references.

A further lead is a 2023 journal article on exactly two stars per row and column. Its abstract matches the $k=2$ problem, but the article is paywalled. I’ll keep it separate from the verified all-$k$ proof.

# **Independent prior-art search: OEIS A387098**

****Prepared for:**** Athanor lab ****Search date:**** 29 November 2026 ****Subject:**** Minimum board size and enumeration of nonattacking kings with prescribed uniform row and column sums.

known-missing

High confidence in the mathematical identification

****Principal result:**** Both statements are explicitly proved in ****Theorem 3 of Minevich, Cunningham, Karan and Gyllinsky (2024), arXiv:2411.02251****, in a stronger form covering rectangular boards. The paper predates the creation of A387098. It is already cited in A002464, but the retrieved version of A387098 does not cite it.

Moreover, the equality case has earlier documented antecedents, including a 2010 International Mathematical Olympiad shortlisted problem and a general proof published online in 2016.

A later, expanded version of the principal paper was posted on SSRN in October 2025. I could not verify a peer-reviewed journal version of that paper. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+3

## **1. Vocabulary**

The following terminology was used to identify the problem across mathematical disciplines and recreational puzzle communities.

| Field | Vocabulary and variants |
| --- | --- |
| Enumerative combinatorics | Nonattacking kings; non-attacking kings; non attacking kings; balanced king placements; restricted chessboard configurations |
| Permutation theory | Hertzsprung's problem; generalized Hertzsprung problem; king permutations; permutations without adjacent consecutive integers |
| Recreational mathematics | Parks puzzle; tree placement puzzle; Star Battle; Star-Battle; Two Not Touch; 2 Not Touch; Queens |
| Extremal combinatorics | Minimum board size; extremal king placement; maximum independent set with prescribed row and column cardinalities |
| Graph theory | King graph; strong product of paths; constrained independent sets |
| Matrix enumeration | Binary matrices; 0–1 matrices; constant row and column sums; regular margins; forbidden neighboring ones |
| Computer science | Constraint satisfaction; grid-based puzzles; counting configurations; NP-complete puzzles |
| Chess variants | Dragon kings; nonattacking dragon kings in shogi — equivalent to the one-king-per-row-and-column case |
| Geometric configurations | Shuriken arrangements; $2\times2$ block decomposition |
| Russian | Небьющие друг друга шахматные короли; короли в каждой строке и каждом столбце |
| French | Rois non attaquants; échiquier; chaque ligne et chaque colonne |
| German | Nicht angreifende Könige; Schachbrett; Zeile und Spalte |

### **Mathematical notation and equivalent formulations**

The object under investigation is

$$
T(n,k)=\#\left\{
A\in\{0,1\}^{n\times n}:
\begin{array}{l}
\text{every row and column sums to }k,\\
\text{no two ones are adjacent}\\
\text{horizontally, vertically or diagonally}
\end{array}
\right\}.
$$

The decisive alternative notation, found in the literature, is

$$
\boxed{T(n,k)=c_{(k,k)}(n,n).}
$$

Here $c_{(c,r)}(m,n)$ is the notation of Minevich et al. for tree configurations of rectangular Parks puzzles, with $c$ trees per column and $r$ trees per row.

The most productive vocabulary was ****Parks puzzle****, ****Star Battle****, and ****generalized Hertzsprung problem****. Searching exclusively within classical chessboard enumeration would risk overlooking the principal result.

## **2. Search log**

### **Logging convention**

The search interface returned ranked excerpts and, frequently, merged results from multiple queries rather than complete bibliographic result sets.

- ****NR:**** Exact total or screening count was not reported or retained by the interface.
- ****Blocked:**** The requested page or native search interface could not be retrieved.
- ****Indexed:**** Search-indexed content was available despite a direct-access failure.
- Counts preceded by ≥ are documented lower bounds, not estimates of total coverage.

The table groups related queries for readability. Query strings are preserved where recorded. It is a reconstruction of the executed search, not an exhaustive machine-generated audit trail.

### **2.1. OEIS, terminology discovery and mathematical fingerprints**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A387098` | Blocked directly; indexed | 1 | F2 |
| 2 | Web / OEIS | `OEIS A387098 nonattacking kings exactly k each row column conjecture` | NR | ≥1 | F2 |
| 3 | Web | `nonattacking kings k kings each row column 4k chessboard` | NR | NR | F3–F5 |
| 4 | Web | `k kings per row per column nonattacking kings chessboard theorem 4k` | NR | NR | F3–F5 |
| 5 | Web | `nonattacking kings "each row and column" chessboard theorem equal number kings` | NR | NR | F3–F5 |
| 6 | Web | `chessboard kings same number each row column regular independent sets arxiv` | NR | NR | Related results |
| 7 | Web | `kings chessboard "each row" "each column" maximum balanced kings puzzle` | NR | NR | F3–F5 |
| 8 | Web | `Hertzsprung generalized kings "row" "column" nonattacking kings arxiv regular` | NR | NR | F8 |
| 9 | Web | `"non-attacking kings" "each row and column" proof 4k` | NR | NR | F3–F5 |
| 10 | Web | `"kings" "each row and each column" arxiv chessboard` | NR | NR | Related results |
| 11 | Web / IMO | `chess kings equal row column 4n kings theorem chessboard IMO shortlist` | NR | ≥1 | F3 |
| 12 | Web / matrix enumeration | `chessboard kings binary matrices constant row column sums non touching tomography` | NR | NR | Related results |
| 13 | Web | `"generalized Hertzsprung" kings problem theorem arxiv` | NR | ≥1 | F8 |
| 14 | Web | `"Hertzsprung" "kings" "4" generalized problem paper` | NR | NR | Historical leads |
| 15 | Web | `"nonattacking kings" "each row" "each column" theorem arxiv preprint` | NR | NR | Related results |
| 16 | OEIS internal | `https://oeis.org/A387098/internal` | Blocked directly; indexed | 1 | F2 |
| 17 | OEIS cross-references | A000012; A002464; A389766; A389770 | 4 indexed entries | 4 | F9 |
| 18 | OEIS | `site:oeis.org "A389770" "A387098"` | NR | ≥2 | F9 |
| 19 | OEIS | `site:oeis.org A000012 all ones` | NR | ≥1 | F9 |
| 20 | OEIS | `site:oeis.org "A387098" "A389766"` | NR | ≥2 | F9 |
| 21 | OEIS history | `site:oeis.org "A387098" "history"`; direct history and draft retrieval attempts | Blocked / NR | 1 indexed record | F2; history unresolved |
| 22 | OEIS | `site:oeis.org/A387098/internal "Conjecture" "first nonzero"` | NR | ≥1 | F2 |
| 23 | OEIS | `site:oeis.org/A002464/internal "Minevich"` | NR | ≥1 | F9 |
| 24 | OEIS | `site:oeis.org/A389766 "106280659533411296"` | NR | ≥1 | F6, F9 |

### **2.2. Numerical searches**

These searches were intended to detect an independently named version of the same sequence.

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 25 | Plain web | `"664" "146510" "31197434" "6798881226"` | NR | NR | Matching sequence data |
| 26 | Plain web | `"42732" "596777194" "8095998115214"` | NR | NR | Matching sequence data |
| 27 | Plain web | `"1, 1, 1, 1, 1, 2, 1, 14, 1, 90, 1, 646"` | NR | NR | A387098 |
| 28 | Plain web | `"31,197,434" "6,798,881,226"` | NR | NR | F1 numerical table |
| 29 | Plain web | `"3,758,020" "42,732" "596,777,194"` | NR | NR | F1 numerical table |
| 30 | OEIS via web | `site:oeis.org "664" "146510" "31197434"` | NR | ≥2 | F9 |
| 31 | OEIS native search | `2,664,146510,31197434,6798881226` | Blocked | 0 | Unresolved |
| 32 | OEIS native search, middle run | `664,146510,31197434` | Blocked | 0 | Unresolved |
| 33 | OEIS native search, shifted run | `0,0,0,2,664,146510` | Blocked | 0 | Unresolved |
| 34 | OEIS native search, differences | `662,145846,31050924` | Blocked | 0 | Unresolved |
| 35 | Plain web, differences | `"662" "145846" "31050924"` | NR | NR | No relevant finding |
| 36 | OEIS native search, full indexed triangle prefix | Query S1 below | Blocked | 0 | Unresolved |

****S1 — entire retrieved 42-term prefix submitted to the OEIS numerical search:****

1,1,1,1,1,2,1,14,1,90,1,646,1,5242,2,1,47622,664,1,479306,146510,1,5296790,31197434,1,63779034,6798881226,2,1,831283558,1567979086356,42732,1,11661506218,390673279156006,596777194,1,175203184374,106280659533411296,8095998115214,1,2806878055610

### **2.3. Literature discovery, publication history and citation indexes**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 37 | Web | `star battle puzzle minimum board size 4 stars per row column theorem 4k two solutions arxiv` | NR | NR | F1 |
| 38 | Web | `star battle puzzles "4" "two" solutions n stars row column theorem arxiv` | NR | NR | F1 |
| 39 | Web | `star battle puzzle mathematical minimum size n stars row column 4n` | NR | NR | F1 |
| 40 | Web | `nonattacking kings star battle puzzle theorem minimum board size` | NR | NR | F1 |
| 41 | arXiv | `https://arxiv.org/abs/2411.02251`; HTML and PDF versions | 1 work | 1 full text | F1 |
| 42 | arXiv native, all years | `Parks Minevich` | 1 | 1 | F1 |
| 43 | arXiv native, all years | `"star battle"` | 0 | 0 | None |
| 44 | Web / publication search | `Gyllinsky Parks A Doubly Infinite Family NP Complete Puzzles Generalizations A002464 journal theorem` | NR | NR | F1, F10 |
| 45 | Web | `Parks puzzle Gyllinsky 4k theorem kings journal` | NR | NR | F1 |
| 46 | Web / DOI | `"Parks: A Doubly Infinite Family" Minevich journal DOI` | NR | ≥2 | F1, F10 |
| 47 | Web | `"Minevich" "Cunningham" "Karan" "Gyllinsky" Parks journal 2026` | NR | NR | F10 |
| 48 | Web | `"Parks" "generalizations" "A002464" journal combinatorics Minevich 2026` | NR | NR | F10 |
| 49 | Publisher search | `"Parks" "Minevich" "Cunningham" "Gyllinsky" site:sciencedirect.com` | NR | NR | No verified journal version |
| 50 | Web | `"Parks" "Minevich" "Gyllinsky" "journal" puzzle generalizations` | NR | NR | F10 |
| 51 | Web | `"Parks" "A Doubly Infinite Family" "Discrete"` | NR | NR | No verified journal version |
| 52 | zbMATH Open | `site:zbmath.org ("Parks" "Minevich" OR "Hertzsprung" kings)`; `ti:"Parks" au:Minevich` | Native search blocked | 0 verified | Unresolved |
| 53 | Google Scholar | `site:scholar.google.com "Parks" "Minevich" "Gyllinsky"`; native `"Parks" "Minevich" "Gyllinsky"` | Native search blocked | 0 verified | Unresolved |
| 54 | Semantic Scholar | `site:semanticscholar.org "Parks" "Minevich" "Gyllinsky"` | NR | NR | No useful verified record |
| 55 | Crossref API | `query.bibliographic=Parks A Doubly Infinite Family of NP-Complete Puzzles Minevich&rows=5` | Not retrieved | 0 | Unresolved |
| 56 | OpenAlex API | `search=Parks A Doubly Infinite Family of NP-Complete Puzzles` | Not retrieved | 0 | Unresolved |
| 57 | arXiv, recent period | `site:arxiv.org ("Parks puzzle" OR "Star Battle" OR "generalized Hertzsprung") after:2024-11-29` | NR | NR | No verified new direct theorem |
| 58 | arXiv, recent period | `site:arxiv.org "star battle" after:2024-11-29`; `site:arxiv.org "nonattacking kings" after:2024-11-29`; `site:arxiv.org "Parks puzzle" after:2024-11-29` | NR | NR | No verified new direct theorem |
| 59 | Web | `"Shuriken arrangements" trees puzzle` | NR | ≥1 | F1 |
| 60 | Web | `"Parks" "Minevich" "Gyllinsky" publication DOI 2025 2026` | NR | ≥2 | F10 |
| 61 | Web | `"Parks" "Minevich" "Gyllinsky" -arxiv -ssrn -oeis` | NR | NR | No verified journal version |
| 62 | Web | `"Parks: A Doubly Infinite Family of NP-Complete Puzzles" publication` | NR | ≥2 | F1, F10 |
| 63 | Publishers | `"Minevich" "Cunningham" "Parks" site:link.springer.com OR site:sciencedirect.com OR site:tandfonline.com OR site:ieeexplore.ieee.org` | NR | NR | No verified journal version |
| 64 | Citation indexes | `"Parks" "Minevich" "Gyllinsky" site:openalex.org OR site:semanticscholar.org OR site:crossref.org` | NR | NR | No verified journal version |
| 65 | DBLP / web | `"Parks" "Minevich" "Gyllinsky" journal published combinatorics` | NR | ≥3 | F10 |
| 66 | Web | `"Parks" "Gyllinsky" "Karan" 2026 journal publication` | NR | NR | F10 |
| 67 | SSRN | Abstract 5653012; PDF delivery link; DOI resolution attempt | 1 indexed work; direct access blocked | 1 abstract | F10 |
| 68 | Forward citations | `"Parks" "Minevich" "Gyllinsky" citations -site:oeis.org` | NR | ≥3 | F10; no verified independent citing paper proving the claim |
| 69 | OEIS citation search | `"A387098" -site:oeis.org -iwasborninbali` | NR | NR | No eligible independent citing work identified |
| 70 | Journal discovery | `"Laszlo" "Mukherjee" "Star Battle" placements` | NR | ≥3 | F6 |
| 71 | Journal discovery | `"Laszlo" "Mukherjee" kings chessboard two` | NR | NR | F6 |
| 72 | Journal full-text search | `"Counting Star-Battle Configurations" pdf` | NR | ≥3 | F6, paywalled |
| 73 | Journal result search | `"Counting Star-Battle Configurations" "minimum" "8"`; `"Counting Star-Battle Configurations" "two" configurations 8`; `"Counting Star-Battle Configurations" "8" "664"` | NR | NR | F6; exact theorem not retrieved |
| 74 | Springer | `https://link.springer.com/article/10.1007/s11786-023-00558-7` | 1 | 1 abstract and references | F6 |
| 75 | Forward citation search | `"Counting Star-Battle Configurations" citing` | NR | NR | Citation-chasing lead |
| 76 | Backward citation search | `"Enumerating solutions to grid-based puzzles with a fixed number of rows" star battle` | NR | 1 full text | F7 |
| 77 | arXiv | `https://arxiv.org/abs/2202.06234`; HTML version | 1 | 1 full text | F7 |
| 78 | Classical literature | `"Kotesovec" "kings" "each row" "each column" 2013`; `"non-attacking kings" "each row" "each column" "Kotesovec"` | NR | NR | Historical leads |
| 79 | SSRN theorem search | `"Parks" "Minevich" "Gyllinsky" "Theorem 3" SSRN` | NR | NR | F10; theorem location unverified |

### **2.4. Mathematical communities, alternative languages and repositories**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 80 | MathOverflow | `site:mathoverflow.net ("nonattacking kings" OR "Parks puzzle" OR "Hertzsprung")` | NR | NR | None directly establishing claim |
| 81 | Mathematics Stack Exchange | Chessboard and Hertzsprung queries in rows 3–15 | NR | 3 relevant threads | F4, F8 |
| 82 | Puzzling Stack Exchange | Chessboard and equality-case queries in rows 3–15 | NR | 1 relevant thread | F5 |
| 83 | SeqFan | `site:list.seqfan.eu ("A387098" OR "non-attacking kings" OR "Parks puzzle")`; `site:list.seqfan.eu "A002464" kings` | NR | NR | None directly relevant |
| 84 | SeqFan archive | `https://list.seqfan.eu/pipermail/seqfan/` | Blocked | 0 | Unresolved |
| 85 | Wikipedia | `site:en.wikipedia.org ("Star Battle" OR "Hertzsprung's problem" OR "king graph")`; `site:en.wikipedia.org "Star Battle" puzzle` | NR | NR | Terminology only |
| 86 | Wikipedia | `https://en.wikipedia.org/wiki/Star_Battle` | 404 | 0 | None |
| 87 | MathWorld | `site:mathworld.wolfram.com kings nonattacking chessboard kings problem` | NR | 1 full entry | F13 |
| 88 | Erdős Problems | `site:erdosproblems.com ("Hertzsprung" OR "nonattacking kings" OR "Parks puzzle")` | Access restricted | 0 verified | Unresolved |
| 89 | GitHub | `site:github.com ("A387098" OR "2411.02251" OR "generalized Hertzsprung") -iwasborninbali` | NR | NR | No eligible direct result identified |
| 90 | Zenodo | `site:zenodo.org ("A387098" OR "Parks puzzle" OR "nonattacking kings")` | NR | NR | No direct result identified |
| 91 | IMO official archive | `site:imo-official.org 2010 shortlist C3 chess kings solutions` | NR | 1 official PDF | F3 |
| 92 | Puzzle literature | `Thomas Snyder Star Battle Rules and Info trivial sizes 2013` | NR | 1 full page | F11 |
| 93 | Puzzle literature | `"Two Not Touch" "8" "two" solutions minimum size star battle` | NR | NR | Corroborating puzzle terminology |
| 94 | Russian web | `шахматные короли по k в каждой строке и каждом столбце 4k` | NR | NR | No earlier general theorem identified |
| 95 | French web | `rois non attaquants échiquier chaque ligne chaque colonne 4k` | NR | NR | Related unconstrained problems |
| 96 | German web | `Könige Schachbrett nicht angreifen jeder Zeile Spalte 4k` | NR | NR | No earlier general theorem identified |
| 97 | Backward citation chasing | References and historical discussion of arXiv:2411.02251 | Reference list inspected | Selected works | F7–F9, F12; classical leads |
| 98 | Backward citation chasing | References of Laszlo and Mukherjee (2023) | 7 references | 7 bibliographic entries; 1 relevant full text | F7 |
| 99 | Further citation chasing | Links between 2016 and 2020 Stack Exchange proofs and IMO shortlist | Several links | 3 principal records | F3–F5 |

Searches occasionally surfaced material associated with the excluded lab or its researcher. Such material was not used as independent evidence.

## **3. Findings**

### **F1 — Decisive prior art: complete proof of both claims**

Read in full text

****Bibliographic record****

Igor Minevich, Gabe Cunningham, K. Aditya Karan and Joshua V. Gyllinsky.

**Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of A002464.**

arXiv:2411.02251v1 [cs.CC], cross-listed in math.CO, 2024, 11 pages.

****Identifiers and full text:****

- [arXiv abstract and submission record](https://arxiv.org/abs/2411.02251)
- [Full-text HTML](https://arxiv.org/html/2411.02251)
- [Original PDF](https://arxiv.org/pdf/2411.02251)

****First public version:**** November 2024; arXiv submission dated 4 November 2024.

****Exact location:**** Section VII, ****Theorem 3****, PDF pages 7–8; further enumeration in Section VIII, page 9, Tables I and II.

****Quotation from Theorem 3:****

> there are only 2 possible configurations of trees for the $4c\times4r$ puzzle, namely the “Shuriken arrangements” described below.

![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

#### **Complete mathematical statement of Theorem 3**

Transcribed into mathematical notation rather than quoted verbatim:

For positive integers $c,r$, consider an $m\times n$ grid with exactly $c$ trees per column and $r$ trees per row, with no two trees adjacent even diagonally.

Except for the singleton grid with $c=r=1$, every valid configuration satisfies

$$
m\geq4c,\qquad n\geq4r.
$$

At the minimum dimensions,

$$
c_{(c,r)}(4c,4r)=2.
$$

The two configurations are explicitly constructed, and their uniqueness is proved.

#### **Comparison with A387098**

| Property | A387098 | Minevich et al. |
| --- | --- | --- |
| Board | Square $n\times n$ | Rectangular $m\times n$ |
| Row occupancy | Exactly $k$ | Exactly $r$ |
| Column occupancy | Exactly $k$ | Exactly $c$ |
| Orthogonal adjacency | Forbidden | Forbidden |
| Diagonal adjacency | Forbidden | Forbidden |
| Objects | Indistinguishable kings | Indistinguishable trees |
| Board boundary | Ordinary finite board | Ordinary finite grid |
| Reflections identified | No | No |
| Region restrictions | None | None for the enumeration of tree configurations |

The additional park regions used in the puzzle's decision problem do not affect the identification. Section VIII counts configurations independently of a particular park partition. Alternatively, in the square case, one can take every complete row to be a park; the park condition then duplicates the row condition.

Consequently, substituting

$$
c=r=k,\qquad m=n
$$

gives exactly the two requested results:

$$
\boxed{T(n,k)=0\quad(1\leq n<4k),}
$$

apart from $T(1,1)=1$, and

$$
\boxed{T(4k,k)=2\qquad(k\geq1).}
$$

This is an exact specialization of the theorem, not an analogy or a conjectural interpretation.

#### **Verification of the proof**

The lower bound follows from partitioning two adjacent rows into blocks containing at most one tree. Their combined requirement of $2r$ trees forces at least $4r-1$ columns. Equality at $4r-1$ would force occupancy only in odd-numbered columns, contradicting the positive occupancy required in even-numbered columns.

The argument transposes to the number of rows.

For the equality case, the board contains exactly as many trees as disjoint $2\times2$ blocks. Each block therefore contains precisely one tree. The row and column quotas, together with the adjacency restrictions, force two possible orientations of the entire configuration.

The paper provides explicit diagrams and a proof that no additional arrangements exist. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **The two configurations for** $k=2$

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20176%20176%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%2218%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2278%22%20cy%3D%2218%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22118%22%20cy%3D%2238%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22158%22%20cy%3D%2238%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%2258%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2278%22%20cy%3D%2258%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22118%22%20cy%3D%2278%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22158%22%20cy%3D%2278%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2218%22%20cy%3D%2298%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%2298%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2298%22%20cy%3D%22118%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22138%22%20cy%3D%22118%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2218%22%20cy%3D%22138%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%22138%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2298%22%20cy%3D%22158%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22138%22%20cy%3D%22158%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%228%22%20x2%3D%228%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%228%22%20x2%3D%22168%22%20y2%3D%228%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%228%22%20x2%3D%2248%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%2248%22%20x2%3D%22168%22%20y2%3D%2248%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%2288%22%20y1%3D%228%22%20x2%3D%2288%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%2288%22%20x2%3D%22168%22%20y2%3D%2288%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%22128%22%20y1%3D%228%22%20x2%3D%22128%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%22128%22%20x2%3D%22168%22%20y2%3D%22128%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%22168%22%20y1%3D%228%22%20x2%3D%22168%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%22168%22%20x2%3D%22168%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3C%2Fsvg%3E)Arrangement I![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20176%20176%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2228%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2248%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2268%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%2288%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22108%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22128%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2228%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2248%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Crect%20x%3D%22128%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23b9aa92%22%2F%3E%3Crect%20x%3D%22148%22%20y%3D%22148%22%20width%3D%2220%22%20height%3D%2220%22%20fill%3D%22%23eee8da%22%2F%3E%3Ccircle%20cx%3D%2218%22%20cy%3D%2238%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%2238%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2298%22%20cy%3D%2218%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22138%22%20cy%3D%2218%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2218%22%20cy%3D%2278%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%2278%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2298%22%20cy%3D%2258%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22138%22%20cy%3D%2258%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%22118%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2278%22%20cy%3D%22118%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22118%22%20cy%3D%2298%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22158%22%20cy%3D%2298%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%22158%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%2278%22%20cy%3D%22158%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22118%22%20cy%3D%22138%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Ccircle%20cx%3D%22158%22%20cy%3D%22138%22%20r%3D%226.4%22%20fill%3D%22%23263238%22%20stroke%3D%22%23fff%22%20stroke-width%3D%221%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%228%22%20x2%3D%228%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%228%22%20x2%3D%22168%22%20y2%3D%228%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%2248%22%20y1%3D%228%22%20x2%3D%2248%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%2248%22%20x2%3D%22168%22%20y2%3D%2248%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%2288%22%20y1%3D%228%22%20x2%3D%2288%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%2288%22%20x2%3D%22168%22%20y2%3D%2288%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%22128%22%20y1%3D%228%22%20x2%3D%22128%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%22128%22%20x2%3D%22168%22%20y2%3D%22128%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%22168%22%20y1%3D%228%22%20x2%3D%22168%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3Cline%20x1%3D%228%22%20y1%3D%22168%22%20x2%3D%22168%22%20y2%3D%22168%22%20stroke%3D%22%23665d51%22%20stroke-width%3D%220.8%22%2F%3E%3C%2Fsvg%3E)Arrangement IIReconstruction of the two reflected Shuriken arrangements. Each board contains 16 kings, exactly two in every row and column. The OEIS counts the two boards separately.

****How found:**** Log rows 37–43, 59 and 97.

****Relation to claim:**** ****Stronger statement.****

****Assessment:**** This is the correct primary reference for the intended OEIS amendment.

### **F2 — A387098 already contains the statements, but not their proof reference**

Read in full text — indexed entry

****Bibliographic record:**** Hamidreza Maleki Tirabadi, OEIS sequence A387098, **The On-Line Encyclopedia of Integer Sequences**.

****Entry:**** [A387098](https://oeis.org/A387098)

****Entry author date:**** 16 October 2025.

****Retrieved internal record:**** Version marker #56, dated 3 November 2025.

****Exact location:**** FORMULA section.

****Quotation:****

> Conjecture: T(n,k) = 0 for n < 4k, except for T(1,1)=1.

The indexed entry also discusses the value 2 at the first positive position in the relevant columns and computational checks for additional values of $k$.

The retrieved entry does not contain a reference to Minevich et al. The arXiv proof was submitted approximately eleven months before the entry's author date. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

****How found:**** Log rows 1–2, 16, 21–22.

****Relation to claim:**** Same statement, already recorded as a conjecture rather than credited as a proved theorem.

****Access qualification:**** The direct OEIS page returned HTTP 403. The entry and its internal fields were read through indexed copies. I could not independently verify every historical revision or the current pending editorial draft.

### **F3 — Earlier olympiad antecedent: IMO 2010, shortlisted problem C3**

Read in full text

****Bibliographic record:**** International Mathematical Olympiad, **51st International Mathematical Olympiad, Astana, Kazakhstan, 2010: Shortlisted Problems with Solutions**, Combinatorics problem C3. Problem proposed by Russia.

****Source:**** [Official IMO shortlist PDF](https://www.imo-official.org/problems/IMO2010SL.pdf)

****Exact location:**** Pages 28–29, Problem C3 and official solution.

****Quotation:****

> There are two such arrangements.

The problem asks for the number of arrangements of 2,500 nonattacking kings on a $100\times100$ chessboard, with 25 kings in every row and column.

In the notation of A387098, the official result is

$$
T(100,25)=2.
$$

The official solution decomposes the board into $2\times2$ squares and forces the occupancy pattern.

Importantly, the proof is not intrinsically dependent on 25. Replacing the numerical parameters by $k$, $2k$ and $4k$ yields the corresponding general equality-case argument. The general formula itself is not the stated theorem of the olympiad problem. ![](https://www.google.com/s2/favicons?domain=https://www.imo-official.org&sz=32)imo-official.org+1

****Date:**** The problem belongs to the 2010 shortlist. Page 5 of the official booklet requires confidentiality until IMO 2011. The exact first online publication date was not verified; it should not automatically be described as publicly published in 2010. ![](https://www.google.com/s2/favicons?domain=https://www.imo-official.org&sz=32)imo-official.org

****How found:**** Log rows 11, 91 and 99.

****Relation to claim:**** A special case of the equality statement, with a proof that generalizes directly.

****Assessment:**** Significant earlier antecedent. The olympiad problem does not explicitly establish the full minimum-board-size result.

### **F4 — General equality-case proof from 2016**

Read in full text

****Bibliographic record:**** Martin Kochanski, answer to **Combinatorics problem, counting the number of ways to place kings on a chessboard with some restrictions**, Mathematics Stack Exchange.

****Public date:**** 2 July 2016, 15:47.

****Source:**** [Mathematics Stack Exchange, question 1846722](https://math.stackexchange.com/questions/1846722/combinatorics-problem-counting-the-number-of-ways-to-place-kings-on-a-chessboar)

****Exact location:**** Kochanski's answer, construction and final paragraphs.

****Quotation:****

> The “other” solution (B-to-T and L-to-R) is a mirror image of this one.

The answer explicitly develops the argument for an arbitrary $4n\times4n$ board, with $n$ kings per row and column.

The proof establishes the two possible patterns of orientations of the $2\times2$ blocks. This gives

$$
T(4k,k)=2.
$$

The answer concludes with the number one because it treats the reflected solution as equivalent to the original. This is a difference of counting conventions: the OEIS counts the reflected arrangements separately.

![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

****How found:**** Log rows 3–5, 81 and 99.

****Relation to claim:**** Same equality statement after resolving the symmetry convention.

****Assessment:**** This is the earliest explicitly general equality-case proof I verified in full text. It predates the 2024 preprint by more than eight years.

### **F5 — General equality-case proof from 2020**

Read in full text

****Bibliographic record:**** Deusovi, answer to Culver Kwan, **Kings on a chessboard**, Puzzling Stack Exchange.

****Public date:**** 6 June 2020, 09:39.

****Source:**** [Puzzling Stack Exchange, answer 98934](https://puzzling.stackexchange.com/questions/98933/kings-on-a-chessboard/98934)

****Exact location:**** Accepted answer, final construction and concluding sentence.

****Quotation:****

> So these are the only two solutions.

The argument considers an arbitrary board of side length $4n$ with the prescribed uniform king placements.

It proves that the block orientations must be constant within the relevant strips and that precisely two arrangements remain possible. Unlike F4, its final numerical answer is directly consistent with the OEIS convention.

The thread also links to the 2016 problem and identifies an olympiad-shortlist antecedent. The comment's identification of the shortlist year is imprecise; the official document verified in F3 is the 2010 shortlist, problem C3. ![](https://www.google.com/s2/favicons?domain=https://puzzling.stackexchange.com&sz=32)Puzzling Stack Exchange

****How found:**** Log rows 3–5, 82 and 99.

****Relation to claim:**** Same equality statement.

****Assessment:**** Independent public evidence that the general equality case was established before 2024. The thread itself acknowledges earlier related material, so it should not be assigned unconditional priority.

### **F6 — Peer-reviewed enumeration of the** $k=2$ **column, published in 2023**

Abstract only

****Bibliographic record:**** Michael Laszlo and Sumitra Mukherjee.

**Counting Star-Battle Configurations.**

**Mathematics in Computer Science**, ****17****, article 8 (2023), issue 2.

****DOI:**** [10.1007/s11786-023-00558-7](https://link.springer.com/article/10.1007/s11786-023-00558-7)

****Institutional record:**** [Nova Southeastern University repository](https://nsuworks.nova.edu/gscis_facarticles/530/)

****Publication history:****

| Event | Date |
| --- | --- |
| Received | 2 September 2022 |
| Accepted | 27 March 2023 |
| Published | 24 April 2023 |

****Exact location available:**** Publisher's abstract.

****Quotation:****

> each row and each column contains exactly two stars, and no two stars are orthogonally or diagonally adjacent.

The authors enumerate configurations for planar, cylindrical and toroidal boards. Their planar case is precisely

$$
a(n)=T(n,2).
$$

The abstract gives the following exact value:

$$
T(15,2)=106\,280\,659\,533\,411\,296.
$$

This matches A389766 and the corresponding entry in A387098. ![](https://www.google.com/s2/favicons?domain=https://link.springer.com&sz=32)Springer Nature Link+2

****How found:**** Log rows 70–76, 98; also through the reverse-related OEIS entry A400547.

****Relation to claim:**** Related only on the evidence available; exactly the $k=2$ specialization of the enumerated object.

****Access limitation:**** The article is subscription-only. Neither the publisher preview nor the institutional repository supplied the full text. I therefore cannot report whether the article explicitly proves $T(n,2)=0$ for $n<8$, or gives $T(8,2)=2$ in a table or theorem.

****Bibliographic discrepancy:**** The institutional repository gives inconsistent volume/issue metadata. The citation above follows the publisher's record and DBLP, which agree on volume 17, article 8. ![](https://www.google.com/s2/favicons?domain=https://nsuworks.nova.edu&sz=32)nsuworks.nova.edu+1

****Assessment:**** Relevant additional citation for A389766 and the enumeration history of A387098. It is not the journal version of F1.

### **F7 — Related 2022 work on binary matrices and Two Not Touch**

Read in full text

****Bibliographic record:**** George Spahn.

**Enumerating Solutions to Grid-Based Puzzles with a Fixed Number of Rows.**

arXiv:2202.06234 [math.CO], 2022; subsequently published in **Mathematics in Computer Science**.

****Sources:****

- [arXiv:2202.06234](https://arxiv.org/abs/2202.06234)
- [Full-text HTML](https://arxiv.org/html/2202.06234)

****Public date:**** 13 February 2022.

****Exact location:**** Section 5, **2 Not Touch**.

****Quotation:****

> we remove the 2 stars per region requirement, and count the number of ways to place stars on an empty grid.

The paper develops finite-state and generating-function methods for binary matrices satisfying various local adjacency restrictions.

Its generalized enumeration drops one family of uniform margin constraints. Therefore, its principal counted object differs from A387098, which requires both sets of margins simultaneously. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****How found:**** Log rows 76–77 and 98; cited as reference 7 by Laszlo and Mukherjee.

****Relation to claim:**** Related only.

****Assessment:**** Useful evidence of an established computational literature under the binary-matrix and Two Not Touch vocabulary, but not a verified proof of either target statement.

### **F8 — The general enumeration problem was explicitly posed in 2021**

Read in full text

****Record A:**** Zixun Tau, **Non-attacking kings on an* $n\times n$ *board with the same number in each row and column**, Mathematics Stack Exchange, 17 February 2021.

****Source:**** [Question 4029145](https://math.stackexchange.com/questions/4029145/non-attacking-kings-on-an-n-times-n-board-with-the-same-number-in-each-row-and?noredirect=1)

This question considers the minimum board size when rows and columns are required to contain at least a specified number of kings. That differs from the exact-margin enumeration of A387098.

No proof answering the general problem was found in the retrieved thread. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

****Record B:**** BooleanCoder, **Generalized Hertzsprung Problem**, Mathematics Stack Exchange, 4 April 2021.

****Source:**** [Question 4088583](https://math.stackexchange.com/questions/4088583/generalized-hertzsprung-problem)

****Exact location and quotation:**** Question title:

> Generalized Hertzsprung Problem

The question explicitly considers the generalization from one nonattacking king in each row and column to an equal prescribed number greater than one.

No solution to the target claims was identified in the retrieved thread. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

****How found:**** Log rows 8, 13 and 81.

****Relation to claim:**** Related only; earlier formulation of the mathematical object and minimum-size problem.

****Assessment:**** Establishes that the generalized problem was publicly discussed before the 2024 preprint and before A387098 was created.

### **F9 — OEIS cross-references and existing citation of the main paper**

Read in full text — indexed entries

All four direct cross-references listed in A387098 were investigated.

| OEIS entry | Meaning | Relationship to A387098 |
| --- | --- | --- |
| [A000012](https://oeis.org/A000012) | Constant sequence of ones | $T(n,0)=1$ |
| [A002464](https://oeis.org/A002464) | Nonattacking kings, one in each row and column | $T(n,1)$ |
| [A389766](https://oeis.org/A389766) | Exactly two kings in each row and column | $T(n,2)$, positive tail beginning at $n=8$ |
| [A389770](https://oeis.org/A389770) | Exactly three kings in each row and column | $T(n,3)$, positive tail beginning at $n=12$ |

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

#### **A002464 already cites F1**

The indexed internal record of A002464 contains a bibliographic link to:

> Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of A002464

with the four authors and arXiv identifier 2411.02251. The OEIS citation index, CiteM, also records the paper. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

This is especially important: ****the required paper is already present in the OEIS's bibliographic network, through a direct cross-reference of A387098.****

It is therefore not necessary to introduce an entirely new source into the OEIS. The missing step is to connect its Theorem 3 specifically to the general triangle.

#### **Other related entries**

| OEIS entry | Finding |
| --- | --- |
| A400547 | Counts region-partitioned one-tree puzzles with a unique solution. Explicitly cites both F1 and F6. Different counted object. |
| A389306 | Row-sum sequence related to A387098. |
| A390419 | Related enumeration with only one family of uniform margin constraints; its smaller minimum-size bound is not a contradiction. |

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

****Exact date of insertion of the F1 citation into A002464:**** Not verified.

****How found:**** Log rows 17–24 and 30.

****Relation to claim:**** Already present as linked special cases and conjectural statements; the principal proof citation appears in neighboring entries rather than in the retrieved target entry.

### **F10 — Expanded 2025 version of the principal paper**

Abstract only

****Bibliographic record:**** Igor Minevich, Gabe Cunningham, K. Aditya Karan and Joshua V. Gyllinsky.

**Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of OEIS A002464.**

SSRN, 31 pages, posted 24 October 2025.

****Indexed identifier:**** SSRN abstract 5653012.

****Exact location available:**** Indexed abstract.

****Quotation:****

> We show that each sequence starts with 2, the number of solutions for the smallest size of puzzle in each family.

The abstract describes the same two-parameter Parks family and the same minimum-size enumeration result.

![](https://www.google.com/s2/favicons?domain=https://papers.ssrn.com&sz=32)papers.ssrn.com

****How found:**** Log rows 44–51, 60–68 and 79.

****Relation to claim:**** The abstract announces the same general result as F1.

****Access and publication status:**** Attempts to retrieve the SSRN landing page, PDF and DOI resolution were unsuccessful. The indexed bibliographic record classifies it as posted content. DBLP records the original version as a CoRR preprint. ![](https://www.google.com/s2/favicons?domain=https://ouci.dntb.gov.ua&sz=32)ouci.dntb.gov.ua+1

The expanded version appears to be a revised manuscript, but this does not establish journal publication or peer review. Its theorem numbering and exact pagination remain unverified.

****Assessment:**** The requested journal version of F1 has not been verified. This is a limitation of the search, not a claim that no journal version exists.

### **F11 — Recreational puzzle literature recognized the minimum sizes by 2013**

Read in full text

****Bibliographic record:**** Thomas Snyder, **Star Battle Rules and Info**, Grandmaster Puzzles, 15 January 2013.

****Source:**** [Star Battle Rules and Info](https://www.gmpuzzles.com/blog/star-battle-rules-and-info/)

****Exact location:**** Design rules for contributors.

****Quotation:****

> the trivial sizes (4×4 for 1 star, 8×8 for 2 stars, …)

The page identifies Hans Eendebak's Star Battle as originating in the 2003 World Puzzle Championship and discusses an earlier related puzzle called Cattle.

It records the extremal board sizes as familiar facts within the puzzle-design community. It does not provide a general theorem or mathematical proof of the complete $4k$ bound. ![](https://www.google.com/s2/favicons?domain=https://www.gmpuzzles.com&sz=32)The Art of Puzzles

****How found:**** Log rows 92–93; also referenced in A400547.

****Relation to claim:**** Weaker statement and historical antecedent.

****Assessment:**** The extremal sizes were known in recreational practice considerably earlier than 2024. The original 2003 championship materials remain a possible source of earlier attribution.

### **F12 — Earlier Parks complexity work**

Read in full text

****Bibliographic record:**** K. Aditya Karan, **Parks Puzzle is NP-Complete**, Earlham College, senior capstone paper, 2020.

****Source:**** [Institutional PDF](https://portfolios.cs.earlham.edu/wp-content/uploads/2020/05/akamir16_CS488_Paper_Final.pdf)

****Exact location:**** Introduction and puzzle definition.

The paper describes tree placements with row, column and park constraints and prohibitions on neighboring trees. It focuses on computational complexity.

The relevant full-text sections examined did not establish the general $4k$ threshold or the exact two-arrangement theorem.

![](https://www.google.com/s2/favicons?domain=https://portfolios.cs.earlham.edu&sz=32)portfolios.cs.earlham.edu+1

****Date:**** 2020; exact initial public release date not independently established.

****How found:**** Backward citation chasing from F1, log row 97.

****Relation to claim:**** Related only.

### **F13 — The classical kings problem is a different extremal problem**

Read in full text

****Bibliographic record:**** Eric W. Weisstein, **Kings Problem**, MathWorld.

****Source:**** [MathWorld — Kings Problem](https://mathworld.wolfram.com/KingsProblem.html)

****Exact location:**** Formula (1).

The maximum number of nonattacking kings on an ordinary unrestricted $n\times n$ chessboard is

$$
K(n)=\left\lceil\frac n2\right\rceil^2.
$$

This is not the same problem as A387098 because there is no requirement that all rows and columns contain equal numbers.

The entry references J. S. Madachy's 1979 book and J. Watkins's 2004 book on chessboard problems. Their original full texts were not inspected. ![](https://www.google.com/s2/favicons?domain=https://mathworld.wolfram.com&sz=32)mathworld.wolfram.com

****How found:**** Log row 87.

****Relation to claim:**** Related only.

****Assessment:**** The classical unrestricted maximum must not be used as evidence for or against the sharper uniform-margin theorem.

### **3.1. Numerical comparison**

Minevich et al. give substantial numerical corroboration beyond the minimum-size theorem.

The following comparisons use F1, Section VIII, Tables I and II, and the indexed OEIS data.

| $n$ | $k$ | Minevich et al. (2024) | A387098 / column sequence | Agreement |
| --- | --- | --- | --- | --- |
| 4 | 1 | 2 | 2 | Yes |
| 5 | 1 | 14 | 14 | Yes |
| 6 | 1 | 90 | 90 | Yes |
| 7 | 1 | 646 | 646 | Yes |
| 8 | 1 | 5,242 | 5,242 | Yes |
| 9 | 1 | 47,622 | 47,622 | Yes |
| 8 | 2 | 2 | 2 | Yes |
| 9 | 2 | 664 | 664 | Yes |
| 10 | 2 | 146,510 | 146,510 | Yes |
| 11 | 2 | 31,197,434 | 31,197,434 | Yes |
| 12 | 2 | 6,798,881,226 | 6,798,881,226 | Yes |
| 12 | 3 | 2 | 2 | Yes |
| 13 | 3 | 42,732 | 42,732 | Yes |
| 14 | 3 | 596,777,194 | 596,777,194 | Yes |
| 16 | 4 | 2 | 2 | Yes |
| 17 | 4 | 3,758,020 | 3,758,020 | Yes |

![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+3

Additionally, the 2023 journal article F6 gives the same value as A389766 at $n=15$:

$$
106\,280\,659\,533\,411\,296.
$$

These multiple large-number agreements make a coincidental identification of different enumeration problems exceptionally unlikely.

### **3.2. Disagreements, corrections and qualifications**

I found no valid mathematical counterexample to either requested statement. I did identify the following issues that should be distinguished from contradictions.

****1. Symmetry convention in the 2016 proof.****

F4 gives one arrangement when mirror images are identified. A387098 counts two. Both refer to the same two oriented boards.

****2. A typographical error in Section VIII of the 2024 preprint.****

The authors introduce

$$
g=\gcd(c,r),\qquad c'=\frac cg.
$$

The condition

$$
0<c'i<4c
$$

is then accompanied by a parenthetical range $0<i<g$. Algebraically, the correct range is

$$
0<i<4g.
$$

Theorem 3 itself states the correct dimensions. This is an error in the subsequent explanatory parametrization, not a contradiction of the theorem.

****3. The singleton exception.****

The zero-count summary in Section VIII does not restate the exception at $c=r=1$, $m=n=1$. Theorem 3 explicitly includes it, as does A387098. The OEIS amendment should preserve that exception.

****4. Boundary conditions.****

The cylindrical and toroidal enumerations in F6 count different objects. Their smaller counts do not contradict the planar-board sequence.

****5. Truncated columns and offsets.****

A389766 begins with its positive tail at $n=8$; A389770 begins at $n=12$. A387098 uses a triangular indexing convention that omits certain structural zeros. Numerical comparisons must be made at the corresponding $(n,k)$ coordinates, not by flattened term position.

### **3.3. Citation-chasing assessment**

The following summarizes the citation and historical paths established by the search.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20330%20370%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22165%22%20y1%3D%2254%22%20x2%3D%22165%22%20y2%3D%2278%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%22165%22%20cy%3D%2278%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22128%22%20x2%3D%22165%22%20y2%3D%22152%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%22165%22%20cy%3D%22152%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22202%22%20x2%3D%22165%22%20y2%3D%22236%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%22165%22%20cy%3D%22236%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Cline%20x1%3D%2280%22%20y1%3D%22226%22%20x2%3D%22111%22%20y2%3D%22236%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%22111%22%20cy%3D%22236%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22286%22%20x2%3D%2280%22%20y2%3D%22316%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%22316%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Cline%20x1%3D%22165%22%20y1%3D%22286%22%20x2%3D%22249%22%20y2%3D%22316%22%20stroke%3D%22%23929292%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%22249%22%20cy%3D%22316%22%20r%3D%222%22%20fill%3D%22%23929292%22%2F%3E%3Crect%20x%3D%2276%22%20y%3D%226%22%20width%3D%22178%22%20height%3D%2248%22%20rx%3D%228%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22165%22%20y%3D%2224%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3E2010%20IMO%20shortlist%20C3%3C%2Ftext%3E%3Ctext%20x%3D%22165%22%20y%3D%2240%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESpecific%20equality%20case%3C%2Ftext%3E%3Crect%20x%3D%2276%22%20y%3D%2278%22%20width%3D%22178%22%20height%3D%2250%22%20rx%3D%228%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22165%22%20y%3D%2297%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3E2016%20Kochanski%3C%2Ftext%3E%3Ctext%20x%3D%22165%22%20y%3D%22113%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EGeneral%20equality%20proof%3C%2Ftext%3E%3Crect%20x%3D%2276%22%20y%3D%22152%22%20width%3D%22178%22%20height%3D%2250%22%20rx%3D%228%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22165%22%20y%3D%22171%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3E2020%20Deusovi%3C%2Ftext%3E%3Ctext%20x%3D%22165%22%20y%3D%22187%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETwo%20oriented%20arrangements%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%22207%22%20width%3D%2275%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2242%22%20y%3D%22220%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E2023%3C%2Ftext%3E%3Ctext%20x%3D%2242%22%20y%3D%22232%22%20font-size%3D%228.5%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3Ek%20%3D%202%20study%3C%2Ftext%3E%3Crect%20x%3D%2288%22%20y%3D%22236%22%20width%3D%22190%22%20height%3D%2250%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22183%22%20y%3D%22255%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3E2024%20Minevich%20et%20al.%3C%2Ftext%3E%3Ctext%20x%3D%22183%22%20y%3D%22271%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EBoth%20claims%2C%20rectangular%20theorem%3C%2Ftext%3E%3Crect%20x%3D%226%22%20y%3D%22316%22%20width%3D%22146%22%20height%3D%2245%22%20rx%3D%227%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%2279%22%20y%3D%22334%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EA002464%3C%2Ftext%3E%3Ctext%20x%3D%2279%22%20y%3D%22349%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EPaper%20already%20cited%3C%2Ftext%3E%3Crect%20x%3D%22177%22%20y%3D%22316%22%20width%3D%22146%22%20height%3D%2245%22%20rx%3D%227%22%20fill%3D%22%23888888%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23888888%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22250%22%20y%3D%22334%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E2025%3A%20A387098%3C%2Ftext%3E%3Ctext%20x%3D%22250%22%20y%3D%22349%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EMissing%20proof%20reference%3C%2Ftext%3E%3C%2Fsvg%3E)Chronology of relevant results. Connecting lines indicate the relationship between the results, not necessarily documented direct citations between their authors.

The 2024 preprint also traces the $k=1$ problem to Severin Hertzsprung's work in 1887 and discusses later enumeration by Riordan (1965) and Abramson and Moser (1967).

These classical works are ****known from citations**** in the inspected preprint. Their original texts were not fully verified, so no assertion is made that they either contain or omit the all-$k$ theorem.

Backward citation chasing from the 2023 Star-Battle article led to George Spahn's 2022 work, F7. Forward citation searches identified the expanded 2025 manuscript and relevant OEIS links.

The search did ****not**** reach a demonstrably exhaustive citation-chasing fixed point. In particular, inaccessible citation-index queries prevented complete identification of all later citing works.

## **4. Answers**

### **Q1. Is the statement, or a stronger one, already established? Where, by whom, when?**

****Answer: Yes. Both statements are proved.****

The decisive source is Minevich, Cunningham, Karan and Gyllinsky, **Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of A002464**, arXiv:2411.02251, ****Theorem 3****, Section VII, pages 7–8, submitted 4 November 2024.

The theorem is stronger because it covers rectangular grids and independent row and column quotas.

The equality case has earlier antecedents in IMO 2010 C3, an explicit general proof in 2016, and another general proof in 2020.

The earliest verified all-parameter theorem establishing both assertions is the 2024 preprint. Absolute historical priority cannot be assigned conclusively.

****Confidence:**** High for establishment of both statements; medium for earliest publication attribution.

****Findings:**** F1, F3, F4, F5, F11.

### **Q2. Is it already in the OEIS?**

****Answer: Yes as a statement and numerical pattern; apparently not as a credited theorem in A387098 itself.****

The exact missing-reference issue is confirmed in the retrieved indexed entry.

The principal paper is already cited in A002464, a direct cross-reference of A387098, and also in A400547.

The $k=2$ and $k=3$ enumerations are separately recorded in A389766 and A389770. They agree numerically with the paper.

The state of any pending editorial draft of A387098 could not be established.

****Confidence:**** High regarding the indexed entry and neighboring citations; low regarding current unpublished revisions.

****Findings:**** F2, F9.

### **Q3. Is the statement contradicted anywhere?**

****Answer: No mathematical contradiction was identified.****

The stronger published preprint theorem proves both statements.

The apparent difference between one arrangement and two arrangements in the 2016 answer is a symmetry convention. The parametrization typo and omitted singleton exception in Section VIII of the 2024 preprint do not affect Theorem 3.

No differing planar-board numerical value was found among the compared records.

****Confidence:**** High in the validity of the statements; medium in the completeness of the contradiction search.

****Findings:**** F1, F3–F6 and Section 3.2 of this report.

### **Q4. Is the object known under another name or in another field?**

****Answer: Yes. The object is established in the Parks and Star Battle puzzle literature.****

Equivalent or closely related names include:

- Unrestricted tree configurations of $(k,k)$-tree Parks puzzles.
- Region-free $k$-star Star Battle configurations.
- Two Not Touch configurations when $k=2$.
- Generalized Hertzsprung configurations.
- Nonattacking king configurations with uniform margins.
- Binary matrices with constant margins and forbidden adjacent ones.

Under the Parks vocabulary, both Q1 and Q2 have affirmative answers: the theorem is proved in F1, and its paper is already linked within the OEIS.

Under Star Battle vocabulary, F6 establishes a peer-reviewed enumeration study of the $k=2$ column before the all-parameter preprint. Earlier puzzle-design literature also recognizes the minimum board sizes.

No competing result contradicting the exact-margin problem was found under these alternative names.

****Confidence:**** High.

****Findings:**** F1, F6–F9, F11.

### **Q5. Is someone working on it now?**

****Answer: There is evidence of recent work on the broader enumeration family, but no verified evidence of an independent current effort to prove these two already-established statements.****

The strongest recent evidence is the expanded 31-page manuscript by the same four authors, posted on SSRN on 24 October 2025.

The original 2024 preprint also identifies broader questions for subsequent investigation, including asymptotic growth, recurrence relations and explicit enumeration formulas.

No independent preprint within the searched 24-month period was verified as presenting a new proof of the specific $4k$ threshold or two-arrangement theorem.

The available GitHub, Zenodo and citation-index searches did not establish an eligible independent current project. They were not exhaustive.

****Confidence:**** Medium regarding continued work by the original authors; low regarding the absence of other current researchers.

****Findings:**** F1, F9, F10.

## **5. Verdict**

known-missing

The proposed mathematical statements are established prior art. Both follow immediately by setting $c=r=k$ in Theorem 3 of Minevich, Cunningham, Karan and Gyllinsky's 2024 preprint. The paper states the minimum board size, preserves the singleton exception, constructs the two extremal arrangements and proves their uniqueness. Its numerical tables match A387098. Although the paper is already cited elsewhere in the OEIS, the retrieved target entry retains the conjectural wording without the corresponding proof reference. An attribution and reference correction, rather than a new mathematical discovery claim, is therefore appropriate.

### **Recommended OEIS reference line**

The following is sufficient to support the intended submission:

Writing

Igor Minevich, Gabe Cunningham, K. Aditya Karan, and Joshua V. Gyllinsky, [Parks: A Doubly Infinite Family of NP-Complete Puzzles and Generalizations of A002464](https://arxiv.org/abs/2411.02251), arXiv:2411.02251 [cs.CC], 2024. See Theorem 3, Section VII, pp. 7–8.

### **Recommended replacement for the conjectural formula**

Writing

T(n,k) = 0 for n < 4k, except for T(1,1) = 1. T(4k,k) = 2 for k >= 1. These statements follow from Theorem 3 of Minevich et al. (2024), by taking c = r = k.

The 2016 and olympiad sources may optionally be mentioned as earlier antecedents of the equality case. They are not necessary for the minimal reference amendment because the 2024 theorem establishes both assertions together.

I would not substitute an unverified journal citation for the confirmed arXiv reference.

## **6. Not covered**

The central mathematical question has been resolved, but the full systematic-search protocol could not be completed to exhaustion.

| Area | Remaining limitation |
| --- | --- |
| OEIS live access | Direct retrieval returned HTTP 403. Indexed copies were used. |
| OEIS history | Full revision history and pending editorial draft were not retrieved. |
| OEIS numerical searches | Native full-prefix, middle-run, shifted and difference searches were attempted but blocked. |
| zbMATH Open | Direct native search was inaccessible; web-indexed searches are not an adequate replacement for a complete database search. |
| Google Scholar | Native search was inaccessible. |
| OpenAlex and Crossref | API queries did not produce usable records. |
| Semantic Scholar | No usable comprehensive citing-work list was obtained. |
| Journal version of F1 | No peer-reviewed version was verified. The 2025 SSRN version is documented only through its indexed abstract and bibliographic record. |
| F6 full text | Laszlo and Mukherjee's 2023 journal article was paywalled. Its abstract and references were inspected. |
| SeqFan | Native archive access failed; indexed web searches were performed. |
| Erdős Problems | Access restrictions prevented comprehensive direct inspection. |
| Citation closure | Backward and forward searches were undertaken, but a verified fixed point was not reached. |
| Historical literature | Original Hertzsprung, Riordan, Abramson–Moser, Kotěšovec, Madachy and Watkins texts were not exhaustively examined. |
| Puzzle archives | Original 1999 Cattle and 2003 Star Battle championship materials were not fully examined. |
| Recent research | The 24-month period was searched through indexed results, not a comprehensive date-filtered export of all relevant scholarly records. |
| Repositories | GitHub and Zenodo were searched through public indexing; complete repository contents, commit histories and unindexed projects were not systematically examined. |
| AI-generated results | No exhaustive survey of collections of mathematical results produced by AI agents was completed. |
| Languages | English was searched extensively; Russian, French and German were searched selectively. Danish, Dutch, Japanese, Chinese and other mathematical-literature traditions were not systematically searched. |
| Search counts | Complete per-query record totals and screening counts were unavailable. NR is used rather than fabricated counts. |

All work was read-only. No contact was made with authors or OEIS editors, no registration or login was performed, and no lab-associated material was treated as independent prior art.

****Final assessment:**** The missing-reference question is resolved with high confidence. The uncompleted portions of the search limit claims about absolute historical priority, current unpublished OEIS changes and subsequent journal publication; they do not undermine the identification of the exact theorem needed for A387098.
