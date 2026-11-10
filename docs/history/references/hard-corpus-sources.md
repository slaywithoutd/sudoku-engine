_Research record, 2026-11-10. This is not a decision: nothing here is approved, no dataset was downloaded and no puzzle was added to the repository._

# Hard classic corpus: sources and licences

## 1. Why this record exists

D101 records that the M2.5 calibration missed three of six gates partly because the corpus has no public hard classic puzzles: plan task T13 verified no licence, so tier 3 and above are rare (94 accepted tier ≥ 3 states across the 310 held-out cases). `docs/ideas.md` parks the learned technique selector until, among other things, "a larger hard-puzzle corpus with a verified licence" exists. The engine design (spec 2026-09-17 §3.9) asked for ≥ 1,000 public hard classic puzzles with a verified licence and named Royle's 17-clue collection as the candidate.

This record answers two questions: where such a corpus can come from, with the licence of each candidate read at its primary page, and what it would cost to generate hard puzzles in the repository instead.

## 2. What "hard" has to mean here

The engine orders techniques by tier (`web/src/solver/techniques/manifest.ts`). Tiers 0 to 2 cover singles, locked candidates, subsets, basic fish, XY-, XYZ- and W-wings, turbot patterns and remote pairs. Tier 3 is colouring and 3D Medusa, tier 4 is finned and complex fish, WXYZ-wings, chains, loops and ALS, tier 5 is Sue de Coq, aligned exclusion, fireworks, SK loops, Exocet, Tridagon and templates, and tier 6 is forcing chains and nets, whips, braids and the uniqueness techniques.

A puzzle is useful for calibration when the engine **accepts** steps of tier 3 or higher on it. Three consequences follow, and they shape the verdicts below.

- No external rating equals the engine's tier. A rating selects candidates; only a run of the engine labels a puzzle.
- "Hard for a backtracking solver" and "few clues" are different properties from "needs advanced techniques". The repository's own 17-clue case and its anti-brute-force grid both solve at tier 0 (`docs/history/m26-benchmark.md` on the branch `feat/m26-hardening`, Explain, highest tier tried 0).
- The very hardest published puzzles are poor calibration positives today. In the M2.6 progress record (task T05, same branch) AI Escargot yields one tier 4 fish and Inkala 2012 nothing above tier 0, even with the whole 60M-unit budget that was the default at the time; only Golden Nugget reaches a tier 5 step. Such puzzles make the expensive detectors run to their caps without a hit. The middle of the range, puzzles that need a few chain, ALS or fish steps and then solve, is where positives come from.

## 3. How the sources were checked

