# M3 Classic construction assistant — proposal

Status: **proposed, not approved.** No decision number is assigned; see §9. Drafted 2026-11-10 as the design checkpoint the roadmap asks for in row M3. Sequenced **after M2.6 merges**: every M2.6 reference below is to `feat/m26-hardening` at `71887c8`, which is not on `master` yet.

Related: [roadmap](../roadmap.md) (row M3, "Quality contract across stages"), [product vision](../product-vision.md) (Create), [M2.6 engine hardening](2026-09-22-m26-engine-hardening.md) (D103), [technique selection proposal](2026-10-22-technique-selection-and-solve-views.md), [decisions](../decisions.md) D011, D034, D035, D039, D040, D041, D042, D047, D049, D050, D052, D056, D064, D069, D094, D103.

## 1. Objective

From a partially authored classic 9×9 draft, the assistant proposes digits for empty cells so that the puzzle reaches a chosen target, and says exactly what it could and could not prove about the result.

1. **Targets.** Perfect (the default, D039): one solution and a complete checked logical path. Unique: one solution. Open: at least one solution (D040).
2. **Additions only.** Every entered clue is locked; the proposal only fills empty cells (D041). It is shown as a preview and applied as one edit that a single undo reverts.
3. **Evidence, kept separate.** The result states the target, the count status, the logical-path status and the minimality status as four separate facts (roadmap, quality contract). Each added clue carries a removability status: proved necessary, or not verified. A stalled or budget-cut technique search is never reported as a proof (D034).
4. **Reproducible.** The search is a pure function of the clues, the target, a seed and the budgets. The seed is shown and can be entered again.
5. **Bounded.** Work-unit budgets decide every verdict; a time limit and Cancel stop the run (D042). What was verified before the stop is kept.

Non-goals: changing, unlocking or removing entered clues (later scope, D041); the globally fewest additions (D034 excludes the promise); requested solution counts or ranges (D040); symmetry or other aesthetics of the added clues; a difficulty target chosen by the creator (§8, decision 1); variants (the later "variant construction assistance" branch); new techniques; storing verification results in the library (§8, decision 5); gameplay hints (M6).

## 2. Findings

### 2.1 From the code

Read on `master` (`f07fc20`) unless marked M2.6 (`feat/m26-hardening` at `71887c8`, read with `git show`). Nothing was executed (§2.3).

