# Detector performance on tiers 4–6 — proposal

Status: **proposed, not approved.** No decision number is assigned; see §11. Drafted 2026-11-10 from the M2.6 records and the 2026-10-22 investigation. **No new measurement was taken for this draft**: every figure below is quoted from an existing record or is arithmetic on constants in the code, and every expected effect is a hypothesis until task P01 measures it.

Related: [M2.6 engine hardening](2026-09-22-m26-engine-hardening.md) (D103), [technique selection and a single Solve view](2026-10-22-technique-selection-and-solve-views.md) (proposed), [technique coverage matrix](../history/superpowers/specs/2026-09-12-m2-technique-coverage.md), [engine architecture](../solver/architecture.md), [scheduling](../solver/scheduling.md), [parked ideas](../ideas.md), [decisions](../decisions.md) D042, D049, D055, D056, D061, D063, D073, D094, D095, D101, D102, D103.

## 1. Objective and non-goals

M2.6 accepted a known limit in its task T05: on AI Escargot and Inkala 2012, Explain reaches tier 5 and finds no tier-5/6 step, and its record names "detector performance on tiers 5–6" as a candidate follow-up. This milestone is that follow-up, to be sequenced **after M2.6 merges**.

Objective: on hard classic grids, every expensive detector **settles** each state within the default budget. Settled means one of two honest outcomes: a checked step, or `exhausted` (no step inside the profile bounds). Today the heavy detectors end `capped` or `interrupted`, which says nothing either way (D042: partial work establishes neither a step's absence nor exhaustion). Three measurable aims:

1. **Time per work unit** of the heavy detectors goes down, with no change to any trace.
2. **Work units per state** to reach a first proposal or exhaustion go down.
3. **No detector is stopped by an accounting constant** (a fixed workspace reservation) before its search bound.

Non-goals:

- No new techniques, aliases or coverage rows, and no change to a declared bound of C01–C33 or U01–U05 (chain length 24, generalized positions 12, fish sizes 7/4, the C33 tuple allowance and the rest stay as the coverage matrix declares them).
- No change to proof checking: grammars, named validators, primitives, the checker, count independence (D049 as restated by D103) and Perfect (D056) are untouched. Discovery stays untrusted; only how it searches changes.
- **D094 is kept.** A behavioural change needs a new policy or profile version. No trace changes under an existing id, and every existing golden trace stays byte-identical.
- D055 is kept: Explain still prefers simpler proofs, and the tier order does not change.
- Not in scope: technique selection (the 2026-10-22 proposal), learned selection ([ideas](../ideas.md) §1), UI work (the result contract of M2.6 §4.5 already reports exhausted, capped and not started), the variant families K01/K02, the conditional profile's own budgets.

## 2. Evidence

All of it exists already. Paths are under `web/src/solver/`; line numbers are those of `feat/m26-hardening` at `71887c8`, the form that will be on `master`. Among the technique and index files cited, only `techniques/fish.ts` differs from `master` today; the scheduling files and `classic-run.ts` were rewritten by M2.6. The M2.6 progress record (`docs/history/m26-implementation-progress.md`, "M2.6 progress" below) and the M2.6 benchmark exist only on that branch until it merges.

| Record | What it measured |
| --- | --- |
| M2.6 spec §2 (2026-09-21, pre-M2.6 code) | Escargot, 5 min: one finned fish at 14 s, then 286 s with no step. `c08` used 61M units without exhausting; `c09`, `c12`, `c17` 5.5M each; the 14 tier-5/6 jobs stayed `pending`. |
| M2.6 progress, T05 | Under `explain-fair@3`, Escargot, Inkala 2012 and Golden Nugget reach tier ≥ 5 within 15 s. Only Golden Nugget records a tier-5/6 step (`c31`; at 1.16M units by the T08 review). Escargot finds one tier-4 fish (`c07`) and Inkala nothing above tier 0, **also with a 60M-unit budget** (the work cut ended the runs at 243 s and 319 s, mains). The chain and forcing detectors (`c22`–`c28`) each spend more than 1.5M units without a step, and **`c22` and `c28` stop on the workspace byte limit**. Tier-3/4 search costs about 5.5 µs per unit on mains. The basic fish (`c06`) went from 944k to 12k units on Inkala once it enumerated only admissible cover sets, behind `@3`. |
| M2.6 progress, T04 | "Trace-preserving" was defined as unchanged job-level accounting. Keeping discovery cursors across `advance()` was **not done** because it is not trace-preserving under `@1`/`@2`. |
| M2.6 progress, T08, and [benchmark](../history/m26-benchmark.md) (on the branch) | Defaults: 120 units per ms (7.2M units at the 60 s preset), tier cap 100,000 units per job per state. Whole-run rate 137k–200k units/s in Chromium. At 60 s all three hard grids end `tier-cap` or `work-limit` with highest tier tried 6. |
| 2026-10-22 proposal §2 (`master`-era code, one machine, one run, probe outside the repository) | CPU profile of a default run: ≈ 22 s of ≈ 42 s self time in `techniques/fish.ts` (`coverPatterns`, `sizePatterns`, `ordered`, `combinations`). With the fish jobs removed: `pattern-contracts.ts` ≈ 8 s, `bent-subsets.ts` ≈ 4 s, `chains-runtime.ts` ≈ 4 s, and still no step in 208 s. Per-technique outcome on the state after step 28 (236 candidates): see F3. |

**The 2026-10-22 puzzle is AI Escargot.** It is the same grid as the `escargot` case of `web/tests/solver/bench/eval-corpus.json` (blanks written `.` there, `0` in the corpus), and its 28 steps (26 basic, one Hidden Single, one Finned fish) are the Escargot result of both M2.6 records. That proposal read it as "a second instance of the same stall"; it is the same instance. Its per-technique table is therefore evidence about Escargot after step 28. That this state equals the stall state of today's `explain-fair@3` run is likely (same 28 steps) and not recorded; P01 checks it. The acceptance of that proposal's task S5 (count and solution against the oracle) is already met by the corpus case; the stall expectation S5 asks for is not recorded in the corpus.

**What the records do not establish.** No record shows that a tier-5/6 step exists on the stall states of Escargot or Inkala inside the profile bounds. No record attributes time below file level except for `fish.ts`. No record says which reservation makes `c22` and `c28` hit the byte limit. Only three corpus cases leave tier 0 in Explain (T03: 7 solved, 3 incomplete; the benchmark table shows highest tier 0 for the solved ones), so every statement about hard grids rests on three puzzles.

## 3. Findings

| # | Finding | Source | Code that causes it |
| --- | --- | --- | --- |
| F1 | **Work units are scheduling inputs, so "same proposals in the same order" does not preserve a trace.** In Explain the first job of the active tier to buffer a checked step ends the selection, and jobs are served in 256-unit quanta ranked by estimates; a job that charges fewer units reaches its proposal in an earlier quantum and can win a selection another job used to win. Two proposals that land in one quantum are compared, so the step can change even with one job in the tier. Under `explain-fair@3` the per-state cap is also counted in units, and the golden traces themselves run under a work cap. | The code, and T04's definition. T05 gated the `c06` enumeration behind `@3`; that change also reorders candidates, so it is a precedent for gating, not evidence for this claim. | `scheduling/select.ts:580-587` (return on the first buffered step), `:638-641` (choice inside a quantum), `:600-628` (cap on `stateWork`), `:358` (detector work limit = remaining budget); `scheduling/policy.ts:38-75`; `scheduling/work.ts:20` |
| F2 | **The known limit is stated in units, so a change that keeps every charge cannot remove it.** The same units give the same result at any speed. Faster units only shorten wall time. | T05 (60M units, same outcome) | as F1 |
| F3 | **Whether a step exists is open, and for part of tier 6 the only record says no.** On Escargot's state after step 28 the 2026-10-22 probe ran each technique alone. *Exhausted, no proposal*: `c22` (≈ 96 s), `c24` (≈ 17 min), `c25`, `c26`, `c28`, and `c19`, `c20`, `c29`–`c32`. *No proposal inside the probe's time cap*: `c27` and `c23` (20 min), `c21`, `c17`, `c12`, `c09` (10 min each), `c08` (150 s). *Stopped by a fixed bound*: `c33`. One step earlier (after step 27), `c24`–`c27` and `c33` each produced 1 to 4 elimination steps when run alone with the singles, as did `c07`, the step the run takes. For Inkala there is no per-technique record. | 2026-10-22 §2. The probe names techniques by the first alias of each coverage row (`manifest.ts`); the mapping to rows is this draft's reading. | — |
| F4 | **`c22` and `c28` stop on the workspace byte limit, and every reservation they make is a worst-case constant.** The workspace has 64,000,000 bytes and 100,000 entries for the whole run, shared by every live cursor. Reservations are held while a generator is suspended: 3,000,000 bytes per breadth-first search, 1,500,000 per alternative of a split or clause, 600,000 per open case branch, 5,000,000 per compilation, 6,000,000 up front for `c28`. By arithmetic, `c28` services up to 15 cursors round-robin and with positive binary clauses only can hold about 48 MB at once (seven search cursors at 2 × 1.5 MB plus one 3 MB search each, plus the 6 MB; indexes excluded). `c22` alone stays near 22 MB. Hypothesis: what binds is the sum held by the suspended tier-6 jobs, not one job; the probe of F3 ran both alone to exhaustion. Under `explain-fair@3` an interrupted job from tier 3 up counts as settled and is never reopened on that state. Which reservation is refused, and what the other jobs hold then, was not recorded. | T05 | `classic-run.ts:223`, `:393`; `techniques/forcing-runtime.ts:74`, `:219`, `:277`; `techniques/or-runtime.ts:44`, `:141`, `:182`, `:299`, `:312-341`, `:354`; `scheduling/select.ts:538-540`; `scheduling/ledger.ts:167-175` |
| F5 | **State-level structures are rebuilt by every job, on every state, and on every reopen.** Each detector builds its own implication index and graph; nothing is shared between jobs. `advance()` closes every cursor. A capped cursor is closed to free its workspace and restarts from scratch with a doubled cap, so a share of the units a reopened job has spent repeats ground an earlier round covered: a third after one reopen, approaching half after several (geometric sum, not a measurement). All heavy descriptors watch `all`, so any accepted step invalidates their result. | T04 "not done"; T05 reopen rule | `buildImplications` at `techniques/pattern-runtime.ts:123`, `chains-runtime.ts:452`, `forcing-runtime.ts:200`, `kraken-runtime.ts:28`, `nets-runtime.ts:119`, `:129`, `:185`, `or-runtime.ts:301`, `als-runtime.ts:398`, `set-runtime.ts:130`, `unique-runtime.ts:155`; record cost `indexes/implications.ts:179`, `indexes/workspace.ts:209-211`; `scheduling/select.ts:531-551`, `:572-576`, `:771`; watches `chains-runtime.ts:439`, `forcing-runtime.ts:345`, `generalized-runtime.ts:378`, `pattern-runtime.ts:117` |
| F6 | **Forcing reachability is recomputed.** `ForcingGraph.paths` is a full search to depth 24 that copies the whole path for every visited node. `c22` reruns it for every alternative of every split: a positive candidate is searched up to five times (digit, cell and three unit splits) plus once with the single-digit filter. `c24` searches from every candidate before it enumerates a single fish, then again per target. `c28` searches the same clause alternatives once per cursor, six of them differing only in grammar. The three jobs share nothing. | T05 (`c22`–`c28` > 1.5M units each); 2026-10-22 (`c22` ≈ 96 s, `c24` ≈ 17 min to exhaust) | `forcing-runtime.ts:69-107` (`:84` depth, `:96` copy), `:134-185`, `:221-245`; `kraken-runtime.ts:38-63`, `:77`; `or-runtime.ts:51-52`, `:145-146`, `:330-341` |
| F7 | **Chain search re-walks and scans.** Iterative deepening over link counts 3 to 24 from every start event re-walks every shorter prefix at each length. A weak step tests every event of the graph, with string comparisons, charging one unit per event tested. Each completed path scans all cells × symbols for effects, once per cut for loops. Group membership is tested by scanning every pair of all-different scopes. `c17` runs three family cursors, each preparing its own graph. | M2.6 §2 (`c17` 5.5M units without exhausting); 2026-10-22 (`chains-runtime.ts` ≈ 4 s; `c17` no proposal in 10 min) | `chains-runtime.ts:404-414`, `:383-402` (`:388` all events, `:390` charge), `:193-225`, `:256-283`, `:179-191`, `:468-471` |
| F8 | **Generalized chains repeat the same tree per grammar and per length.** Lengths 1 to 12 restart from every target. Each node rebuilds its sets, builds and sorts a variable map, and tests conflicts by scanning every all-different scope. The clock is read on every tick. The six grammars share one walk and differ only in per-node rules (arity filters, allowed witnesses, the t closing rule), yet each of six grammar cursors in three jobs walks its own tree; how far the trees overlap is not measured. Each plan opens a hypothetical session and reserves 5,000,000 bytes. | T05; 2026-10-22 (`c27` no proposal in 20 min) | `generalized-runtime.ts:172-176`, `:186-205`, `:135-159`, `:211-212`, `:223-230`, `:240-242`, `:35-41`, `:42-61`, `:393-403`; `csp-variables.ts:83-90` |
| F9 | **Nets redo propagation and index builds.** Each candidate, in each of three modes, gets a new branch DAG that maps the whole retained proof. After every accepted branch step all five basic detectors restart from scratch (up to 810 rounds). Dynamic mode rebuilds two implication indexes and graphs after every published step, the parent's included, although the parent does not change. The three modes repeat the same base propagation per candidate. | 2026-10-22 (`c23` no proposal in 20 min) | `nets-runtime.ts:52-62`, `:253-269`, `:109-145`, `:393-419` |
| F10 | **Finned and complex fish enumerate a full cross product.** For the simple families every base set of size *n* is paired with every cover set of size *n*: at most 48,456 pairs per symbol and orientation over sizes 2 to 7, 872,208 per pass by arithmetic. T05 measured 944k units for that enumeration in `c06` on Inkala and replaced it for `c06` under `@3` only; `c07` still uses it under every policy. Per-symbol geometry is rebuilt by every size cursor, uncharged; every set is sorted with `localeCompare`; incidence is recomputed with array scans. Mixed fish draw base sets from up to 27 houses (17,550 at size 4). `c24` reuses both searches. | 2026-10-22 profile (≈ 22 s of 42 s; a `master`-era run that never left tier 4 and still included the old `c06` enumeration in the same functions, so it does not separate `c07` from `c06`, `c08` and `c09`); M2.6 §2 (`c08` 61M units); T05 | `techniques/fish.ts:546`, `:566-577`, `:596-650`, `:478-503`, `:348-359`, `:264-276`, `:312-314`, `:390-456`, `:872-892` |
| F11 | **Bent subsets enumerate every cell subset before testing it.** All subsets of sizes 1 to 6 of the eligible cells are generated and charged; the symbol-count test comes after selection. With 57 unsolved cells that is up to 40.9M subsets of sizes 4 to 6, more than five times the default budget. | M2.6 §2 (`c12` 5.5M units); 2026-10-22 (`bent-subsets.ts` ≈ 4 s; `c12` no proposal in 10 min) | `techniques/bent-subsets.ts:17-35`; `indexes/workspace.ts:264-284`; `techniques/pattern-contracts.ts:56-57` |
| F12 | **`pattern-contracts.ts` (≈ 8 s) is attributed at file level only.** The file holds discovery helpers and the named validators the checker runs. The record does not say which. | 2026-10-22 profile | `techniques/pattern-contracts.ts` |
| F13 | **The forcing, net, Kraken and generalized-chain detectors read the real clock on every tick**, and not the scheduler's injected clock (chains and fish do not read it). M2.6 removed the same pattern from selection after a profile attributed 13.5 % to it. A detector invocation that outlives `limits.timeMs` is interrupted by wall time even under a fake clock; with caps doubling per reopen this may be reachable. No record attributes a result to it. | M2.6 §2 (selection profile) | `forcing-runtime.ts:191-196`, `generalized-runtime.ts:35-41`, `kraken-runtime.ts:19-24`, `nets-runtime.ts:387`, `:424`; contrast `scheduling/select.ts:153-164` |

Bounds that are fixed constants today: workspace 64,000,000 bytes and 100,000 entries; tier cap 100,000 units doubled per reopen (`scheduling/work.ts:54-57`, `select.ts:600-603`); quantum 256; chain and forcing depth 24; generalized positions 12, groups 4; net rounds 810, nesting 2; fish sizes 7 and 4, fins 4; bent sizes 4 to 6; the C33 allowance of 100,000 tuple tests per revision (`indexes/templates.ts:7`); and the byte reservations of F4. The structural ones are profile bounds and stay (§1). The reservations and the cap are accounting and are candidates.

## 4. What "trace-preserving" means here

F1 forces a finer split than "trace-preserving or behavioural".

| Class | Definition | Identity | Can it remove the known limit? |
| --- | --- | --- | --- |
| **A** | Every detector yields the same event stream: the same work events with the same units at the same points, the same proposals, the same terminal event, and the same workspace reservations. Only time per unit changes. | Every existing id; traces identical even under a binding budget. | No (F2). |
| **B** | Every detector yields the same proposals in the same order, with fewer units or smaller reservations. | New identity only (F1). Old ids keep the old charges. | Yes, if a step exists or exhaustion becomes affordable. |
| **C** | Search order, staged bounds, early exit, cursor retention, scheduler interplay. | New identity only. | Yes, same condition. |

A first reading files "cheaper enumeration that yields the same proposals in the same order" under trace-preserving. By F1 that holds for one detector alone and not for a run, so it is class B here. A cache can stay in class A only if it **replays the recorded charges and reservations** of the work it skips.

## 5. Candidate changes by family

Ranked inside each family by expected effect over risk. "Effect" is a hypothesis in every row; P01 decides which rows are worth a task.

### 5.1 Shared

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| S1 | Size reservations by what is stored, not by worst-case constants (the D102 pattern): the path search, per-alternative storage, compilation. | B | `c22` and `c28` stop being interrupted; their proposal sequence continues past today's cut and they end `exhausted` or `capped` (F4). | The cut may be cross-job (F4): one job's smaller reservations do not help if the others keep theirs, so it is done for all tier-6 jobs together. A larger live set can still hit the real limit later; needs a high-water record. |
| S2 | One implication index and derived graph per state, owned by the selection as `SourceIndex` is (D095), leased read-only through `DiscoveryContext` (D073). Class A if each job replays today's charges and reservations; class B if it is charged once. | A / B | Removes one build per job per state (F5). | Lifetime and `completeFor` on same-revision prefix growth; hypothetical views in nets cannot share it. |
| S3 | Read the clock once per *N* ticks in detectors, through the injected clock. | A | Removes a per-unit system call (F13). | Time stop becomes coarser by *N* ticks. |
| S4 | Integer and bitset keys in place of string keys and per-node sorts, with the canonical order computed once by the **same comparator**. | A | Lower time per unit in every family. | `localeCompare` order differs from numeric order; a silent reorder changes traces. The event differential (P02) is the gate. |
| S5 | Resume a capped job instead of restarting it: keep the cursor when its lease is small, or give detectors a resume position. | C | Removes the re-walk of F5. | Retained workspace across tiers; interacts with S1. |
| S6 | Narrower watches (for example per symbol for single-digit families) so an untouched result stays `exhausted` across states. D061 already calls global invalidation "initially conservative". | C | Fewer restarts per accepted step. | Unsound reuse is a missed step, not a wrong one, but it breaks coverage claims; needs cold-rebuild differentials (D061). |

### 5.2 Fish (`c07`, `c08`, `c09`, shapes of `c24`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | Cache per-symbol geometry per invocation; house incidence and peers as bitmasks; no per-set sort. | A | Lower time per unit in the functions where the 2026-10-22 profile put ≈ half of a `master`-era run; the share on today's `@3` run is not measured. | Order drift (S4). |
| 2 | Admissible cover sets for `c07`, as T05 did for `c06`: covers must hold every crossing line of a non-fin base support. Class B if emitted in the rank order of today's enumeration, else C. | B / C | Large cut in units; the `c06` precedent was 944k to 12k on Inkala. Not measured for `c07`. | A wrong admissibility rule drops a fish: proposal-set differential against the old enumeration. |
| 3 | Reject base sets of mixed fish by necessary conditions before any cover search. | B | Fewer units in `c08`/`c09`. | Same as 2. |
| 4 | Per-symbol exhaustion memo across states (S6). | C | Fewer restarts. | S6. |

Not proposed: dropping sizes 5 to 7 as "equivalent to smaller fish". Row C06/C07 requires named discovery of every size.

### 5.3 Chains and loops (`c16`, `c17`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | Weak adjacency and path membership as bitsets; the loop over all events and its charges stay. | A | Lower time per unit. | Low. |
| 2 | Iterate weak neighbours only, in canonical order. | B | Fewer units per node (F7). | Order must equal today's filter order. |
| 3 | Effects from the common-peer bitsets of the two ends, not a scan of all candidates. | B | Up to 729 fewer units per completed path and cut. | Low. |
| 4 | One prepared graph for the three `c17` cursors. | B | Two fewer preparations per invocation. | Low. |
| 5 | Layered search that stores the frontier per length instead of re-walking shorter prefixes. | C | Removes the re-walk of iterative deepening. | Memory grows with the frontier; order inside a length must be defined. |
| 6 | Length staging tied to cap rounds, with S5. | C | A reopened job continues at the next length. | Changes which chain is found first; D055 still holds inside the tier. |

### 5.4 Forcing, Kraken and OR forcing (`c22`, `c24`, `c28`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | S1 for the 3,000,000, 1,500,000 and 5,000,000-byte reservations. | B | The F4 cut disappears. | S1. |
| 2 | Memoise the search per signed literal per invocation and store predecessors instead of path copies. Class A with replayed charges; class B charged once. | A / B | Removes the repeats of F6: up to five per candidate in `c22`, six or more per clause in `c28`. | Stale reuse across views is excluded by scoping the memo to one invocation. |
| 3 | A state-level reachability cache shared by `c22`, `c24` and `c28` (with S2). | B | One search per literal per state across three jobs. | S2. |
| 4 | Kraken: evaluate reachability on demand for the (target, fin) pairs the fish search asks for. | B | Avoids a search per candidate before the first shape (F6). | The predicate must stay pure so shapes keep their order. |
| 5 | Target scan by intersecting per-branch reachable sets. | B | Fewer units per split. | Low. |

### 5.5 Generalized chains (`c25`–`c27`, inserted OR whips of `c28`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | Conflict test through the peer table; linked variables precomputed per candidate; incremental path state; S3. | A | Lower time per unit in the innermost loops (F8). | S4. |
| 2 | Build CSP variables and incidence once per state for the three jobs. | B | Two fewer builds per state. | S2. |
| 3 | Store partial chains per length instead of restarting from length 1. | B / C | Removes the re-walk across lengths. | Memory; needs a lease and a defined fallback. |
| 4 | Walk the widest grammar of a job once and classify each closed chain by the narrowest grammar it satisfies. Rests on the hypothesis that the narrower grammar's plans are all reachable from the wider walk (F8); a plan-sequence comparison in P02 confirms or kills it. | C | One tree per job instead of two. | Changes which alias is proposed first; the named grammars must still reject relabelling (coverage §4). |
| 5 | Length staging tied to cap rounds, with S5. | C | As 5.3 #6. | As 5.3 #6. |

### 5.6 Nets (`c23`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | Build the parent index and graph once per invocation; one shared base map of the retained proof with a per-candidate overlay. Replayed charges. | A | Removes the rebuilds of F9. | Low. |
| 2 | An untrusted bitmask propagation of the same five rules as a pre-filter: only assumptions it refutes go through the checked branch path. | B | Most candidates never open a session. | The filter must reach the same fixed point as the checked path or it hides a proposal: differential on proposals. |
| 3 | Reuse the base propagation of a candidate across the three modes. | B | Up to two thirds less propagation. | The proof DAG depends on step order; reuse must reproduce it. |

### 5.7 Bent subsets (`c12`) and templates (`c33`)

| # | Change | Class | Expected effect | Risk |
| --- | --- | --- | --- | --- |
| 1 | Domain masks and popcounts instead of rebuilt digit lists. | A | Lower time per unit. | Low. |
| 2 | Prune during extension: a partial set whose symbol union exceeds six cannot complete. | B | Cuts most of the 40.9M subsets of F11. | The rule is a necessary condition of the row's own definition; differential on proposals. |
| — | `c33` stops at its declared allowance of 100,000 tuple tests. That is a profile bound (§1); not a candidate. | — | — | — |

`pattern-contracts.ts` (F12) gets no candidate until P01 attributes its time. If the time is in the named validators it is proof checking and out of scope.

## 6. Measurement plan (task P01, before any engine change)

- **Cases.** From `web/tests/solver/bench/eval-corpus.json`: `escargot`, `inkala-2012` and `golden-nugget` as the hard grids; `easy`, `hidden-singles`, `seventeen`, `anti-brute-force`, `random-57`, `poisoned-42`, `poisoned-43` as controls that must not move; all 131 cases for trace identity. The corpus has no other case above tier 0.
- **States.** For each hard grid, the final state of an `explain-fair@3` run at the default limits (Escargot after 28 steps, Inkala after 27, Golden Nugget after 28), plus Escargot after step 27 and Golden Nugget before its `c31` step. States are reproduced by replaying the run with a fake clock, never stored as candidate dumps. P01 first checks that Escargot's stall state is the one the 2026-10-22 probe used (236 candidates, 24 cells filled).
- **Positive controls.** The technique fixtures of the heavy rows (`web/tests/solver/fixtures/C07.json` to `C09`, `C12`, `C16`, `C17`, `C21` to `C28`; each record has givens and a pre-state): states where the named step is known to exist, for "units to first proposal". Which records are productive and reachable from the original clues is read from the fixtures in P01.
- **Per detector, alone, on each state** (own workspace at the default limits, and once with unlimited bytes): terminal status and reason; units to first proposal; units to exhaustion or to the cap; units by phase (index build, graph preparation, enumeration, compilation, checking); enumeration nodes per length; searches run and distinct literals searched (F6); workspace high-water in bytes and entries by lease, and the reservation that was refused.
- **Existence check.** Each of `c08`, `c09`, `c12`, `c17`, `c21`–`c28` alone on each stall state to `exhausted` or to a fixed cap of 200M units (provisional). Outcome per pair: found, exhausted, or capped. This settles F3 in the repository and decides which targets of §7 are meaningful.
- **Per run** (`explain-fair@3`, 15 s and 60 s presets): per job per state `stateWork`, cap rounds and status; units spent in rounds before the last (re-walk); index builds per state; detector-level time interruptions (F13); workspace high-water by job and lease, and for every refused reservation its size, its owner and what each other live job held at that moment (F4 is probably a cross-job effect that a detector run alone will not reproduce).
- **Determinism.** Every counter is an integer in work units or bytes under a fake clock, with `limits.timeMs` set high enough that no detector deadline binds. Two executions must give identical records. Counters are taken by wrapping the discovery generator and the workspace from the test side; a hook inside production code is allowed only if it yields no event and reserves nothing.
- **Wall time, secondary.** Milliseconds per unit per detector, and one CPU profile of the default Escargot run by function, on mains with the power state recorded and the exact count of `easy` as the fast/slow calibrator (M2.6 practice). Timings never gate a deterministic test.
- **Where it goes.** The harness is committed (`web/tests/solver/bench/detector-cost.ts` and a gated `web/tests/unit/solver/detector-cost.test.ts`, names provisional). Raw outputs and profiles stay outside the repository. The summary is `docs/history/detector-performance-baseline.md`.

## 7. Acceptance targets (proposed; each number is confirmed or replaced by P01)

None of these is claimed reachable. P01 may show a target is too weak, too strong or meaningless, and the confirmed table is brought to the user before P03 starts.

| Metric | Proposed target |
| --- | --- |
| Existing traces | Byte-identical under every existing policy id: the golden traces, and the whole corpus against the pre-milestone commit at 40M and at 4M units. For class A work this includes budget-cut runs: identical, not only a prefix. |
| Event streams (class A) | Identical digest per detector per state on the P02 fixture. |
| Time per unit (class A) | Median over the heavy detectors on the three stall states at most 50 % of the P01 baseline; no detector more than 5 % slower. |
| Workspace | No job from tier 4 up ends on `workspace-byte-limit` or `workspace-entry-limit` on any corpus case at any preset, under the new identity. |
| Units to settle (class B) | `c07` and `c12` enumeration units on the stall states at most 10 % of baseline. If P01 confirms that `c22`, `c24`, `c25`, `c26` and `c28` exhaust on Escargot's stall state (F3), together they do so within 3.6M units (half the 60 s budget). |
| Explain at the 60 s preset, new identity | On the three hard grids every job from tier 4 up ends the final state `exhausted` or with a step. Exceptions are decided under the new identity, not from P01's old charges: a job that after P08 still cannot exhaust a stall state alone within the 60 s budget (7.2M units) is named with its measured units and accepted by the user, not dropped. |
| Steps | Where the existence check finds a tier-5/6 proposal on a stall state, Explain at the 60 s preset records a tier-5/6 step there. Where it proves there is none, no step is required and the result lists those families as exhausted. |
| No regression | Tiers 0–2 prefix identical to `@1` on the golden fixtures; the seven solved cases keep their step sequences; Golden Nugget's first tier-5 step no later than 1.16M units. |
| Determinism | Identical result and steps on three runs of all 131 cases at 60 s. |

## 8. Tasks (provisional)

One reviewed commit per task, each acceptance run in isolation, heavy checks one at a time.

| Task | Deliverable | Acceptance |
| --- | --- | --- |
| P01 | Measurement harness and baseline record (§6), including the existence check. | Two executions give identical counters; the record names what binds the workspace in F4 (the refused reservation and what the other jobs held), the time attribution of F12 and the outcome table of F3; §7 is confirmed or revised with the user. |
| P02 | Differential harness: per detector and state, a digest of the full event stream and of the reservation sequence, committed as a fixture; a proposal-sequence comparison for class B; the whole-corpus trace comparison against the pre-milestone commit. | The fixture is recorded on unchanged code and passes; a deliberately reordered enumeration fails it; `golden-traces.test.ts` unchanged. |
| P03 | Class A, fish and bent subsets (§5.2 #1, §5.7 #1, S4 in those files). | P02 digests identical; golden traces byte-identical; time per unit recorded against baseline. |
| P04 | Class A, chains and generalized chains (§5.3 #1, §5.5 #1, S4 in those files; S3 for generalized chains, the only one of the two that reads the clock). | As P03. |
| P05 | Class A, forcing, Kraken, OR forcing and nets with replayed charges (§5.4 #2, §5.6 #1, S3 and S4 in those files), then S2, which touches every `buildImplications` caller including the files of P03 and P04. | As P03, and identical reservation sequences. |
| P06 | The new identity (§10.1): ids, options key, discovery revision flag. No behaviour behind it yet. | Canonical options keys of every existing policy unchanged; determinism test covers the new ids; defaults unchanged. |
| P07 | Accounting behind the new identity: S1, and S2 charged once. | No workspace interruption from tier 4 up on the corpus; old ids keep their digests. |
| P08 | Class B enumeration behind the new identity, one family per commit: §5.2 #2–3, §5.3 #2–4, §5.4 #2–5, §5.5 #2–3, §5.6 #2–3, §5.7 #2. | Per detector and state the proposal sequence equals the old enumeration's (complete on the fixtures, to the cap on stall states); units recorded; old ids keep their digests. |
| P09 | Class C, only what P01 justifies: S5, S6, layered searches (§5.3 #5), one walk per job (§5.5 #4), length staging. | Per-change differential stated in the task (cold rebuild for S6); `canClaimSimplerExhausted` stays strict (property test of M2.6 T05 extended). |
| P10 | Defaults and closure: re-derive the tier cap for the new identity, decide the app default (§10.4), record and review golden traces for the new id once, rerun the ablation with it as a policy set, benchmark on the D063 matrix, docs, whole-suite gate, verification record. | §7 as confirmed in P01; `npm test`, `typecheck`, `lint` sequentially; targets judged on mains or reported unconfirmed. |

Ordering: P01 → P02 → P03 → P04 → P05 → P06 → P07 → P08 → P09 → P10. P03 to P05 are sequential: Kraken (P05) runs the fish searches of P03, and S2 edits files of all three. Stopping after P05 is a valid smaller milestone (§10.2).

## 9. Risks and open items

- **There may be nothing to find.** F3 says five tier-6 families were exhausted on Escargot's stall state. If P01 confirms it, the honest result for Escargot is "stalled within the profile, proved", and "≥ 1 tier-5/6 step" is not a valid target for it. §7 is written for both outcomes.
- **Three puzzles.** Every hard-grid number rests on Escargot, Inkala 2012 and Golden Nugget, two of them by one author. The fixtures give positive controls but are small. D101 records that no licensed hard corpus is available; a sibling proposal researches sources. This milestone can start without it and should re-measure when one lands.
- **Class A gains nothing in units.** P03–P05 shorten wall time only. Their value is that T08's 120 units per ms was set by the slowest measured rate; whether it can rise is a P10 question, and a changed limit is a changed run key.
- **Dual code paths.** Old ids must keep old enumeration and charges while the new identity uses new ones. Each class B change adds a branch on the revision flag, as `finlessCovers` did. The event fixture keeps the old path honest; the cost is permanent unless old ids are retired, which this proposal does not do.
- **Order drift** (S4) is the likeliest way to break a trace silently. P02 exists for it and is recorded before any change.
- **Replayed charges are artificial.** Charging units for skipped work keeps traces and looks odd in a profile. It is confined to old ids; the new identity charges real work.
- **Sharing against D073.** A selection-owned index is passed through `DiscoveryContext` with an explicit lease. No global cache and no hidden budget.
- **S6 can hide steps.** A watch that is too narrow keeps a stale `exhausted`. It is last in P09 and may be dropped.
- **Draft limits.** Line numbers are from `71887c8` and move if M2.6 changes before merge. M2.6 T09 (golden traces for `@3`) was not recorded when this was written; those traces join the byte-identical set once they exist. The workspace arithmetic in F4 and the pair counts in F10 and F11 are upper bounds from constants, not observations.

## 10. Decisions for the user

| # | Decision | Recommended default | Alternatives |
| --- | --- | --- | --- |
| 10.1 | Which identity carries class B and C changes (D094). | New policy ids `explain-fair@4` / `analyze-fair@4` with a discovery revision flag, as M2.6 did with `@3`. One place in the options key; golden tests are already keyed by policy. | A new profile `classic-expanded@2` (the coverage matrix says profiles carry family parameters and resource limits; touches `profileFor`, the conditional and variant profiles and the technique-selection proposal). Per-technique versions (`c22@2`…; ripples into grammars and fixtures). |
| 10.2 | Scope. | A and B, with C only where P01 shows a class B result is not enough. | A only (no new identity, lower risk, cannot remove the known limit). A, B and all of C. |
| 10.3 | The goal for Escargot and Inkala. | "Settled": a step or proved exhaustion, per §7. | Require a tier-5/6 step on each, as M2.6 §6 did. This may be unreachable inside the catalogue (F3) and would then need new techniques, which §1 excludes. |
| 10.4 | Whether the new identity becomes the app default. | Decide at P10 from the confirmed §7 table; default to yes only if every target is met. | Ship it selectable and keep `@3` as default regardless. |
| 10.5 | The workspace limit. | Keep 64,000,000 bytes and 100,000 entries and fix the accounting (S1). | Raise the limit and leave the constants; cheaper, but it moves the cut instead of removing it. |
| 10.6 | Declared catalogue bounds (the C33 allowance, chain length, positions). | Keep all of them. | Reopen a bound; that is a coverage change and needs its own decision. |
| 10.7 | Sequencing. | After M2.6 merges; independent of technique selection; do not wait for a hard corpus. | Wait for the hard-corpus proposal so the targets rest on more than three puzzles. |
| 10.8 | Browser matrix for P10. | Chromium only, as M2.6, stated as such. | Install Firefox and WebKit, which needs the authorisation M2.6 did not have. |

## 11. Entries to apply on approval

No `D` number is assigned in this draft. Per the git workflow, the next free number is read from `docs/decisions.md` on `master` at merge time.

- **Decision entry** (new `D<n>`; the wording assumes the recommended defaults of §10 and is adjusted to the user's answers): "Approve the detector performance milestone, sequenced after M2.6. Discovery of the expensive classic detectors (fish `c07`–`c09`, bent subsets `c12`, chains `c16`–`c17`, forcing, nets, Kraken, generalized chains and OR forcing `c22`–`c28`) is made cheaper in two layers: changes that keep every detector's event stream, valid under all existing ids, and changes to charges, reservations and search order behind a new identity (as chosen in §10.1). No technique, declared bound, grammar or checker changes; existing golden traces stay byte-identical (D094); the tier order stays (D055). The goal is that each heavy detector settles a state, by a step or by proved exhaustion, within the default budget; targets are those of §7 as confirmed by the baseline measurement." Source: this proposal. Alternatives rejected: taken from the user's answers to §10; with the recommended defaults they are faster units only, raising the workspace limit, and requiring a tier-5/6 step where none may exist.
- **Roadmap row** after M2.6 (label assigned at integration): "Detector performance: the expensive classic detectors settle hard states (step or proved exhaustion) within the default budget; time per unit, units per state and workspace accounting. | §7 targets as confirmed by the P01 baseline; existing golden traces and detector event streams identical; new-identity traces reviewed. | This spec under D<n>; one reviewed commit per task (P01–P10)."
- **README index** line under the proposed specs, linking this document.
- **Note for the technique-selection proposal** (not an edit made here): its §2 puzzle is the corpus case `escargot`, so the acceptance of its task S5 is already met; only the stall expectation S5 asks for is missing from the corpus.