All pages were read on 2026-11-10. Static pages were fetched as text; pages that need a browser (Kaggle, the Wayback Machine, the Players' Forum, magictour over plain HTTP) were read in a browser. File sizes come from the hosts' own metadata (GitHub contents listing, Kaggle dataset metadata). No dataset file was downloaded or opened, so every statement about the content of a file is the publisher's, not a measurement. The requests carried no personal or project detail.

A statement on a third-party page is not treated as the licence. Where the primary page could not be reached, or was read only in part, the entry says so and section 9 collects every such case.

Verdicts use four values: **usable**; **usable with conditions**; **unclear** (no terms are published, or the published terms cannot cover all of the content); **not usable** (the published terms or the content itself rule the source out for this purpose). A verdict is about the terms. Whether a source is also hard enough is stated separately.

## 4. Candidate sources

### 4.1 Summary

| # | Source | Size | "Hard" means | Licence as published | Verdict |
| --- | --- | ---: | --- | --- | --- |
| A | Sudoku Exchange Puzzle Bank | 893,916 (119,681 in `diabolical.txt`) | Sukaku Explainer rating per puzzle; diabolical is ≥ 5.0 | public-domain dedication (Unlicense text) | usable |
| B | Kaggle, 3 million puzzles with ratings (Radcliffe) | 3,000,000 | search-tree depth of a solver, 0 to 8.5 | CC0 | usable |
| C | tdoku `unbiased` set | 1,000,000 | none; minimal puzzles sampled uniformly within each clue count | BSD-2-Clause on the repository | usable with conditions |
| D | Royle's 17-clue collection | 49,151 | 17 givens only | CC BY 2.5, read from a 2013 archive capture | usable with conditions |
| E | Berthier's controlled-bias collection | 5,926,343 | W, B and SER ratings per puzzle | GPL-3.0 | usable with conditions |
| F | HoDoKu regression and exemplar libraries | over 1,000 test cases | one named technique per case | GFDL 1.3 on the page, GPLv3 on the program | unclear (regression library); usable with conditions (exemplars) |
| G | magictour lists (top1465 and others) | 1,465 | the compiler's own search-based rating | compiler disclaims copyright; third-party entries included | unclear |
| H | Players' Forum "hardest" database | over 2 million | Sudoku Explainer rating, top of the scale | no terms | unclear |
| I | The complete 17-clue list (49,158) | 49,158 | 17 givens only | none found for the part beyond Royle's | unclear |
| J | Norvig's `top95.txt`, `hardest.txt` | 95 and 11 | hard for his solver; a web search | no terms; lists come from others | unclear |
| K | Hugging Face `sudoku-extreme` and `sudoku-extreme-1k` | 4,254,780 and 21,100 | tdoku backtrack count | no tag; `odc-by` tag on a re-pack | unclear |
| L | Hugging Face `Ritvik19/Sudoku-Dataset` | 17,001,130 | undefined 0/1 column | Apache-2.0 tag over mixed sources | not usable |
| M | Kaggle, 4 million easy-to-hard | 4,000,000 | clue count | CC BY-NC-SA 4.0 | not usable |
| N | Kaggle 1 million and 9 million | 1,000,000 and 9,000,000 | no rating; not a hard source | CC0 | usable |
| O | Sudoku-Bench `nikoli_100` | 100 | handmade | none shown; project discontinued | unclear |

### 4.2 A. Sudoku Exchange Puzzle Bank

- **What and who.** A GitHub repository, `grantm/sudoku-exchange-puzzle-bank`, <https://github.com/grantm/sudoku-exchange-puzzle-bank>. The README says the puzzles were computer generated for the Sudoku Exchange web site with the QQWing software and then graded with Sukaku Explainer.
- **Size and rating.** Four files sorted by Sukaku Explainer rating: `easy.txt` below 1.5, `medium.txt` below 2.5, `hard.txt` below 5.0, `diabolical.txt` at 5.0 and above. Each record is 100 bytes: a 12-byte hash, the 81-digit puzzle and the rating as `nn.n`. From the file sizes in the GitHub listing that gives 100,000, 352,643, 321,592 and 119,681 puzzles. The rating travels with each puzzle, so a subset can be chosen by rating before any engine run.
- **Licence.** README: "The data set is dedicated to the public domain." `LICENSE.txt` is the Unlicense text adapted to data and opens with "free and unencumbered data set released into the public domain"; it allows copying, modifying, publishing and distributing for any purpose. Its dedication paragraph still says "software", a leftover of the template; the opening sentence and the README leave no doubt that the data is meant.
- **Redistribution and calibration.** Both allowed without conditions. The publisher generated the puzzles, so there is no upstream compiler whose terms could differ. QQWing is GPL software, and the FSF's GPL FAQ states that program output is "not, in general, covered by the copyright on the code" (<https://www.gnu.org/licenses/gpl-faq.html#WhatCaseIsOutputGPL>).
- **Verdict: usable.** Record the repository URL, the commit read, the licence text and the per-puzzle rating.
- **Limits.** Random generation tops out well below the forum lists, so the exotic tier 5 patterns (Exocet, SK loops, Tridagon) will be rare or absent. Whether the puzzles are minimal was not checked.

### 4.3 B. Kaggle, "3 million Sudoku puzzles with ratings"

- **What and who.** A Kaggle dataset by David Radcliffe, <https://www.kaggle.com/datasets/radcliffe/3-million-sudoku-puzzles-with-ratings>, one CSV of 535.89 MB with columns `id`, `puzzle`, `solution`, `clues`, `difficulty`.
- **Size and rating.** 3,000,000 puzzles with 19 to 31 clues, most between 23 and 26. The page defines the difficulty as the "average search tree depth over 10 attempts" of an automated solver; 43 % rate zero and the maximum is 8.5. This is a search measure, not a technique measure.
- **Licence.** The page shows "CC0: Public Domain". The puzzles were generated with Blagovest Dachev's generator (<https://github.com/dachev/sudoku>, GPL version 3 or later); as above, a program's licence does not reach its output.
- **Redistribution and calibration.** Both allowed without conditions.
- **Verdict: usable.** The rating can only pre-filter (drop the 43 % at zero); the engine has to label everything else. Downloading from Kaggle needs a signed-in account, which is the user's to provide.

### 4.4 C. tdoku benchmark data, `unbiased` set

- **What and who.** tdoku is Tom Dillon's fast solver, <https://github.com/t-dillon/tdoku>. Its benchmark data is `data.zip` (73,172,132 bytes) in the repository root, described in `benchmarks/README.md`. The repository licence is BSD-2-Clause, "Copyright (c) 2019, Tom Dillon". Neither README says anything about the licence of the data.
- **The sets.** `kaggle` (100,000 puzzles sampled from the Kaggle 1 million set), `unbiased` (1,000,000 minimal puzzles drawn by tdoku's own sampler), `17_clue` (49,158), `magictour_top1465` (1,465), `forum_hardest_1905` (over 2 million), `forum_hardest_1905_11+` (the subset rated above 11.0 by Sudoku Explainer), `forum_hardest_1106` (376), and two sets of invalid or multi-solution grids for solver testing.
- **What the BSD licence covers.** A repository licence cannot grant more than the packager holds. Eight of the nine sets are other people's lists, and the README attributes them to Kaggle, Royle, magictour and members of the Players' Forum. The puzzle lists among them are judged at their own entries (N, D and I, G, H). Only `unbiased` is the author's own output.
- **`unbiased`: what it is.** One million minimal puzzles drawn by tdoku's own sampler, uniform among minimal puzzles "conditional on the number of clues"; the README adds that the sampler over-samples low-clue puzzles in a quantifiable way. There is no rating. The README calls the set "generally *very easy* because hard puzzles are rare", which is a statement about backtracking.
- **Expected yield.** Not known. The published technique statistics for minimal puzzles (section 5.2) describe a top-down generator; this sample is drawn differently, and its tilt towards low clue counts points to the easier side. A pool of a million minimal puzzles should still hold many that need tier ≥ 3, but that is an expectation, not a measurement of this file.
- **Redistribution and calibration.** BSD-2-Clause allows redistribution with the copyright notice and the licence text retained, and does not restrict use.
- **Verdict for `unbiased`: usable with conditions.** Keep the BSD-2-Clause notice and the copyright line with the copied data, and obtain the author's confirmation that the licence covers the data file: the licence file does not mention data, so that reading is an inference.

### 4.5 D. Royle's 17-clue collection

- **What and who.** Gordon Royle, The University of Western Australia: pairwise inequivalent puzzles with 17 givens, "mainly produced by my own software" with a few hundred contributed by others. The page read states 49,151 puzzles and offers the file `sudoku17`.
- **Primary page.** `http://school.maths.uwa.edu.au/~gordon/sudokumin.php`. That host and the later `staffhome.ecm.uwa.edu.au` host no longer resolve. The text was read from the Wayback Machine capture of 2013-10-19, <https://web.archive.org/web/20131019184812/http://school.maths.uwa.edu.au/~gordon/sudokumin.php>.
- **Licence.** The page says the collection "may be freely used provided appropriate attribution is made" to Gordon Royle and The University of Western Australia, and that it is "licensed under a Creative Commons Attribution 2.5 License", linked to `creativecommons.org/licenses/by/2.5/`.
- **Redistribution and calibration.** CC BY 2.5 grants a perpetual licence to reproduce, distribute and make derivative works. Clause 4(b) requires keeping the copyright notice and giving the author's name, the title and the licensor's URI, and identifying the use in a derivative work. A copy in a public repository is therefore allowed if it carries that attribution and stays under CC BY 2.5 rather than the repository's MIT licence. The licence places no restriction on use, so calibration is allowed. Whether a table fitted on the puzzles is a derivative work that must carry the credit is not settled; giving the credit regardless costs nothing.
- **"Hard".** Only in clue count. tdoku's README says of the same puzzles: "About half of them can be solved with naked and hidden singles only." The other half is unrated.
- **Verdict: usable with conditions.** Attribution to Gordon Royle and UWA, the CC BY 2.5 notice and the source address. Two cautions: the licence was read from a 2013 archive capture only (unverified against a live page, section 9), and the yield of tier ≥ 3 puzzles is unknown and probably modest. This was the spec's named candidate. The licence statement T13 did not have has now been read; whether an archive capture is sufficient evidence is for the user to decide (section 7.2). Either way the collection does not by itself supply a hard corpus.

### 4.6 E. Berthier's controlled-bias collection

- **What and who.** Denis Berthier, `Controlled-bias_Sudoku_generator_and_collection`, <https://github.com/denis-berthier/Controlled-bias_Sudoku_generator_and_collection>, a companion to his CSP-Rules solver. The README describes "A large collection (~6M) of minimal Sudoku puzzles" from a generator whose bias is known, 5,926,343 puzzles in 129 sub-collections.
- **Rating.** The richest of any source: per-puzzle files for the W, gW, B and gB ratings (the length of the longest whip or braid a solution needs), the Sudoku Explainer rating and clue counts. The associated paper (arXiv:1111.4083, Table 2) gives a mean SER of 4.29 for the collection.
- **Licence.** README: the repository is "distributed under the GNU GPL v3.0 license"; the sidebar shows GPL-3.0. There is no separate statement for the puzzle files.
- **Redistribution and calibration.** GPL-3.0 allows redistribution under the same licence. Copied files would stay GPL-3.0 inside a repository that is otherwise MIT, which changes what the repository's licence statement can say and needs a decision by the owner. Running a calibration on the data is not restricted. Whether a table fitted on GPL data is a derived work is not settled and is not for this record.
- **Verdict: usable with conditions.** The condition is accepting GPL-3.0 material in the repository, or using the collection without redistributing it (section 7.3).

### 4.7 F. HoDoKu libraries

- **What and who.** HoDoKu, Bernhard Hobiger's solver and trainer. The home page states "HoDoKu is open software licensed under the GPLv3." The libraries page, <https://hodoku.sourceforge.net/en/libs.php>, offers `reglib-1.3.txt`, a regression library with one test case per technique instance (over 1,000 cases in version 1.0, each with givens, candidates and the expected eliminations), and `exemplars-1.0.txt`, puzzles that exemplify specific techniques.
- **Licence.** The page footer reads "All material on this page is licensed under the GNU FDLv1.3". The files themselves were not opened. The page also says of the regression cases that "many have been taken from forums and libraries all over the internet".
- **Redistribution and calibration.** The GFDL allows redistribution under the GFDL with its notices and does not restrict use. It can only cover what the author holds.
- **Verdict: unclear for the regression library**, by the rule applied to G: the page licence cannot cover cases taken from forums, and those cases are not marked. **Usable with conditions for the exemplars**, which the page says were mostly computed with HoDoKu's own batch mode; the condition is carrying GFDL 1.3 material in the repository. Both are a poor fit in any case. The GFDL is a documentation copyleft with notice requirements that sit badly in an MIT repository, and the regression cases are single positions, closer to the engine's technique fixtures than to a calibration corpus.
- **HoDoKu as a tool.** The home page says the generator produces puzzles in configurable difficulty levels and can be set so that "every new generated sudoku will contain that technique". Puzzles generated this way would be ours (program output, as in A). It would be a new offline tool, which needs the user's approval under the project rules.

### 4.8 G. magictour lists

- **What and who.** Guenter Stertenbrink's page <http://magictour.free.fr/sudoku.htm> (last updated 21 November 2005; reachable over plain HTTP only): `top1465` ("1465 hardest sudokus sorted by rating"), `top95`, `topn87`, `topn234` and older lists such as `top870` and `top2365`. The rating is his own program's and is search based.
- **Terms.** A section headed "copyright discussion" says "no copyright on this webpage, on the programs or sudokus" and that the puzzles were "gathered from webpages, forums or generated by myself". It adds that some people claim copyright on sudokus and that some of those may be in the lists.
- **Verdict: unclear.** The compiler waives whatever is his, and says himself that part of the content is not. The entries cannot be separated. The size matches the spec's target of 1,000, which makes this the most tempting of the unclear sources; the difficulty is hard for a 2005 solver, not a technique rating.

### 4.9 H. Players' Forum "hardest sudokus" database

- **What and who.** The thread "The hardest sudokus (new thread)" on the Enjoy Sudoku Players' Forum, <http://forum.enjoysudoku.com/the-hardest-sudokus-new-thread-t6539-600.html>. The forum member champagne maintains a database fed by many contributors and publishes releases as zip files in a personal cloud folder. The post of 7 January 2019 announces `ph_1901.zip`: "The file contains now 2 105 149 puzzles". tdoku's `forum_hardest_*` sets are snapshots of it.
- **"Hard".** The top of the Sudoku Explainer scale; the posts speak of additions rated 11.4 to 11.8.
- **Terms.** None in the posts. The page footer carries only the forum software notice and a FAQ link.
- **Verdict: unclear.** This is the plain case of a forum list with no terms, with many contributors besides. Using it would need permission from the maintainer, and the maintainer may not be able to speak for every contributor. It is also the least useful source for calibration positives today (section 2), although it is the only place where the exotic tier 5 patterns exist in number.

### 4.10 I. The complete 17-clue list

tdoku's `17_clue` set has 49,158 puzzles. Its README says Royle compiled the collection and that members of the Players' Forum completed it and proved it complete between 2017 and 2022, with a link to a forum thread (<http://forum.enjoysudoku.com/scan-solution-grids-for-17-clues-as-of-blue-t34012-165.html#p323538>). That thread was not read, and no terms for the puzzles beyond Royle's 49,151 were found. **Verdict: unclear** for the difference, and unverified (section 9); use Royle's own file (D) if 17-clue puzzles are wanted.

### 4.11 J. Norvig's files

Peter Norvig's essay <https://norvig.com/sudoku.html> links `top95.txt`, which is the magictour list, and `hardest.txt`, described as "eleven puzzles I found under a search for" hardest sudoku. The page carries no licence statement. `hard1`, already in the evaluation corpus, is the hardest of a million grids his own program generated and is not a proper puzzle. **Verdict: unclear** for the two lists; they add nothing over G.

### 4.12 K, L, O. Hugging Face

The first 97 results of a dataset search for "sudoku" were read with their licence tags. None combines an explicit licence, original puzzles and a technique-based rating.

- **K. `sapientinc/sudoku-extreme`** (<https://huggingface.co/datasets/sapientinc/sudoku-extreme>, 4,254,780 rows): no licence tag. The card says the puzzles were "collected from the Sudoku community", names the tdoku benchmarks and the Players' Forum as sources, and defines the rating as the number of backtracks tdoku needs. **`sapientinc/sudoku-extreme-1k`** (<https://huggingface.co/datasets/sapientinc/sudoku-extreme-1k>, 21,100 rows) carries an `odc-by` tag and an empty card; its `source` column holds tdoku set names. A tag on a re-pack does not license the lists underneath it. **Verdict: unclear**; go to the primaries (C, G, H).
- **L. `Ritvik19/Sudoku-Dataset`** (<https://huggingface.co/datasets/Ritvik19/Sudoku-Dataset>, 17,001,130 rows): tagged Apache-2.0, built from four Kaggle sets and about 2,000 scraped puzzles. The card itself says "each source may have its own licensing terms", and one of the four is the non-commercial set M. The `difficulty` column is 0 or 1 with no definition. **Verdict: not usable**: as a whole it contains set M, which is ruled out, and its difficulty column says nothing. Its usable parts are B and N at their primaries.
- **O. Sudoku-Bench `nikoli_100`**: 100 handmade classic puzzles provided by Nikoli. The dataset page (<https://huggingface.co/datasets/SakanaAI/Sudoku-Bench>) returned an authorisation error, and the GitHub repository (<https://github.com/SakanaAI/Sudoku-Bench>) shows no licence and the note "This project has been discontinued." **Verdict: unclear**, and unverified (section 9): no terms could be read.

### 4.13 M, N. Other Kaggle sets

- **M. "4 Million Sudoku Puzzles Easy-to-Hard"** (<https://www.kaggle.com/datasets/informoney/4-million-sudoku-puzzles-easytohard>): licence "CC BY-NC-SA 4.0". Difficulty is the clue count, 62,500 puzzles for each count from 17 to 80, and the page says some solutions are not unique. **Verdict: not usable.** The content rules it out: the grids are not all proper puzzles, and clue count is not difficulty. The terms would be a problem as well. Unlike the copyleft of E, the non-commercial term limits what anyone downstream may do with the copied data, which contradicts the commercial use the repository's MIT licence grants.
- **N. "1 million Sudoku games"** (Kyubyong Park, <https://www.kaggle.com/datasets/bryanpark/sudoku>) and **"9 Million Sudoku Puzzles and Solutions"** (Vopani, <https://www.kaggle.com/datasets/rohanrao/sudoku>): both "CC0: Public Domain" in Kaggle's dataset metadata; the rendered pages were not read (section 9). Redistribution and calibration are unrestricted. Neither has a rating, and tdoku's README describes its sample of the first as solved by naked singles alone. **Verdict: usable**, and not a hard source.

### 4.14 Not examined

Commercial and editorial sources (newspapers, books, apps, SudokuWiki's weekly puzzles), Sukaku Explainer (an LGPL-2.1 rater, not a puzzle collection), and dataset hosts other than Kaggle and Hugging Face beyond one search, which found only a mirror of B.

The evaluation corpus already holds named third-party grids (AI Escargot, Inkala 2012, Golden Nugget, a Wikipedia grid, Norvig's `hard1`, a Royle 17-clue puzzle). `web/tests/solver/bench/README.md` records that their licence was not verified and that they are test data under D103. They were not re-examined here, with one observation: if entry D's licence is relied on, the `seventeen` case's source string credits Royle but not UWA or the licence.

## 5. Generating hard puzzles ourselves

### 5.1 What the generator produces

`classicCase(seed)` in `web/tests/solver/bench/generate.ts` does three things.

1. It takes a complete grid: the exact-cover oracle's first solution of the empty grid, transformed by a digit permutation, row and column shuffles within and across bands, and transposition.
2. It visits the 81 cells once in random order and removes each given whose removal keeps the solution unique under the independent oracle, never going below 17 givens.
3. It returns the result with `license: "repository-generated"` and its seed.

One pass is enough to make the puzzle minimal, because a given that cannot be removed stays unremovable as other givens disappear. There is one exception: a given is also kept when the oracle's node limit ends a uniqueness check without an answer, so minimality holds only where every check was conclusive. The committed corpus is consistent with minimal puzzles: the 340 classic cases have 21 to 28 givens, mean 24.7, and the floor of 17 is never reached. This is the standard "top-down" generator of the literature.

### 5.2 Why the output is mostly easy

- **Nothing selects for difficulty.** The generator never rates a puzzle; it keeps every seed that yields a unique puzzle.
- **Random minimal puzzles are mostly easy.** Berthier measured one million puzzles from a top-down generator of the same design (arXiv:1111.4083, Tables 1 to 3). 41.76 % are solved by singles alone and 53.8 % by singles and whips of length 1; 32.3 % need whips of length 3 or more, 15.5 % length 4 or more, 3.2 % length 5 or more and 0.77 % length 6 or more. The mean Sudoku Explainer rating is 3.77, against an estimated 4.73 for all minimal puzzles: top-down generation is biased towards easier puzzles.
- **The corpus is small.** At those rates 340 puzzles hold perhaps 50 to 110 that need anything past the basic techniques, split over a calibration and a held-out partition.
- **One solution class.** Step 1 only applies validity-preserving symmetries to a single base grid, so every classic case sits on the same solution grid up to symmetry. This limits diversity; whether it also limits difficulty is not known.
- **Budget, at M2.5 costs.** The M2.5 runs spent about 87k units per Explain selection, so many runs ended on the budget before a logical stop (226 of 310 held-out pairs were censored at 16M units, among them 14 of the 79 classic held-out cases). M2.6 brings a basic step to about 7.5k units.

The repository records no tier distribution for the generated classic cases, so the engine's own acceptance rate has to be measured. The whip lengths above are a proxy, not the engine's tiers.

### 5.3 What generating for tier 3 and above needs

- **Generate, rate with the engine, keep by highest tier.** Rejection sampling in two stages: a cheap first stage that runs tiers 0 to 2 only and rejects everything they solve, then a full `explain-fair@3` run on the survivors that records the highest tier with an accepted step and the families that fired. This needs M2.6 merged (tier cap, work-unit budgets, stop reason), and a way to restrict a run to tiers 0 to 2 or to cut it at a small budget.
- **Random solution grids.** Replace the single base grid with a randomised search for a complete grid, so cases stop sharing one solution class.
- **Quotas per family.** The spec's fitting threshold is ≥ 200 positive states per technique family. Keeping by "contains a step of family X" until each family has its quota serves that directly.
- **Neighbourhood search.** From a kept hard puzzle, move one or two givens, keep the variant when it is unique and rates at least as hard. This raises the yield at the top of the scale, where rejection sampling is slowest, at the price of correlated cases that must share a source group.
- **Symmetry transformations of puzzles we may use.** Digit relabelling, line and band permutations and transposition give equivalent puzzles with the same technique requirement. They add no information for calibration and are a leak if copies fall on both sides of the partition: `corpus-schema.ts` partitions by the hash of the puzzle string, so two forms of one puzzle hash differently. They are useful for one thing, checking that the engine's result does not depend on orientation. If they are used, the partition must be taken from a canonical form or from the source group.
- **A caution on selecting by the engine.** Keeping a puzzle because the engine found a tier ≥ 3 step conditions the corpus on what the current detectors find. `docs/ideas.md` already says a model must not be trained on the quantity it is evaluated on. An external rating (A's Sukaku Explainer rating, E's W rating) gives a label the engine did not produce, which is an argument for a mixed corpus.

### 5.4 Rough cost per accepted puzzle

Unit costs are from `feat/m26-hardening:docs/history/m26-implementation-progress.md` and `m26-benchmark.md` (Intel Core i5-1345U, mains). The acceptance rates are the proxies of section 5.2. Nothing below was measured for this record, and no generation or rating run was made.

| Quantity | Value | Source |
| --- | --- | --- |
| Basic step | 7.1k to 7.5k units | T04 |
| Singles-only puzzle, Explain end to end | 78 steps, about 0.6M units (derived: 78 × 7.3k); 0.35 to 0.47 s in the fast state, 1.2 to 1.3 s in the slow state | T04 |
| Tier 3 and 4 search | about 5.5 µs per unit | T05 |
| Whole-run rate on hard grids, Explain | 137k units per second at the slowest, about 320k at the fastest | T08 benchmark rows |
| Tier cap | 100,000 units per job per state, about ten tier 3 and 4 jobs | T05 |
| Hard grid, Explain run to the 7.2M-unit budget | 23 to 53 s | T08 benchmark |
| Exact count of a unique puzzle by the engine | under 20 ms | T02 |
| Generating one candidate | not recorded; up to 82 uniqueness checks on the test oracle, which is not the engine's exact count; assumed 1 s | assumption |

- **Stage 1** (generate, then tiers 0 to 2): 1.4 to 2.3 s per candidate from the table (1 s assumed for generation plus a singles-level run). 2 to 4 s is used below, to allow for the tier 1 and 2 detectors running to exhaustion on a stalled state, which no record measures.
- **Stage 2** (full run on a survivor): a few hard states at up to 1M units each, 10 to 40 s; a puzzle that stalls costs the whole budget.
- **Per accepted tier ≥ 3 puzzle**, if 15 % to 32 % of candidates survive stage 1 and every survivor yields an accepted tier ≥ 3 step: 2 to 4 s divided by the rate, plus stage 2, so roughly **15 to 70 seconds of one core**. A set of 1,000 costs about 4 to 20 core-hours. Survivors on which the engine stalls without such a step add stage 2 cost and no puzzle, so the real figure is higher by a stall rate that is unknown.
- **Per puzzle beyond tier 4.** The statistics have no proxy for the tier 5 pattern techniques, and the spec says random generation almost never reaches tier 5 and above. As a stand-in for "not solved by short chains", whips of length 5 or more and 6 or more cover 3.2 % and 0.77 % of top-down puzzles (whips themselves are tier 6 in the manifest). At rates of 0.8 % to 3 %, one accepted puzzle takes 30 to 125 candidates through stage 1 and 5 to 40 of them through stage 2, so roughly **2 to 35 minutes of one core**, around ten minutes in the middle; a set of 200 costs tens of core-hours. The engine's tier 5 and 6 detectors are a known limit (M2.6 T05), so the real yield is probably lower.

A pilot over 1,000 seeds would replace every proxy in this section with a measurement, at a cost of about an hour of one core for stage 1 plus stage 2 on the survivors. Timings need the power state recorded and the suite idle.

## 6. The copyright question

Whether a puzzle grid, or a compilation of grids, is protected at all differs by jurisdiction and is not settled here. The magictour page argues at length that it probably is not; Royle's page asserts Australian copyright and then licenses the collection. This record reports licences and terms as published and treats the absence of terms as "unclear", not as permission. The question would matter only if the project chose to use a source on the argument that no permission is needed, and that choice belongs to the user.

## 7. Recommendation

### 7.1 Which sources, in what order

1. **Generate in the repository, with rating and selection (section 5.3).** It has no licence question, fits the existing schema and seeds, and can target families by quota. Start with the 1,000-seed pilot once M2.6 is merged.
2. **Add the Sudoku Exchange Puzzle Bank's `diabolical.txt` (A) as the public, independently rated set.** It is the only large source that is dedicated to the public domain by the party that generated it and carries a technique-based rating per puzzle. A sample of 1,000 or more, stratified by rating, would correspond to the spec's target of at least 1,000 public hard classic puzzles with a verified licence (§3.9), if the user accepts the dedication as that verification, and it gives a label the engine did not produce.
3. **Hold B, C and D in reserve.** Radcliffe's CC0 set (rated by search depth only) and tdoku's `unbiased` set (unrated) are large pools without a technique rating, worth using only if 1 and 2 leave families short. Royle's 17-clue collection is usable under attribution but is a clue-count set, not a hard set.

For the exotic tier 5 patterns, only the forum database (H) has them in number, and it is unclear. The options are to ask the maintainer for permission, to use Berthier's GPL-3.0 collection (E) under one of the modes in 7.3, or to rely on generation with neighbourhood search. Recommended: generation first, and E's top-rated tail only if generation cannot fill a family.

Not recommended: G, H, I, J, K, O and F's regression library without written permission; L and M at all; N and F's exemplars, because they add nothing for this purpose.

### 7.2 To be confirmed by the user before anything is downloaded

- That a public-domain dedication by the generating party (A) counts as the "verified licence" D101 and `docs/ideas.md` ask for, and likewise CC0 (B).
- Each download as its own action, with file, source and size: `diabolical.txt`, 11,968,100 bytes, from the GitHub repository in A; if wanted, `sudoku-3m.csv`, 535.89 MB, from Kaggle (needs the user's account); tdoku's `data.zip`, 73,172,132 bytes, which also contains the unclear sets and would have to be unpacked selectively.
- Whether third-party puzzles are committed to the public repository or kept outside it (7.3).
- Where attribution lives: a third-party notice next to the corpus, and per-case fields for licence, source address, upstream revision and external rating. `CorpusCase.license` is typed as the literal `repository-generated` today, and the schema has no attribution or rating field.
- For C: the author's confirmation that the BSD-2-Clause licence covers the data file.
- For D: whether an archive capture from 2013 is enough evidence of the licence, or whether to write to the author or the university first.
- For E: whether GPL-3.0 material may enter the repository at all.
- A `D<n>` entry for the choice (read the last number on `master` first). D101 already states what follows: a new corpus hash, a new sampling run and a new policy version under D094.

### 7.3 Two ways to hold third-party puzzles

- **Committed**: the puzzles sit in the corpus file with their licence fields. Reproducible offline and visible to anyone who clones; requires terms that allow redistribution: A and B without conditions; C and D under their notices and with the doubts recorded in their entries; E under GPL-3.0.
- **Referenced**: the repository holds only hashes, upstream line numbers and a fetch-and-verify script; the puzzles stay on the developer's machine. Nothing is redistributed, at the price of a corpus that cannot be rebuilt if the upstream disappears. This mode does not by itself make an unclear source usable: the local copy and the calibration still rest on terms that were never stated.

## 8. Open questions

1. What share of top-down minimal puzzles does the engine label tier ≥ 3, ≥ 4 and ≥ 5? Only the pilot answers this.
2. How does the Sukaku Explainer rating map to the engine's tiers? The two orders differ (the engine places uniqueness techniques at tier 6 and subsets of every size at tier 1), so a rating threshold for sampling A has to come from a rated sample, not from the scale.
3. Are the puzzles in A minimal, and does it matter for calibration?
4. Does the single base grid in `completeGrid` limit the difficulty of what the generator can reach, or only its diversity?
5. Should the partition move from the puzzle hash to a canonical form or the source group before any transformed or neighbourhood-derived case is added?
6. How many positives per family are needed for the parked selector? The spec's threshold is 200 per fitted family; the corpus size follows from the rarest family that is to be fitted.
7. Does the tdoku author confirm that the BSD-2-Clause licence covers the `unbiased` data?
8. Is there a live primary page for Royle's collection, and where is the authoritative copy of the `sudoku17` file?
9. Would the forum maintainers grant permission for a bounded sample of their database, and could they speak for the contributors?
10. Should the `seventeen` case in the evaluation corpus carry the full CC BY 2.5 attribution, and should the other named grids be replaced by cases with a verified licence?

## 9. Unverified entries

- **D, Royle.** Licence read from the 2013-10-19 archive capture only. Both university hosts fail to resolve; a 2023 capture of the later address did not render. Whether the `sudoku17` file itself is archived was not checked.
- **I, complete 17-clue list.** No terms found; the count and its history rest on tdoku's README, whose linked forum thread was not read.
- **H, forum database.** The thread page was read; the cloud folder was not opened, and the forum's registration terms were not read.
- **C, tdoku.** The per-set descriptions were read through a summarising fetch; only the sentences quoted above are verbatim. The sizes of the two solver-test sets were not captured.
- **A, Sudoku Exchange.** Puzzle counts are derived from file sizes and the stated record length, not from the files. QQWing's GPL version and whether its output is minimal were not captured.
- **N, Kaggle 1 million and 9 million.** Licence read from Kaggle's dataset metadata, not from the rendered pages.
- **O, Sudoku-Bench.** The dataset page could not be read.
- **F, HoDoKu.** Only the page-level licence statement was read; the library files were not opened.
- **E, Berthier.** The README and the paper's Tables 1 to 3 were read; the collection's files and its own statistics files were not.
- **K and L, Hugging Face.** Cards and tags only; the search listing was read for its first 97 results.
- **Sudoku Explainer scale.** No rating table was read; statements about what a rating implies are limited to the thresholds the sources state.
- **Section 5.4.** Every cost figure is an estimate from recorded unit costs and published proxies.