| Finding | Where | Consequence |
| --- | --- | --- |
| The exact count knows two witnesses for a multi-solution grid and one for an unfinished count, but the entry point drops them: `exactPrecount` returns a bare `{ kind: "multiple" }` or `{ kind: "inconclusive" }`. | `solver/classic-run.ts:122-152` (M2.6 `:243-273`); `CountEvidence` keeps them, `solver/evidence.ts:28-46` | The assistant needs the witnesses (a solution to build towards, a second solution as proof that a clue is necessary). An additive count entry point is required (§4.1). |
| `countClassic` runs one bounded exact search and reports a failed assembly (duplicate givens) as `zero`. Under M2.6 it has its own budget, 18M units and 18 s. | `solver/classic-run.ts:182-198`; M2.6 `:304-325` | Zero and conflict are already distinguishable from "not finished". The assistant uses a smaller per-count cap (§4.6). |
| `solveClassic` / `solveProblem` run count first, then the logical phase, and emit one `result` with `count`, `human`, `solution`, `logicalValues` and `difficulty`; M2.6 adds `stopReason`, `coverage`, `countVerifiedMs`, `budgetLimitedSteps`. The candidates of the final logical state are not in the result. | `solver/classic-run.ts:69-88`, `:213-410`; M2.6 `:73-126`, `:359-564` (`logicalValues` at `:548`) | One `solveProblem` run is a complete Perfect evaluation. Choosing a helper clue at a stall needs the final candidates (§4.2). |
| No result carries a Perfect verdict. `deriveQuality` implements it (bound run, authentic accepted path, no conditional step, unique count with matching witness, `not-applicable` for a full grid) but has no caller under `web/src`, on either branch. | `solver/evidence.ts:54`, `:299-332`; `unconditional` at `:234-240` | The target evaluator must not re-derive Perfect from three loose fields; it wires the existing function into the result (§4.1). |
| The primary classic profile contains no uniqueness-dependent technique: `getTechniques` filters `assumptionPolicy === "unique-only"` out of every non-conditional profile, and `profileFor` gives a classic problem `classic-expanded@1`. | `solver/techniques/registry.ts:169-178`; `solver/techniques/profiles.ts:19-31` | A solved primary run satisfies D056 by construction. |
| `runSolver` accepts a `priorCount`, but `solveProblem` never passes one, and accepted count evidence is bound to its `RunKey`. | M2.6 `solver/run.ts:32`, `:107`; M2.6 `classic-run.ts:465-479`; `evidence.ts:78`, `:325-326` | Each Perfect evaluation counts again inside its own run. That is the independent uniqueness evidence D069 binds to the path, so it is kept, not optimised away. |
| The exact search explores values in ascending order and stops at two witnesses. | M2.6 `solver/exact.ts:590-614`; D103 §4.1 "value order stays ascending" | The first witness of a sparse grid is always the same low-digit grid. A seeded completion cannot come from the first witness (§4.2). |
| The worker handles `solve-classic`, `count-classic`, `test-long` and `stop`; one run per worker, cancelled by terminating it. The main-thread adapter closes its callback gate before terminating. The time limit is validated to 1,000–600,000 ms. | `workers/solver.worker.ts:9-27`, `:39`, `:41-47`, `:77-92`; `app/solver-worker.ts:15-37` | The assistant is one more request kind on the same worker and the same Cancel (D050). Partial results must be posted before a Cancel can arrive (§4.7). |
| `createSolverController` is generic over the worker request and guards against late messages with a generation token; it keeps only the latest non-terminal event. | `app/solver-controller.ts:46-157` (`lastEvent` at `:107`) | Reusable for the assistant; the last proposal snapshot must be kept apart from progress events. |
| The creator dispatches every board action through `reduceEditor` with `mode: "create"` and saves through `services.controller.update`. Top-bar actions are Import, a More menu ("Copy puzzle", "Analyze in solver", "Clear board") and Finish. Finish is blocked only by direct conflicts and warns below 17 clues; nothing records a target or a verified status. | `ui/creator.ts:83-102`, `:114-156`, `:157-199`, `:201-213` | The assistant plugs into the top bar and the same dispatch path. |
| The shared board surface can block input (`editable`) and draws presentation-only overlays, including `placed` digits and `derived` cells. | `ui/puzzle-editor.ts:40`, `:47-54`, `:142-157`; `ui/board.ts:12-27` | The preview needs no new board; it needs one overlay field for the "not verified" mark. |
| History already supports one edit that changes many cells: `applyEdit` pushes one `Edit` with a list of `CellChange`s, and undo/redo restore the list (`reset` and `autofill` use it). There is no action that sets different digits in several cells, and edit labels are a closed list validated on backup restore. | `domain/editor.ts:12-28`, `:57-67`, `:117-151`; `domain/model.ts:24-37`; `domain/backup.ts:113` | "Apply as one undoable edit" is a new `BoardAction` and a new edit label, not a new history mechanism (§4.8). |
| A draft is `id`, `name`, timestamps, `editor` and two optional puzzle ids; a puzzle is a definition. `formatVersion` is 2. | `domain/model.ts:59-73`, `:157-164` | Storing a target or evidence would be a format change (§8, decision 5). |
| Direct conflicts are computed by `conflictingCells`; local candidates by `candidatesFor`; the 81-character key by `toPuzzleString`. | `domain/classic.ts:16-26`, `:51-55`, `:83-85` | Reused for input validation, seeded placements and binding a proposal to its input. |
| Generation code exists only in tests. `generate.ts` imports the Algorithm X oracle, builds a complete grid as one base grid under symmetries, and thins givens in random order while the oracle still reports a unique solution. | `tests/solver/bench/generate.ts:1-9`, `:70-93`, `:147-195`, `:197-219`; PRNG in `tests/solver/generate-small.ts:36-45` | Not production code, for four reasons: it imports the independent oracle, which D052 keeps out of production; it removes clues from a full grid and cannot preserve an authored partial grid; it has no logical-path target, budget, Cancel or work accounting; its completion is one grid's symmetry class. Its thinning loop is the right shape for pruning and is re-specified here over the production count (§4.2). |

### 2.2 Measured cost of one evaluation (M2.6 records)

From `feat/m26-hardening:docs/history/m26-implementation-progress.md` and `m26-benchmark.md`. Machine: Intel Core i5-1345U, Windows 11, Node v24.19.0, on mains; the laptop has a fast and a slow state about 3× apart and runs about 2.7× slower on battery. These are M2.6's measurements of the Solve path, not measurements of the assistant.

| Evaluation | Work units | Time | Record |
| --- | --- | --- | --- |
| Exact count, ordinary grid | not recorded per case | < 20 ms per corpus case in vitest; Escargot 14–16 ms. In Chromium, including worker start-up: about 30–60 ms (fast state), 40–642 ms (slow state) | T02; benchmark |
| Exact count, worst case measured (`norvig-hard1`, 17 clues, several solutions) | 1.27M exact units, "about 1.3M with the reservation" | 2.1–2.8 s in vitest; 0.7–2.7 s in Chromium | T03, T08; benchmark |
| Logical run that solves by singles (easy, 78 steps; 17-clue, 90 steps) | 7.1–7.5k units per basic step | 0.35–0.47 s end to end in vitest (fast state), 1.2–1.5 s (slow state); 0.5–0.9 s in Chromium (fast), 0.9–9.3 s (slow) | T04; benchmark |
| Logical run that does not solve | its whole work budget: `explain-fair@3` reopens capped jobs until the work runs out | 12.0–14.6 s for 1.8M units in Chromium (Escargot, Golden Nugget, 15 s preset, slow state); about 5.5 µs per unit in tier-3/4 search | T05, T06; benchmark |

Three consequences. A count is two to three orders of magnitude cheaper than a logical run. A logical run that fails costs its entire cap, so the number of failing runs is the cost of a Perfect construction. A singles-level solve of a sparse puzzle needs roughly 0.55–0.7M units (my arithmetic: steps × units per step, not a recorded total), so the per-evaluation cap cannot go far below the 1.8M of M2.6's 15 s preset, the smallest budget at which M2.6 measured anything.

### 2.3 Verified and assumed

**Verified by reading the code** (`master` and the M2.6 branch): every row of §2.1.

**Taken from M2.6's records, not re-measured:** every number in §2.2.

**Assumed, to be measured in A09:** the number of counts and logical runs a construction needs (§4.6 gives estimates only); the fixed work reservation each count charges (`exactInitializationReservation`, M2.6 `exact.ts:142-182`; the benchmark's "about 1.3M with the reservation" suggests some tens of thousands of units, which is my inference); that many consecutive `solveProblem` runs inside one browser worker leave no state behind (vitest suites run 131 corpus cases in one Node process, which is evidence, not proof for a worker); the variety of solutions the seeded completion produces; that the M2.6 entry points keep the shape read at `71887c8` when the branch merges.

No test, typecheck, lint, benchmark or probe was run for this document: another session was running the whole suite, whose timing-sensitive tests fail under CPU load.

## 3. Approach in one paragraph

The search is untrusted and the evaluator is trusted, the same split the engine makes between discovery and checking (D057, D061). The search may choose any cells and digits by any heuristic; it can be biased or wasteful but it cannot make a false claim, because every claim in the result comes from the evaluator run on the exact clue set the claim is about: an independent exact count from those clues (D049) and, for Perfect, a complete checked path from those clues (D056, D069). Counts decide everything they can decide; logical runs are rationed.

## 4. Design

### 4.1 Target evaluator

One module (`web/src/assistant/evaluate.ts`, no DOM, runs in the worker) with two operations, both deterministic under a work cap.

- **`countClues(givens, workUnits)`** drives `exactSteps` once and returns `zero`, `unique` with its solution, `multiple` with both witnesses, or `unknown` with the one witness found, if any. It is `exactPrecount` with the witnesses kept; `countClassic` and the `count-classic` request keep their current shape.
- **`evaluatePerfect(givens, limits)`** is one `solveProblem` run under the M2.6 defaults (`classic-expanded@1`, `explain-fair@3`, count first). Two additive fields on the `result` event make it sufficient: `quality`, the value of `deriveQuality` computed in `runSolver` at the terminal event, where the run, the views and the accepted steps are at hand (A01 fixes what its `usedFallback` argument means in the count-first pipeline, where the exact phase never completes a logical path); and `logicalCandidates`, the candidate masks of the final logical state (`view.state.domains`, next to `logicalValues`). No scheduling, proof or count behaviour changes, so every golden trace is unchanged.

Evidence per target, mapped to the roadmap's quality contract:

| Target | Contract row | Evidence the evaluator requires | When a budget ends first |
| --- | --- | --- | --- |
| Open | At least one solution: a completed assignment validated against every rule | One witness that passes `isWitness` (M2.6 `exact.ts:643-652`), from any count verdict that carries one. The count status is reported beside it: unique, at least two, or at least one. | No witness found: "Open not established: no solution found within the limit". Never "no solution". |
| Unique | One solution and an exhaustive check excluding a second | `countClues` verdict `unique`, which requires an exhausted root (`CountProof` `root-exhausted`, method `original-dfs@2`). | One witness, search unfinished: "at least one solution; uniqueness not established". Two witnesses are definitive: the target is not met. |
| Perfect | Independent uniqueness evidence plus a complete checked logical path from clues and rules alone | `quality === "perfect-verified"` from one primary run: unique count and a solved, unconditional, accepted path in the same run. A `budgetLimited` step does not weaken it: it is a checked step, and the flag only says a simpler one may exist. | Count and logic are reported separately: "Unique: verified. Logical path: stopped by the work limit at tier 4, 23 cells open". Perfect is "not established", never "not Perfect". |

Three statements the evaluator never makes: that a puzzle has no logical path (a stall is relative to the profile, the bounds and the step order); that a count is exact beyond 0, 1 or "at least 2"; that a full grid is Perfect (`not-applicable`, D049).

Verdicts are cached per clue string for the length of a run.

### 4.2 Search for additions

Input: the locked clues `G`, a target, a seed. Output: a set `A` of (cell, digit) pairs on cells empty in `G`. Every digit in `A` is the value of one chosen solution `S` of `G`, so no addition can remove the last solution.

**Stage 0, input.** `countClues(G)` classifies the input (§4.5). Open ends here. A `unique` verdict fixes `S` and skips stage 1.

**Stage 1, seeded completion** (several solutions, or an unfinished count with a witness). Walk the empty cells in a seeded order. For each cell try its locally possible digits (`candidatesFor`) in a seeded order and count the grid with that placement: `zero`, or `unknown` without a witness, means try the next digit; any verdict that carries a solution keeps the placement. Stop at the first `unique` verdict: its solution is `S` and the kept placements are the first candidate set `C`, with `G ∪ C` verified unique. If the walk ends without a `unique` verdict, which can only happen when counts reach their cap, the run ends `partial` with no proposal and says that uniqueness was not reached.

The cell is drawn from all empty cells, not from the cells where the two known witnesses differ. The second rule wastes fewer counts but two consecutive witnesses of an ascending search differ only in a few late cells, so it would pin both the positions and the digits near the first witness (§2.1). With the uniform rule a placement on an already forced cell is redundant and stage 2 removes it.

**Stage 2, pruning for uniqueness.** For each clue of `C` in a seeded order, count the grid without it. `unique`: drop it (proved removable); that count is the uniqueness evidence of the smaller set. `multiple`: keep it as necessary, and store the returned solution that differs from `S` as its certificate. `unknown`: keep it as not verified. One pass is enough: removing further clues only adds solutions, so a clue necessary now stays necessary, and its certificate stays a solution of every later, smaller set. The result is `U`. For the Unique target the run ends here.

**Stage 3, logic** (Perfect). `evaluatePerfect(G ∪ U)`. If it is `perfect-verified` the run ends with the strongest result available: every added clue is necessary for uniqueness, hence for Perfect. Otherwise add one helper clue, the value of `S` in the open cell with the most candidates left in the final logical state (`logicalCandidates`; ties by the seeded cell order), and evaluate again; repeat until `perfect-verified` or the budget ends. Each helper turns one open cell into a clue, so the loop is finite.

**Stage 4, final pruning** (Perfect, when helpers were added). Let `A = U ∪ H`. For each added clue, helpers first in reverse order of addition, then `U` in the seeded order: if its stage 2 certificate still agrees with every other clue of the current set, it is necessary without further work; otherwise count the grid without it. Helpers go first so that the helper set is final before any certificate of `U` is re-checked. `multiple`: necessary, with certificate. `unknown`: not verified. `unique`: run `evaluatePerfect` without it; `perfect-verified` drops the clue and makes that run the evidence of the smaller set; anything else keeps it as not verified, with the reason.

At every moment after stage 1 the run holds one current proposal whose evidence was produced on exactly that clue set. A stop at any point returns it (§4.6).

Alternatives considered and not chosen: thinning the whole of `S` from a full grid, as the test generator does (the completion would not depend on the seed, and it costs 81 − |G| counts); running the Perfect evaluator at every pruning step (40 or more logical runs instead of a handful, §2.2); adding helpers in batches (fewer failing runs in stage 3, as many more in stage 4); a seeded value order inside the exact search (cheapest, but it edits the trusted engine and D103 §4.1's "value order stays ascending"; kept as the fallback in §7).

### 4.3 Determinism and the seed

- **Seeded, not random.** Every choice in §4.2 comes from one small PRNG (a 32-bit generator of the kind the tests already use, re-implemented under `web/src/assistant/` because test helpers are not importable from `src`) seeded with an unsigned 32-bit integer. The engine underneath is deterministic by work (D103). The same clues, target, seed, assistant version and budgets therefore give the same proposal on every machine, as long as the run ends by finishing or by a work budget.
- **What is not reproducible.** A run stopped by the time limit or by Cancel returns whatever was verified up to that moment; the result says so and makes no reproducibility claim.
- **Identity.** The result carries `assistant@1` together with the exact method, the profile, the policy and the two evaluation caps. Any change to the search order, the PRNG or a cap changes what a seed produces and needs a new assistant version (the D094 rule applied here).
- **How the seed is shown.** As eight hexadecimal digits in the result summary, with a copy action. "Try another" starts a new run with the next seed. An advanced field accepts a seed to reproduce a proposal. The first seed of a draft is derived from its clues, so asking twice gives the same answer (§8, decision 2).
- **No claim of uniform sampling.** The seed gives variety, not a uniform choice among completions or among minimal clue sets.

### 4.4 Removability

The roadmap's last contract row, "no removable added clue", needs target-specific evidence that each single removal breaks the target. The single-removal test has three verdicts:

| Verdict | Unique target | Perfect target | What the assistant does |
| --- | --- | --- | --- |
| **Necessary** (proved) | Without the clue there is a second solution; it is stored as the certificate and passes `isWitness` on the reduced grid. | The same: a clue necessary for uniqueness is necessary for Perfect. | Keeps the clue and marks it necessary. |
| **Removable** (proved) | The count without the clue is `unique`. | The grid without the clue is `perfect-verified`. | Drops the clue. A finished proposal therefore contains none; the number dropped is reported. |
| **Not verified** | The count without the clue ended `unknown`. | The count without the clue is `unique`, but the logical run did not solve: it stalled in the profile, or a work or time budget cut it. Also any clue the run did not get to test. | Keeps the clue and marks it not verified, with the reason. |

For Perfect the middle case is the common one, and it is deliberately the weakest statement: "without this clue the solver did not find a complete path within its budget". It is not evidence that no path exists, whether the run ended `profile-stall`, `tier-cap`, `work-limit` or `time-limit`. This is the conservative result the roadmap describes: a logically solved, verified-unique puzzle whose added clues are, where it can be shown, necessary for uniqueness.

The summary status follows from the clues: minimality is **verified** when every added clue is necessary, **not verified** otherwise (with the count of unverified clues), and **not applicable** when nothing was added. Open never adds a clue (D040, D041), so its removal test is vacuous; this settles D034's "multi-solution targets need their own definition" for the first assistant.

### 4.5 Impossible and trivial inputs

| Input | Detection | Result |
| --- | --- | --- |
| Malformed (not 81 cells of 0–9) | `normalizeClassic` throws | `error`; cannot come from the creator. |
| Direct conflict | `conflictingCells` in the UI and again in the worker; the engine also reports `zero` | `impossible`, reason `conflict`, with the cells. No search. The creator already highlights them; the Assist button explains that conflicts must be resolved first. |
| No solution without a direct conflict | `countClues(G)` is `zero` (exhausted root) | `impossible`, reason `no-solution`: "These clues have no solution. Adding clues cannot create one; a clue has to change." The assistant does not say which clue (changing clues is later scope, D041). |
| Existence not settled | `countClues(G)` is `unknown` with no witness | `unknown`: "Could not find a solution within the limit." No proposal, no claim. |
| Count unfinished but one solution found | `unknown` with a witness | The run continues: existence is proved by the witness, and every later claim has its own count (D049: one witness is a lower bound of one). |
| Target already met | Open with a witness; Unique with a `unique` count; Perfect with `perfect-verified` on `G` | `already-satisfied`, no additions, minimality not applicable, evidence shown as for a proposal. |
| Full valid grid | 81 clues, no conflict | `already-satisfied` for Open and Unique; Perfect is `not-applicable` (D049), stated as such. |
| Empty or very sparse grid | several solutions | An ordinary input: the assistant then behaves as a generator (§8, decision 3). |
| Target not reached in budget | stage 3 or 4 cut | `partial`: the current proposal with what it does verify, for example "Unique: verified; Perfect: not established" (§8, decision 6). |

A solvable input always has a Unique and a Perfect completion in principle (adding enough of `S` makes any grid solvable by singles), so "unreachable target" only ever means "not reached within the budget".

### 4.6 Budgets, Cancel and cost

Three budgets, all in work units, plus time as a safety stop (the M2.6 rule, D103, applied one level up).

| Budget | Provisional value | Effect when reached |
| --- | --- | --- |
| Per count | 1,440,000 units (80 % of 1.8M, the share that covers `norvig-hard1`) | That verdict is `unknown`; the clue it concerned is "not verified". |
| Per logical evaluation | 1,800,000 units (`classicLimitsFor(15_000)`) | That evaluation is "not solved"; in stage 3 a helper is added, in stage 4 the clue is "not verified". |
| Whole run | time limit × 120 units per ms (`WORK_UNITS_PER_MS`): 21.6M at 180 s | The run ends `work-limit` with the current proposal. An evaluation cut by this budget counts as not tested. Deterministic. |
| Time limit | presets 60 s, 180 s (default), 600 s (§8, decision 4) | Safety stop: the worker checks the clock between evaluations and hands each evaluation the remaining time; the creator also terminates the worker shortly after the limit. Ends `time-limit`, not reproducible. |

**Cancel** terminates the worker, as in Solve (D050). The creator keeps the last proposal snapshot it received and shows it as a stopped run: its target evidence is complete for that clue set, and untested clues read "not verified (not tested)".

**Estimated cost** (from §2.2; estimates until A09 measures them):

| Run | Counts | Logical runs | Expected time on mains |
| --- | --- | --- | --- |
| Open | 1 | 0 | well under 1 s |
| Unique, input with a few solutions | tens (stage 1 redundant placements, then pruning) | 0 | about 1 s |
| Unique, sparse or empty input | about 100–200 | 0 | a few seconds; the rare `hard1`-like count costs 2–3 s by itself |
| Perfect, best case | as Unique | 1 that solves | Unique + about 0.5 s (fast state) |
| Perfect, `k` helpers | as Unique, plus up to one per added clue in stage 4 | `k` that fail and 1 that solves in stage 3; in stage 4 one per clue not needed for uniqueness, failing for each one kept | each failing run about 10–15 s at the provisional cap, so about 12 failing runs fit in the 180 s default |

The whole-run budget charges counts and logical runs in the same unit although exact units take about a third of the time of logical ones, and each count also charges a fixed reservation. Over 100–200 counts the reservation alone may be several million units. A09 measures both and either sizes the run budget for it or accounts the two kinds separately.

Progress events carry the stage, the number of counts and logical runs, the work used and, in the pruning stages, tested / total. They are posted on a stage change and at most every 250 ms (the existing `progressEveryMs` default).

### 4.7 Worker protocol addition

One more request kind on `workers/solver.worker.ts`, one run per worker as today:

```ts
{ kind: "assist-classic"; requestId: string; givens: readonly number[];
  target: "perfect" | "unique" | "open"; seed: number; timeLimitMs?: number }
```

Events from the worker:

- `{ kind: "assist-progress", stage, counts, logicalRuns, workUnits, tested?, total? }`.
- `{ kind: "assist-proposal", proposal }`: a full snapshot, posted every time the current proposal changes (end of stage 1, each dropped clue, each helper that leads to a verified set). It is what survives a Cancel.
- `{ kind: "terminal", outcome, result }` in the existing envelope, where `result` is:

```ts
interface AssistResult {
  schema: "assist@1";
  identity: { assistant: "assistant@1"; exact: string; profile: string; policy: string;
              countWorkUnits: number; evalWorkUnits: number };
  inputKey: string;                 // the 81 characters the run started from
  target: "perfect" | "unique" | "open";
  seed: number;
  outcome: "proposal" | "already-satisfied" | "partial" | "impossible" | "unknown";
  input: { count: "zero" | "unique" | "multiple" | "unknown"; conflicts: number[] };
  additions: { cell: number; digit: number; removability: "necessary" | "unverified";
               reason?: "count-unknown" | "logic-stalled" | "logic-budget" | "not-tested";
               certificate?: number[] }[];
  solution: number[] | null;
  status: { target: "verified" | "not-established" | "not-applicable";
            count: "unique" | "multiple" | "at-least-one" | "zero" | "unknown";
            logic: HumanStatus; stopReason: StopReason; maxTier: number;
            minimality: "verified" | "unverified" | "not-applicable" };
  reached: "perfect" | "unique" | "open" | "none";
  dropped: number;
  stop: "finished" | "work-limit" | "time-limit";
  stats: { counts: number; logicalRuns: number; workUnits: number; ms: number };
}
```

Everything is plain data and must survive `structuredClone`. The worker validates the request as it validates the others: 81 integers 0–9, a known target, an unsigned 32-bit seed, a time limit inside the existing 1,000–600,000 ms window.

On the main thread the assistant reuses `createSolverController` (generation token, late-message gate) with its own request builder and keeps the last `assist-proposal` separately from progress.

### 4.8 Creator flow

1. **Start.** An "Assist" action in the creator's top bar opens a small panel: target (Perfect preselected, Unique, Open, each with a one-line meaning), time limit, and under "Advanced" the seed. With conflicting clues the action is disabled with the reason.
2. **Running.** The board is read-only (`editable: () => false` blocks every edit, including undo, while selection still works). "Clear board" and Import do not go through that gate (`ui/creator.ts:104-113`, `:141-152`) and are disabled explicitly. The panel shows the stage, the counters and Cancel. Leaving the screen cancels.
3. **Preview.** Proposed digits are drawn on the board through the overlay, visibly different from the locked clues; clues that are not verified as necessary carry a mark that does not rely on colour alone, and a legend explains both. The panel keeps the four statuses apart, for example:

   ```
   Target       Perfect
   Count        Unique solution (verified)
   Logic        Solved: 58 steps, hardest tier 2
   Minimality   Not verified: 3 of 21 added clues could not be proved necessary
   Seed         3FA9C21B · assistant@1
   ```

   The lines for other outcomes follow §4.1 and §4.5 word for word: "not established" and "not verified" with the reason, never a negative claim that was not proved. Actions: **Apply**, **Try another** (next seed), **Discard**.
4. **Apply.** One new editor action, `{ type: "assist"; placements }`, accepted only in create mode. The reducer builds one `CellChange` per placement and pushes a single `Edit` labelled `assist` through `applyEdit`; it changes nothing if any target cell is no longer empty. Entered clues are never in the change list. The action goes through the creator's ordinary `update` path, so autosave and persisted history work unchanged, and one undo (button or shortcut) restores the draft exactly; redo re-applies. `EDIT_LABELS` gains `assist`, which backup validation picks up from the same constant.
5. **Stale proposals.** A proposal is bound to `inputKey`. Apply is refused, and the preview discarded, if the draft's clue string no longer equals it.
6. **After applying.** The summary stays on screen for that exact clue set and disappears with the next clue change. Nothing is stored: the added digits become ordinary clues, a later run treats them as locked like any other (D041), and Finish is unchanged (§8, decisions 5 and 7). "Analyze in solver" on the same draft reproduces the logical evidence.

## 5. Tasks (provisional)

One reviewed commit per task on `feat/m3-construction-assistant`, as in M2.5 and M2.6. Long acceptance runs are gated by an environment variable (`M3_ACCEPT=1`), run alone and in the background, with the power state recorded next to every timing.

| Task | Deliverable | Acceptance |
| --- | --- | --- |
| A01 | **Evaluator**: `countClues` with witnesses; `quality` and `logicalCandidates` on the `result` event, worker passthrough; `web/src/assistant/evaluate.ts` with the verdict cache. | On all 131 evaluation-corpus cases the verdict equals the corpus label, every returned witness passes the test-only grid checker, and the two witnesses of a `multiple` verdict differ. `quality` is `perfect-verified` exactly for the cases the corpus solves with a unique count, and never for a conditional run, a full grid or a budget-cut run (table-driven). Golden traces `@1`/`@2`/`@3` byte-identical; `result-contract.test.ts` extended, not relaxed. |
| A02 | **Assistant input set** (test-only, `web/tests/assistant/`): 132 seeded inputs (the 10 unique corpus cases × 1, 3, 8, 15 clues removed; `classicCase` seeds 1–40 × 2 and 10 clues removed; 0, 1, 4 and 8 clues × 3 seeds), plus impossible inputs (direct conflicts; the corpus's zero-solution cases). An independent checker built on the Algorithm X oracle. | The set regenerates byte-identically from its seeds; the oracle labels every input (count 0, 1 or ≥ 2); the checker imports nothing from `src/assistant` or `src/solver`. |
| A03 | **Search for Unique and Open**: PRNG, input classification, stages 0–2, certificates. | On all 132 inputs × 2 seeds: entered clues unchanged and additions only on empty cells (property test); the oracle finds exactly one solution for `G ∪ A`; for every clue marked necessary the certificate is a valid second solution of the grid without it, and a corrupted certificate fails the check; no clue reported necessary is removable per the oracle; Open never proposes a clue. |
| A04 | **Search for Perfect**: stages 3–4, helper rule, certificate reuse. | For every `proposal` outcome an independent `solveClassic` run at the 60 s preset reports `unique` and `solved` with no `unique-only` technique in its steps; no clue is `necessary` without a certificate; a clue kept after a non-solving run is always `unverified` with a reason (table-driven over every `stopReason`). |
| A05 | **Budgets and result contract**: the three work budgets, the time safety stop, `partial` results, `AssistResult`. | With a fake clock and small budgets, each stage can be cut and returns a proposal whose stated evidence the oracle confirms; a cut evaluation is never reported as a verdict; three runs of every input with the same seed give identical results minus timings whenever the run ends by work or completion; `structuredClone` round-trip. |
| A06 | **Worker and controller**: `assist-classic`, progress and proposal events, Cancel, validation of the request. | Real-worker test: Cancel during pruning leaves the last proposal snapshot and no late event changes it; malformed requests end in an `error` terminal; the impossible inputs of A02 give `impossible` or `unknown` and never a proposal. |
| A07 | **Editor action** `assist` and the `assist` edit label. | Property test over random drafts and proposals: every entered clue is unchanged after apply; one undo restores every cell exactly (value and notes; selection is outside history); redo re-applies; apply on a draft whose target cell is filled changes nothing; a backup holding an `assist` edit restores. |
| A08 | **Creator UI**: panel, running state, preview overlay with the non-colour mark, the four status lines, Apply / Try another / Discard, stale-proposal guard, the time-limit setting. | Playwright: from a partial draft, Perfect produces a preview, Apply adds the clues and Ctrl+Z removes them all at once; a conflicting draft cannot start; a zero-solution draft shows "no solution" and no preview; Cancel keeps a stopped proposal; the same seed entered twice gives the same preview. Existing creator specs unchanged. |
| A09 | **Benchmark and defaults**: counts, logical runs, work and time per stage on the A02 set, in vitest and through the real worker in Chromium, on mains; the count reservation; the two helper rules ("most candidates", "fewest candidates"). | `docs/history/m3-benchmark.md` with the numbers and the power state; the per-count cap, the per-evaluation cap, the run budget and the default time limit chosen from them and recorded; §6 targets confirmed, or brought back to the user with the measurements and options. |
| A10 | **Docs and whole-suite acceptance**: `docs/solver/architecture.md` (evaluator, `quality` on the result), the progress and verification records, this spec's status line; `npm test`, `typecheck`, `lint` one at a time. | Docs describe only what A01–A09 verified; zero failures except documented, pre-existing ones. |

Ordering: A01 → A02 → A03 → A04 → A05 → A06 → A07 → A08 → A09 → A10. A07 touches only `domain/` and can run in parallel with A03–A06.

## 6. Acceptance targets (provisional)

Correctness targets are firm. Time and rate targets are estimates from §2.2 and are confirmed or renegotiated in A09, never lowered silently.

| Metric | Target |
| --- | --- |
| Entered clues | 0 changed or removed, on every input, target and seed |
| Unique proposals vs the Algorithm X oracle | 0 disagreements: exactly one solution with the additions, at least two without any clue marked necessary |
| Perfect proposals vs an independent `solveClassic` run | 0 disagreements: `unique` and `solved`, no uniqueness-dependent step |
| False claims | 0 clues marked necessary without a valid certificate; 0 `removable` clues left in a proposal; 0 "no solution" on a solvable input |
| Impossible inputs | every conflict and every zero-solution corpus case reported as such, with no proposal |
| Determinism | identical result (minus timings) on 3 runs of every input for one seed, for runs ending by work or completion |
| Variety | for each of the 12 sparse inputs, 5 seeds give at least 4 distinct solution grids |
| Unique, time | every input under 10 s in vitest on mains (provisional) |
| Unique, minimality | `verified` on every input where no count reached its cap |
| Perfect, reach | `proposal` on at least 90 % of the 132 inputs within the 180 s default (provisional) |
| Undo | one undo restores the draft exactly; one redo re-applies |

## 7. Risks and open items

- **Perfect may be slow.** A logical run that does not solve costs its whole cap (about 10–15 s at 1.8M units), and the cap cannot drop far without failing ordinary sparse puzzles (§2.2). If A09 shows the 90 % target out of reach, the options are a longer default limit, a smaller cap with a lower reach, or a difficulty ceiling (§8, decision 1), and the choice goes back to the user.
- **"Not verified" will be common under Perfect.** A typical Perfect proposal will have several clues that are needed by the solver but not proved necessary. The wording in §4.4 and §4.8 carries this; without it the status reads as a defect.
- **Hard results are unlikely.** M2.6 records that the tier 5–6 detectors rarely produce a step (Escargot and Inkala never did). The helper loop then adds clues until simpler techniques suffice, so Perfect proposals will tend to be easy puzzles. This is a limit on difficulty, not on soundness.
- **Stage 1 is unmeasured.** The number of counts and the variety of solutions are estimates. If either is inadequate, the fallback is a seeded value order in the exact search for witness search only. That edits `exact.ts` and D103 §4.1, so it needs its own approval and a proof that the default path stays byte-identical.
- **Engine contract additions.** `quality`, `logicalCandidates` and the witness-keeping count are additive, but they touch M2.6's result contract and its tests. A01's gate is unchanged golden traces and an extended, not relaxed, contract test.
- **M2.6 is not merged.** This design reads its entry points at `71887c8`. If they change before the merge, §2.1 and A01 are re-checked first.
- **One long request in one worker.** Dozens of engine runs in one worker are assumed to release their workspace and leases; A06 checks accounted workspace before and after a run.
- **New edit label.** A build without `assist` in `EDIT_LABELS` rejects a backup that contains such an edit. `formatVersion` stays 2 unless the user prefers a bump; reusing the existing `paste` label would avoid the question at the price of a less honest history.
- **Sibling proposals.** The technique-selection proposal would let a creator restrict the technique set; the evaluator's identity already has a slot for it. The M4 proposal may introduce a file-version migration; if decision 5 is ever answered "store it", the stored evidence should ride that migration.
- **Out of scope:** per-clue accept or reject inside a preview, best-of-several-seeds search, symmetry, naming the clue that makes a draft unsolvable, variants.

## 8. Decisions for the user

Product choices this design could not take from an earlier decision. Each has a recommended default; none is written above as decided.

| # | Question | Recommended default | Alternatives |
| --- | --- | --- | --- |
| 1 | Which logical path counts for Perfect in the assistant, and may the creator cap the difficulty? | The whole unconditional profile under the default policy (what Solve uses), with no difficulty control in M3. The hardest tier used is shown. | A "hardest technique allowed" control now (depends on the technique-selection proposal, and bounds cost); singles-only Perfect as a fast preset. |
| 2 | What is the first seed of a run? | Derived from the clues: the same draft gives the same first proposal; "Try another" moves to the next seed; the seed is always shown and can be typed. | A fresh random seed on every run, shown afterwards. |
| 3 | May the assistant run on an empty or nearly empty grid, in effect generating a puzzle? | Yes, with no minimum clue count: D041 only locks what was entered. | Require a minimum number of entered clues; or offer generation as a separately named action. |
| 4 | Time limit for the assistant. | Its own setting with presets 60 s, 180 s (default) and 600 s, provisional until A09. | Reuse the Solve setting (15 / 60 / 180 s); a single fixed limit. |
| 5 | Is the target and its evidence stored with the draft or the finished puzzle? | No: memory-only, as Solve results are (D047, D064). The library shows no verified badge in M3. | Store target, evidence summary, seed and assistant version on the draft and puzzle (format change, backup migration, library badges). |
| 6 | May a proposal that does not reach the selected target be applied (for example Unique verified, Perfect not established)? | Yes, labelled with what it does and does not verify. | Apply only when the target is verified. |
| 7 | Are assistant-added clues remembered as such after Apply? | No: they become ordinary clues, undo is the way back, and the next run locks them like any other. | Keep provenance in the draft (format change) to show them differently and to offer them for removal in a later run. |

## 9. Entries to apply on approval

No `D` number is assigned in this draft. The next free number is read from `docs/decisions.md` on `master` at merge time.

- **Decision entry** (new `D<n>`): "Approve the M3 classic construction assistant, sequenced after M2.6. The assistant adds digits only to empty cells and never changes an entered clue (D041). Search and evaluation are separate: a seeded, reproducible search (`assistant@1`) proposes; every claim comes from the M2.6 engine run on the proposed clues: an exact count from those clues for Open and Unique (D049), and `perfect-verified` from one primary run for Perfect (D056, D069). The result keeps target, count, logical-path and minimality status separate. Removability per added clue is 'necessary', proved by a second solution of the grid without it, or 'not verified'; clues proved removable are dropped; a stalled or budget-cut technique search is never reported as proof (D034's open details are settled this way; Open adds nothing, D040). Verdicts are cut by work units, time is a safety stop, Cancel keeps the last verified proposal (D042, D050). Zero-solution and conflicting inputs are reported as impossible with no proposal (D011's open detail). Applying a proposal is one undoable edit. Results are memory-only (D047, D064). The answers to §8 are recorded with this entry." Source: this proposal. Alternatives rejected: a production copy of the test generator (D052); Perfect evaluation at every pruning step; reporting a stall as non-existence of a path.
- **Roadmap row** (replace row M3): "M3 | Classic construction assistant: from a partially authored classic draft, a seeded, reproducible proposal of clue additions for the Perfect (default), Unique or Open target, evaluated by the M2.6 engine and applied as one undoable edit. | Existing clues preserved; additions-only proposal; target evidence from an independent count and, for Perfect, a complete checked path; each added clue necessary with a second-solution certificate, or not verified; applying the proposal undoable; §6 targets met. | [Spec](specs/2026-11-10-m3-construction-assistant.md) under D<n>; one reviewed commit per task (A01–A10)." The roadmap's paragraph "For Perfect minimality" gains a pointer to §4.4.
- **README index**: while proposed, under the existing "Proposed, not approved" line: "[M3 classic construction assistant](specs/2026-11-10-m3-construction-assistant.md)". On approval: "M3 construction assistant: [approved specification](specs/2026-11-10-m3-construction-assistant.md) (D<n>)."
