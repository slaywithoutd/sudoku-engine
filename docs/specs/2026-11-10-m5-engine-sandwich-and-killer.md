# M5 engine — the sandwich rule and the remaining killer families (proposal)

Status: **proposed, not approved.** No decision number is assigned; see §16. Drafted 2026-11-10 as one of several specs written in parallel for the next roadmap stages. It covers the engine half of roadmap row M5 only. Nothing in it is implemented.

Related: [M2.5 engine design](2026-09-17-engine-design.md) (D100), [M2.5 plan](../plans/2026-09-18-m25-engine.md), [M2.6 engine hardening](2026-09-22-m26-engine-hardening.md) (D103), [killer families](../solver/techniques/killer.md), [ALS guide](../solver/techniques/als.md), [engine architecture](../solver/architecture.md), [roadmap](../roadmap.md), [decisions](../decisions.md) D049, D052, D055, D056, D061, D068, D070, D071, D080, D093, D094, D100, D101, D102, D103. The UI round-trip is designed in the M4 proposal `docs/specs/2026-11-10-m4-variants-create-play.md`, written by a sibling session at the same time; this document does not depend on its content and was written without reading it.

What was verified and what was assumed: every row of §2 was read in the code on `master` at `f07fc20`, or, where marked, on `feat/m26-hardening` at `71887c8`. No test, benchmark or probe was run for this proposal (another session was running the whole suite), so **every cost figure in §10 is a declared target, not a measurement**, and the counts in §4 and §6 that are marked "by hand" were computed on paper.

## 1. Objective and non-goals

Deliver, without any screen change and in the manner of M2.5:

1. **The sandwich rule** as a production rule module `sandwich@1`: exact semantics, complete-assignment check, exact-phase forward check, assumption-free rule maintenance, and two named technique families (crust placement and segment sums) whose every step is checked by the existing checker (D052, D061).
2. **The remaining killer families**: cages beyond the K01 input box, cage locks, innies/outies over several houses, combinations on a residual, and sum-restricted ALS.
3. **Three proof rules and no new proposition**: `cage-combination@1` for killer, `sandwich-distance@1` and `sandwich-segment@1` for sandwich. Everything else is composed from rules that exist.
4. **Independent evidence** (a sandwich evaluator in the variant oracle, per-elimination tests, lemma fixtures, property tests), **new profile identities** so that no existing trace moves (D094), and **budgets in work units**.

Proof checking, count independence from human-pruned candidates (D049 as restated by D100 and D103) and Perfect semantics (D056) do not change. The new families use no uniqueness assumption, so their steps can serve a Perfect path.

Non-goals:

| Item | Reason |
| --- | --- |
| Any UI, the definition file format, editing gestures | M4 proposal and a later M5 UI spec; §11 only states what the engine offers them |
| Custom sizes; converting the 81/9 bound files | M2.5 §3.1 stays: new files carry no literal 81, 9 or 27 |
| Other sandwich-like rules (crusts other than the least and greatest symbol, X-sums, little killer, between lines), repeat-digit cages, two-digit arrow circles | Not in the roadmap row |
| Chains or Death Blossom through sum-restricted sets; doubly linked sum-restricted XZ | Bounded out in §6.6 |
| Retaining a sandwich segment sum as a fact that other families consume | Recorded as an extension (§12) |
| Dynamic thermometer bounds in chains | Still deferred from M2.5 §8; unrelated to this row |
| A `combination` proposition | Replaced by a rule that needs no new proposition (§6.1, §13) |
| Retraining `model-1`, enabling the `@2` policies | D101 stands; new families run on declared constants |
| Changing K01, K02 or any classic family | Their ids, profiles and traces are frozen (§9) |

## 2. Findings from the code

| Finding | Where | Consequence |
| --- | --- | --- |
| `RuleModule` has `normalize/validate/checkComplete/capabilities/propagate/checkPrimitive` and an optional `prune(rule, problem, values, masks)` that "must never drop a value that some completion of the partial assignment uses". | `rules/types.ts:73-96` | The sandwich module fits the interface as it is. |
| `productionRules()` registers five modules; an unknown type fails assembly with `unsupported-rule`, one issue per constraint. | `rules/registry.ts:13-21`, `rules/assemble.ts:146-150` | Registering `sandwich@1` changes nothing for problems that do not declare it. The failure path is what §11 reports to the UI. |
| A rule publishes at most one sum, named `${rule.id}:sum`; sums have at most 16 cells, coefficients up to 8 in size, at most 8 premises per combination. | `rules/assemble.ts:277-292`, `limits.ts:20-34` | A sandwich cannot publish its segment as a capability: the segment depends on where the crusts are. |
| `cage@1` accepts 2–16 cells and a positive total, publishes an all-different scope and a unit sum; its `prune` enforces its own distinctness and then bounds. | `rules/cage.ts:71-87`, `101-111`, `117-141` | Large cages already assemble and count; only their logic is missing. |
| Sum maintenance is bounds only. | `rules/linear-rule.ts:54-82`, `168-207` | A large cage is narrowed by bounds and by nothing else today. |
| K01 takes a cage with 2–5 unsolved cells and an input box of at most 16,384; it reports `cage-box-out-of-profile` only when every considered cage is outside. `liveCages` accepts only the sum of a `cage@1` rule with the all-different fact of the same rule. | `techniques/killer.ts:23-29`, `43-63`, `238-240` | A five-cell cage with full domains (59,049) and every cage of six or more cells get no combination step. |
| K02 uses one full-cover container, at most 7 of at most 9 touching cages, and applies only bounds to the residual; "Two-house containers stay outside this profile". | `techniques/killer.ts:282-297`, `306-319`, `392-399` | The M2.5 design sized `linear-combine@1` for two houses (its §3.3 C), but no technique uses it that way. |
| `linear-sum@1` needs exactly one domain fact per sum cell and concludes one negative literal or `false`; `linear-combine@1` takes 2–8 sums with multipliers ±1. | `proof/linear.ts:46-95`, `104-164` | Reused unchanged. |
| `table-filter@1` accepts relation, all-different and sum constraints over at most 16 cells with a leaf box of at most 256. | `proof/tables.ts:337-417` | A sum-restricted set could be proved by tables, at the price of the same box bound K01 has. |
| `cases@1` joins branches whose result is the common conclusion or `false`; `assume@1` is refused under the `unconditional` policy. A node has at most 64 premises and 64 scope entries. | `proof/assumptions.ts:41-63`, `182-216`, `proof/checker.ts:105`, `796-797` | A case split over crust positions (at most 9 alternatives, depth 2) fits. |
| A rule-maintenance job has no descriptor and is checked as `unconditional`. | `scheduling/select.ts:363` | Sandwich rule maintenance cannot use assumptions. It needs an assumption-free lemma (§4.3). |
| `support@1` narrows a cover to the cells that still hold the symbol, `cover-clause@1` turns a cover or a domain into a positive clause, `all-different-subset@1` restricts a scope, `weak-link@1`, `resolution@1`, `contradiction@1` and `domain-restrict@1` do the rest. | `proof/counts.ts:14-32`, `53-68`, `proof/primitives.ts:344-420`, `proof/assumptions.ts:92-121` | The case trees of §4 need no further rule. |
| Rule-owned primitives go through `declaredRule`, which demands no open assumption and the rule as the only provenance. | `proof/primitives.ts:465-487` | A sandwich lemma with literal premises (possibly assumed) or a second rule's fact cannot use that path; §4.2 registers ordinary strategies instead. |
| The ALS index walks every proved all-different fact but keeps only sets with exactly n+1 symbols; the ALS grammar demands the same. | `indexes/als.ts:160`, `172`, `techniques/als-grammar.ts:49` | A sum-restricted set (more candidates, fewer combinations) is invisible to C18/C19. |
| `profileFor` returns `variants-expanded@1` or `variants-conditional@1` for any problem with a constraint other than `all-different@1`; the profile is part of the scheduling options and of the run identity. K01 is tier 1, K02 tier 2, both `D,A,S,V`. | `techniques/profiles.ts:19-31`, `classic-run.ts:282-292`, `conditional.ts:109`, `460`, `techniques/manifest.ts:7955-8017` | Adding rows to `@1` would change the trace of every existing variant problem. New rows need new profile ids (§9). |
| Rules plus techniques may not exceed 256 jobs. | `scheduling/ledger.ts:58`, `techniques/registry.ts:205` | Seven more rows lower the constraint headroom (§12). |
| On `master` the exact phase calls every `prune` hook to a fixed point, one work unit per call; peers come from `all-different@1` rules only; rule parameters must be a flat object of at most 16 scalar fields. | `exact.ts:93-120`, `205-221`, `280-298` | A sandwich total is one integer field. The hook must not rely on peers. |
| On `feat/m26-hardening` the exact phase keeps the hook contract: every hook reruns after any mask change, one unit per call, method `original-dfs@2`; the Explain tier cap is 100,000 units per job per state from tier 3; the work budget is 120 units per millisecond; a step may hold 4,096 nodes and 2,000,000 bytes. | branch files `web/src/solver/exact.ts`, `scheduling/work.ts`, `classic-run.ts`, and `docs/history/m26-implementation-progress.md` | §5 and §10 are written against the M2.6 form. It is not on `master` yet and may still change. |
| The variant oracle knows all-different, sum, order and difference, and imports nothing from `src/solver`. | `tests/solver/oracle-variants.ts:1-28` | It needs a sandwich evaluator before it can judge the engine (§8). |
| Golden traces record technique ids and effects, not node ids. `Assembly.supportSignature` lists every registered primitive id but is read nowhere as identity. | `tests/unit/solver/golden-traces.test.ts:8-15`, `rules/assemble.ts:416-420`; grep of `supportSignature` in `web/src` | Registering three primitives moves no trace, as the two M2.5 primitives did not. |
| D102 left about 250k units per step of rule propagation on kropki and mixed boards; the M2.6 record reports a classic basic step at about 7.5k units after its T04 and kropki boards solving within 8M units. | D102; M2.6 progress record, T04 | Not re-measured here. §10 sets sandwich budgets relative to the classic figure. |

## 3. Sandwich semantics

Let the problem have symbols with values `symbolValue(problem, s)` (`problem.ts:63-66`). `lo` is the symbol of least value and `hi` the symbol of greatest value (1 and 9 on a classic grid); `Mid` is every other symbol and `M` the sum of the values in `Mid` (35 on a classic grid). No literal appears in the code: both crusts are read from `problem.symbols`.

A `sandwich@1` instance is `{ id, type: "sandwich@1", cells, parameters: { total } }`. `cells` is the line `L = (c₁ … c_m)` in order from one end to the other, with the clue drawn outside the grid at either end. The instance is satisfied by a complete assignment `v` exactly when

1. exactly one index `p` has `v(c_p) = lo` and exactly one index `q` has `v(c_q) = hi`, and
2. the values of the cells strictly between `c_p` and `c_q` add up to `total`. When the crusts are adjacent the sum is 0.

Validation (`validate`):

- `cells` are distinct known cells and their count equals the symbol count;
- the cell **set** equals the scope of an `all-different@1` constraint of the same problem. A sandwich clue belongs to a row or column, and the proofs below use that house's all-different, cover and full-sum facts. A line that is not a house is rejected with `invalid-scope`;
- `parameters` is exactly `{ total }` with `0 ≤ total ≤ M`, a safe integer.

`normalize` keeps the order and reverses the line when its last cell id is lower than its first, so both reading directions give one instance. `checkComplete` evaluates conditions 1 and 2 by itself and does not rely on the house. The module publishes no all-different, cover, relation or sum capability: the house owns the first two, and no fixed sum exists before the crusts are known. A line without a clue has no instance.

## 4. Sandwich in the proof vocabulary

### 4.1 What exists and why it is not enough

| Candidate | Verdict |
| --- | --- |
| `relation@1` over the line | Nine cells are within the 16-cell bound, but the valid rows of one clue run to tens of thousands (80,640 for a clue of 0 on nine symbols; by hand); the bound is 256 tuples (D068). |
| A `sum` capability | The cells of the sum are the ones between the crusts, which are not known at assembly. |
| `cases@1` over the crust positions, with a sum inside each case | Fits. The M2.5 inventory (its §3.3) named this route and left out one piece: the step from "the crusts are here" to "these cells sum to the clue". |

### 4.2 Decision: no new proposition, two rules that read the rule root

The fact `{ kind: "rule", constraintId }` already exists for every rule instance (`rule-instance@1`). The two sandwich lemmas take it as their first premise and read the instance (line and total) from the assembled problem, the way `declaredRule` resolves an instance (`proof/primitives.ts:465-473`). They are registered as ordinary strategies beside `LinearSumStrategy`, in a new `proof/sandwich.ts`, because they need what `declaredRule` forbids: premises that carry assumptions, and provenance from a second rule. The pure helpers that compute `lo`, `hi`, `Mid` and the cells between two positions live in `rules/sandwich.ts` and are shared by the module, the lemmas, discovery and the grammar.

A `sandwich` proposition was considered and rejected: it would add a fact kind to the codec, transport, replay and fact store (the cost M2.5 paid for `sum`, its risk 6) for a fact that is never combined or derived, only read.

Throughout, `W` is the rule fact of a valid `sandwich@1` instance with line `L` and total `T`, `A` is an all-different fact whose cells include every cell of `L`, and for positions `i ≠ j`, `B(i,j)` is the set of cells strictly between `c_i` and `c_j` and `n = |i − j| − 1` its size.

### 4.3 Lemma SD — `sandwich-distance@1`

- **Premises:** `W` and `A`, in that order. No parameters.
- **Conclusion:** the clause `¬(c_i = lo) ∨ ¬(c_j = hi)` for two different positions of `L`.
- **Check:** accept exactly when no `n`-element subset of `Mid` has value sum `T`. For `n = 0` the only subset is empty, so the clause is accepted exactly when `T ≠ 0`. The check enumerates at most 2^(m−2) subsets (128 on nine symbols) and reads no domain.
- **Soundness.** Take any assignment that satisfies `W` and `A` and has `c_i = lo` and `c_j = hi`. By condition 1 of §3 these are the only cells holding `lo` and `hi`, so the cells of `B(i,j)` hold values of `Mid`; by `A` they are pairwise different; by condition 2 they add up to `T`. That is an `n`-element subset of `Mid` with sum `T`, which the check excluded. So no such assignment exists, which is the clause. ∎
- Provenance is the union of both premises; no assumption is involved. The clause for `lo` at `j` and `hi` at `i` is a separate node with the same check.

### 4.4 Lemma SG — `sandwich-segment@1`

- **Premises:** `W`, a positive literal `c_i = lo` and a positive literal `c_j = hi`, in that order, with `i ≠ j`. Each literal may be a given, a derived fact or an assumption.
- **Conclusion:** if `n ≥ 1`, the proposition `sum(B(i,j), 1 … 1, T)` in canonical cell order; if `n = 0` and `T ≠ 0`, `false`. With `n = 0` and `T = 0` there is nothing to conclude and the node is rejected.
- **Soundness.** Any assignment satisfying the three premises has its only `lo` at `c_i` and its only `hi` at `c_j` (condition 1), so condition 2 says the cells of `B(i,j)` add up to `T`. With no cell between, the sum is 0, which contradicts `T ≠ 0`. ∎
- The conclusion inherits open assumptions, provenance and conditional taint from all three premises through the ordinary `derived` path. The sum has at most `m − 2` cells, unit coefficients and a total of at most `M`, inside the `sum` bounds.

A positive literal for a placed crust is one `cover-clause@1` node on the cell's singleton domain fact (`primitives.ts:383-396`).

### 4.5 The branch certificate

Both named families reason inside a branch "the `lo` is at `c_i` and the `hi` is at `c_j`". The certificate of a branch is fixed, so the grammar can rebuild it from the view:

1. `X_i` and `Y_j`: `assume@1` nodes. When a crust has a single position left, its literal is closed instead (`support@1` and `cover-clause@1` on the house cover, or `cover-clause@1` on a singleton domain) and there is no case split on that crust.
2. **Restricted domains.** For every other line cell `c` whose domain holds `lo`: `weak-link@1` on `A` (`¬(c_i = lo) ∨ ¬(c = lo)`), `resolution@1` with `X_i`, `domain-restrict@1`. The same with `Y_j` for `hi`. For `c_i` and `c_j` themselves: `domain-restrict@1` with the positive literal. The result is a domain `D′` for every line cell in which `c_i` is `{lo}`, `c_j` is `{hi}` and no other cell holds a crust.
3. `G = sandwich-segment@1(W, X_i, Y_j)`.
4. **Inside:** `all-different-subset@1(A → B)` and `cage-combination@1` (lemma CC, §6.1) on that scope, `G` and the `D′` of `B`.
5. **Outside**, only where a conclusion needs it: `linear-combine@1([H, G], [+1, −1])`, where `H` is the full sum of the house (lemma M4 of M2.5), gives `sum(L ∖ B, 1 … 1, Σ − T)`; then `all-different-subset@1(A → L ∖ B)` and lemma CC on the `D′` of those cells. Because `c_i` and `c_j` have singleton domains, the combinations CC considers are exactly the ones that contain both crusts.

With adjacent crusts and a total of 0 there is no segment: steps 3 and 4 are skipped and step 5 applies lemma CC to `A`, `H` and the `D′` of the whole line.

A branch is **dead** when step 3, 4 or 5 concludes `false`. Every node is an existing rule or one of the three new ones; the certificate adds no inference of its own.

### 4.6 Rule maintenance — `rule-sandwich@1` (tier −1, unconditional)

Static distance only, so that it is cheap, needs no assumption and works on the opening position, where it matters most (a total of 35 forces the crusts to the ends, a total of 0 makes them adjacent).

Let `P` be the positions whose domain holds `lo` and `Q` those whose domain holds `hi`. Remove `lo` from `c_i` when every `j ∈ Q`, `j ≠ i`, fails the SD check for the distance between `i` and `j`. Symmetrically for `hi`.

Proof of one removal of `lo` from `c_i`: `support@1` on the house cover of `hi` and the domain facts of the line, `cover-clause@1` (the clause "some `c_j`, `j ∈ Q`, is `hi`"), one `sandwich-distance@1` node per `j ∈ Q ∖ {i}`, one `weak-link@1` on the domain of `c_i` when `i ∈ Q`, and one `resolution@1` per member of `Q`; then the ordinary `domain-restrict@1` closure. That is at most `2·|Q| + 3` nodes for a removal, shared nodes counted once per proposal. A closed grammar `checkSandwichMaintenance` in `variant-grammar.ts` recomputes `P`, `Q` and the removals and pins every node, as `checkSumMaintenance` does.

### 4.7 The two named families

Both are `discharged` families (they assume and discharge, like 18 existing rows). A **live pair** is `(i, j)` with `i ∈ P`, `j ∈ Q`, `i ≠ j`, that passes the SD check. On a nine-cell line a clue leaves at most 30 live pairs before any narrowing (totals 14 and 15, where 2, 3 and 4 cells may lie between; by hand).

**SW01 Sandwich crusts** (`sw01@1`, tier 2, `sw01-profile@1`). Removes a crust candidate whose every partner is impossible under the current domains.

- *Profile:* one sandwich line with at most 32 live pairs; a proposal of at most 2,048 nodes, taking targets in canonical order and leaving the rest for the next proposal.
- *Certificate for removing `lo` from `c_i`:* assume `X_i`; the `hi` clause of §4.6; `cases@1` over `j ∈ Q` in the scope of `X_i`, where the branch of a statically impossible `j` closes with `sandwich-distance@1` and `contradiction@1`, the branch `j = i` with the domain weak link, and every live pair with a dead branch certificate; the cases node concludes `false`; `discharge@1` concludes `¬(c_i = lo)`. Symmetric for `hi`.
- *Exclusions:* `no-sandwich-line`, `sandwich-crusts-out-of-profile`.

**SW02 Sandwich segments** (`sw02@1`, tier 3, `sw02-profile@1`). Removes a candidate `(c, d)` of a line cell that no live branch allows.

- *Profile:* one sandwich line with at most 12 live pairs, at least one branch not dead, proposal of at most 2,048 nodes.
- *Certificate:* `cases@1` over the `lo` positions; inside each, `cases@1` over the `hi` positions; each leaf is closed as in SW01 or carries a branch certificate that concludes every removed literal: by lemma CC inside when `c ∈ B`, by lemma CC outside when `c ∉ B`, by the domain weak link when `c` is the crust cell of that branch. With several removals the leaves conclude their conjunction (`conjunction@1`) and each effect root is its projection. When both crusts are placed there is one branch and no assumption: the certificate is steps 3–5 of §4.5.
- *Exclusions:* `no-sandwich-line`, `sandwich-segments-out-of-profile`.

Soundness of both follows from the checked rules: the two clauses cover every position of each crust (house covers), each branch is derived under its two assumptions only, and `cases@1` discharges them.

### 4.8 What the sandwich logic does not derive

It is deliberately weaker than exact line consistency: the inside and the outside of a branch are judged separately (the outside digits are not tied to being the complement of the chosen inside combination); two sandwich lines interact only through shared candidates; lines above the profile bounds are left alone. A puzzle that needs more ends in an honest `stalled-within-profile` and the exact phase still counts it (M2.5 §3.14).

## 5. Exact phase: the sandwich `prune` hook

Trusted evidence code, never a proof premise, validated only by the oracle differential (D049 as refined by D100 and D103). For placed cells it reads `symbolMask(value)`, as the existing hooks do.

1. For every line cell compute the least and greatest value of its mask without the two crusts (`none` if nothing remains), and prefix sums of both along the line.
2. A pair `(i, j)`, `i ≠ j`, with `lo` in the mask of `c_i` and `hi` in the mask of `c_j` is **feasible** when every cell between has a value left and `Σ least ≤ T ≤ Σ greatest` over the cells between (for adjacent crusts: `T = 0`).
3. Keep `lo` in `c_i` only if some feasible pair has its `lo` at `i`; keep `hi` in `c_j` likewise. Keep a non-crust value `d` in a cell `c` only if some feasible pair has `c` neither at a crust position nor inside its segment, or has `c` inside with `T − (Σ greatest of the others) ≤ value(d) ≤ T − (Σ least of the others)`.
4. Return `null` when no pair is feasible or a cell is left empty; otherwise the narrowed masks of the line.

**Soundness.** Let `v` be any completion of the partial assignment that satisfies every rule, and let `p`, `q` be its crust positions on this line. The masks the session passes in contain `v` (the session's own invariant). The values of `v` between `p` and `q` are not crusts (condition 1 of §3), lie in their masks and add up to `T`, so `(p, q)` passes step 2 and every value of `v` in the segment passes the interval test of step 3. Values of `v` outside the segment are kept by the first clause of step 3, and the crusts by its first sentence. So no value of `v` is removed. The argument uses only the sandwich's own semantics; it does not use the distinctness of the line. ∎

Cost: at most `m·(m−1)` pairs and `m − 2` cells per pair, about 500 mask operations per call on nine cells before any narrowing. The hook is called once per fixed-point pass and charged one unit, as every hook is under `original-dfs@2`. Whether one unit is honest for this hook is an open item (§12); the method id does not change because no existing problem has a sandwich rule.

Not done in the hook: distinct-digit combinations. They are the first fallback if the count budget of §10 is missed.

## 6. The remaining killer families

A **unit sum over a distinct set** is a closed, unconditional `sum` fact `S` with all coefficients `+1` together with an all-different fact `A` whose cells include the cells of `S`. A live cage is the standing example; a residual and a sandwich segment are others.

### 6.1 Lemma CC — `cage-combination@1`

- **Premises:** `A`, `S` as above, and one proved domain per cell of `S`, none missing or extra (the LS convention). The rule accepts any proved domain; each named grammar pins which one it must be: the current exact domain fact (D061), or inside a sandwich branch the restricted domain of §4.5. `S` may also be a sum derived in the same proof.
- **Definitions.** `C` is the cell set of `S`, `n = |C|`, `T` its total, `D_c` the domains. A *combination* is a set `K` of `n` different symbols whose values add up to `T`. `K` is *feasible* when the cells can be matched one-to-one to the symbols of `K` with each symbol in its cell's domain. `𝒦` is the set of feasible combinations.
- **Conclusions**, one per node:
  1. `¬(c = d)` for `c ∈ C`, `d ∈ D_c`: accepted when no feasible combination has a matching that gives `d` to `c`;
  2. `cover(d, C_d)` with `C_d` the cells of `C` whose domain holds `d`: accepted when `𝒦` is not empty and every member contains `d`;
  3. for two different symbols `x`, `z`, the clause of all positive literals `c = x` and `c = z` available in `C`: accepted when `𝒦` is not empty and every member contains `x` or `z`;
  4. `false`: accepted when `𝒦` is empty.
- **Soundness.** Take any assignment `v` that satisfies the premises. The values `v(c)`, `c ∈ C`, are pairwise different (`A`), add up to `T` (`S`) and lie in the domains. So `K* = { v(c) }` is a combination and `v` itself is the matching that makes it feasible: `K* ∈ 𝒦`. (1) If `v(c) = d`, then `K*` is feasible with a matching giving `d` to `c`, which the check excluded. (2) `K*` contains `d`, so some cell of `C` holds `d`, and that cell's domain holds `d`. (3) The same with `x` or `z`. (4) `𝒦` empty contradicts `K* ∈ 𝒦`. A stale but valid domain only enlarges `𝒦`, so the conclusions stay sound (the remark of `linear.ts:43-44`). ∎
- **Cost of a check:** at most `C(m, n)` subsets (126 on nine symbols) for the sum test, and a bipartite matching for each subset that passes it — at most 12 of them (four cells totalling 20, five cells totalling 25; by hand) on at most 9 × 9 edges. There is no input box.
- **Bounds:** `n ≤ 16` by the `sum` bound; arity at most 18. With `n` above the symbol count `𝒦` is empty.
- **Relation to K01.** A row of K01's complete table is a combination with a matching, so conclusion 1 removes exactly the candidates K01's projections remove, on cages of any size.

This is the route M2.5 recorded as the future path beyond the box bound (its §4.2), without the `combination` proposition it expected: the combinations are recomputed by the checker and never stored.

### 6.2 K03 Cage combination sets (`k03@1`, tier 1, `D,A,S,V`, unconditional)

- **Definition.** One live cage (as `liveCages` defines it) with at least one unsolved cell; every candidate of a cage cell that lemma CC conclusion 1 excludes is removed.
- **Bounds (`k03-profile@1`):** cages of 2 up to the symbol count cells, no box bound, at most 64 removals per proposal.
- **Certificate:** one `cage-combination@1` node per removal over the cage's all-different fact, its sum fact and the current domain facts, then domain closure. The grammar recomputes `𝒦` and the removals with its own code and pins the premises.
- **Why it is needed:** the roadmap's "larger cages". Raising K01's box instead would cost at least 231 leaves for a five-cell cage with full domains (59,049 / 256), and a six-cell cage (531,441) needs at least 2,076 leaves and as many unions, above the 4,096 nodes a step may hold.

### 6.3 K04 Cage locks (`k04@1`, tier 2, `D,A,S,V`, unconditional)

- **Definition.** A digit `d` that every feasible combination of a live cage contains (lemma CC conclusion 2) is locked in the cells `C_d`. (a) `d` is removed from every cell outside the cage that shares an all-different scope with each cell of `C_d`. (b) When `C_d` is a single cell, every other candidate of that cell is removed.
- **Bounds (`k04-profile@1`):** `|C_d| ≤ 4`, at most 64 removals per proposal.
- **Certificate:** the cover node; `cover-clause@1`; for (a) one `weak-link@1` on a scope holding the target and each cell of `C_d` and a `resolution@1` chain; for (b) the positive literal, one `weak-link@1` on the cell's domain per removed candidate and one `resolution@1`.
- **Why it is needed:** found missing. It is the cage form of locked candidates, a basic killer step that K01 cannot make because a table projection never leaves the cage. Whether an existing family (C03, C05) would pick up a retained cover of this kind was not verified, so K04 proposes its eliminations itself and nothing is assumed free.

### 6.4 K05 Multi-house innies/outies (`k05@1`, tier 3, `D,S,V`, unconditional)

- **Definition.** A container is a set of 2 or 3 pairwise disjoint full-cover scopes that are *linked*: some live cage meets two of them, and with three the link graph is connected. The criterion is geometry-free and on a classic grid selects neighbouring rows, columns and boxes. The cage sets tried for a container are: every cage inside it; every cage touching it; and the inside set plus one or two straddling cages. The residual is narrowed by `linear-sum@1`, as in K02.
- **Bounds (`k05-profile@1`):** at most 64 containers per state in canonical order; at most 12 straddling cages and therefore at most 80 cage sets per container (1 + 1 + 12 + 66); each `linear-combine@1` node holds one house and at most 7 cages, and a final node adds the group residuals; every intermediate and final residual has at most 16 cells. A cage is grouped with the first container house it touches. A container whose grouping breaks a bound is skipped; if all are, the family reports `container-out-of-profile`.
- **Certificate:** the nested `linear-combine@1` nodes, one `linear-sum@1` node per removal, domain closure. The grammar recomputes the grouping and the residual.
- **Why it is needed:** found missing. The M2.5 design sized LC for it and tested the two-house lemma fixture, but `k02-profile@1` excludes it (`killer.ts:286`). The 45 rule over two and three lines is the standard opening of a killer.

### 6.5 K06 Residual combinations (`k06@1`, tier 3, `D,A,S,V`, unconditional)

- **Definition.** A residual of a K02 or K05 combination whose coefficients all have the same sign (innies only, or outies only), with 2 or more cells that lie inside one proved all-different scope, is a unit sum over a distinct set after choosing the multipliers so the coefficients are `+1`. Lemma CC conclusion 1 removes candidates from it.
- **Bounds (`k06-profile@1`):** the K02 and K05 walks and bounds; residual of 2 up to the symbol count cells.
- **Certificate:** the combination node or nodes, `all-different-subset@1`, one `cage-combination@1` node per removal.
- **Why it is needed:** found missing. K02 and K05 apply bounds only, which treat two innies summing to 4 as `{1,3}`, `{2,2}` or `{3,1}`; the distinct set gives `{1,3}`. It is K03 applied to a derived sum and costs one walk it shares with K02 and K05.

### 6.6 K07 Sum-restricted ALS (`k07@1`, tier 4, `D,A,R,S,V`, unconditional, as C18 is)

- **Definition.** A *sum-restricted set* is a live cage (all its cells, 2–5 of them unsolved) whose candidate union has at least `n + 2` symbols, so that it is not an ALS. It *links* two symbols `x` and `z` when every feasible combination contains `x` or `z` (lemma CC conclusion 3); it then supplies the same occurrence clause an ALS supplies for that pair. K07 is ALS-XZ with one restricted common candidate, and ALS-XY-Wing, in which at least one set is sum-restricted and the others are sum-restricted sets or ordinary ALSs.
- **Bounds (`k07-profile@1`):** two or three sets, each of at most five unsolved cells (the C18 bound); cage sums only; single restricted common candidate. Doubly linked XZ, chains of four or more sets and Death Blossom petals are outside the profile.
- **Certificate:** C18's certificate, with the projection of a sum-restricted set being one `cage-combination@1` node in place of the table tree and its `table-project@1`. Restricted common candidates, target conflicts and the resolution are unchanged.
- **Soundness.** For XZ: the two clauses say each set holds `x` or `z`; the restricted common candidate says the two sets cannot both hold `x`; so one of them holds `z`, and a cell that conflicts with every `z` of both cannot be `z`. Nothing in this argument uses the n+1 count of an ALS, only the two clauses, and lemma CC proves the clause. XY-Wing is the same with three clauses.
- **Why it is needed:** named in the roadmap row. **No evidence exists that it fires on generated killers**; the task measures its hit rate and the report says so if it is zero outside fixtures.
- **Constraint on the implementation:** additive. A new descriptor and search; the C18/C19 descriptors, the ALS index entries and `checkAlsPattern` for existing patterns stay byte-for-byte in behaviour.

## 7. Interaction with existing families and with mixed problems

| Pair | Behaviour |
| --- | --- |
| Sum maintenance and K03 | Bounds run first at tier −1; lemma CC is at least as strong on a cage, so K03 finds what bounds missed. |
| K01 and K03 | On a cage inside K01's profile both would remove the same candidates. Under the unscored policies K01 sorts first inside tier 1 (same declared cost, lower id) and acts; K03 then finds nothing there. K03 alone serves the cages K01 excludes. |
| K02 and K05, K06 | K02 keeps single-house bounds. K05 adds containers of 2–3 houses, K06 adds combinations on residuals of either. No family repeats another's effect class. |
| C18/C19 and K07 | Disjoint by definition: a set with n+1 candidates belongs to C18, one with more to K07. |
| Naked and hidden subsets, ALS, chains | Unchanged; they see the candidates the K and SW families removed. |
| Sandwich and cages on the same line | Only through candidates. A segment sum is not retained, so no cage family reads it (§12). |
| Sandwich and order, difference, arrow, diagonal | Only through candidates. |
| Forcing families | Their branches still do not use sum, combination or sandwich contradictions: admissible in the algebra, absent from discovery, as today for `linear-sum`. |
| U01–U05 | Refuse on cells a sandwich touches, because the rule has no preservation certificate (D093). A test pins it. |
| Classic problems | Untouched: no new rule, the classic profiles and their traces unchanged. |

Capability letters stay `D`, `A`, `H`, `S`, `V`; the sandwich families resolve their lines from the problem's constraints, as the killer families resolve cages, and report `no-sandwich-line` (D080). Exclusion reasons added to the coverage ledger: `no-sandwich-line`, `sandwich-crusts-out-of-profile`, `sandwich-segments-out-of-profile`, `container-out-of-profile`, `no-linked-container`, `no-restricted-set`.

## 8. Independent evidence (D052)

- **Oracle.** `oracle-variants.ts` gains a `sandwich` constraint with its own evaluator on complete assignments and a forward check that only acts when both crusts are placed. It still imports nothing from `src/solver`. Its counts equal exhaustive brute force on 200 random 4×4 and 100 random 6×6 instances with sandwich lines before it judges the engine.
- **Generators.** `generate-small.ts` adds sandwich lines to small mixed problems. `bench/generate.ts` adds three families: sandwich, killer with cages of 5–9 cells, and mixed with sandwich. They go to a **new corpus file**; `corpus.json` is not touched because `model-1` records its hash.
- **Module.** Positive, negative and boundary fixtures (totals 0 and `M`, a line that is not a house, a reversed line, a non-integer total); `checkComplete` agrees with the oracle on complete grids; assembly rejects malformed instances; original-clue replay.
- **Exact phase.** Engine count equals oracle count on every generated case; the property "`prune` removes no value that an oracle solution uses" on 500 generated problems, 4×4 and 6×6 included; a deliberately unsound variant of the hook fails that test.
- **Per elimination.** For every accepted step of the new families on the generated corpus, forcing the removed candidate leaves the oracle with no solution on unique puzzles, and never removes a value of a known solution on any puzzle.
- **Lemma fixtures (non-applying certificates, D071).**
  - SD: total 0 with non-adjacent positions accepted; total `M` accepted at every distance but the full one; total 4 at distance two accepted (the least two middle values give 5); total 5 at distance two rejected; missing or foreign all-different premise, equal positions, a cell outside the line and a wrong crust symbol rejected.
  - SG: a three-cell segment; adjacent crusts with a nonzero total give `false`; adjacent crusts with total 0 rejected; swapped literals, a negative literal and a rule root of another type rejected; assumptions of the literals inherited, with an escaped-assumption negative.
  - CC: the four-cell cage totalling 10 with full domains (only `{1,2,3,4}`); the five-cell full-domain cage K01 excludes; an eight-cell cage; a nine-cell cage totalling 45 where every removal claim is rejected; a combination with the right sum and no matching; a cover for a required digit and its rejection when one feasible combination lacks the digit; a pair clause; `false` on an empty set; rejection of a non-unit coefficient, a sum cell outside the scope, a missing or extra domain premise and a target already absent.
- **Family fixtures.** Each of K03–K07, SW01 and SW02 gets the five evidence kinds the catalogue demands per alias (positive, negative, boundary, original-clue, independent-oracle; `manifest.ts:8067-8088`), including a substituted-certificate negative: a valid primitive proof that is not the named computation is refused.
- **Composition by property.** 300 generated small mixed problems with all six modules: engine count equals oracle count, every accepted deduction is oracle-consistent, registration order changes nothing (D061).
- **Determinism.** Two runs give identical traces on sandwich, killer and mixed cases under every policy.
- **Non-regression.** The geometry grep covers every new production file; classic golden traces unchanged; variant traces under `variants-expanded@1` unchanged (§9).

## 9. Policy identity and golden traces (D094)

Nothing here may change the trace of an existing identity.

| Change | Why no existing trace moves |
| --- | --- |
| `sandwich@1` in `productionRules()` | Modules are looked up by rule type; a problem without the rule assembles as before. |
| Three primitives in the registry | Only `supportSignature` changes, and nothing reads it as identity (§2); golden traces hold technique ids and effects. |
| Seven technique rows | They enter **new profiles** `variants-expanded@2` and `variants-conditional@2`. `variants-expanded@1` and `variants-conditional@1` keep exactly K01 and K02 and stay selectable. |
| `profileFor` returns the `@2` profiles for variant problems | The profile is part of the scheduling options and of the run identity, so a default run of a variant problem gets a new identity, not a changed one. Classic problems keep `classic-expanded@1`. |
| K01, K02 | Same ids, same profiles, in both profile versions. |
| Exact method | `original-dfs@2` as M2.6 leaves it; the new hook exists only for the new rule. |
| Scheduling model | `model-1` and `board-features@1` unchanged; the new rows use declared constants (`cost = tier + 1`), as K01 and K02 do. The `@2` policies stay disabled (D101). |

Golden traces: the classic fixtures stay byte-identical under every policy that has them. Before any M5 code is written, task E01 pins traces of existing variant problems under `variants-expanded@1`, because none is committed today (M2.6 compared them once against a temporary worktree). New traces under `variants-expanded@2` are recorded and reviewed once, at the end.

## 10. Performance budgets

All in accounted work units, so they do not depend on the machine. All are **declared, not measured**; task E11 measures them and a miss by more than a factor of two comes back to the user with options. Wall time is reported beside every figure with the power state (`Win32_Battery.BatteryStatus`).

| Item | Budget |
| --- | --- |
| Check of one `cage-combination@1` node | ≤ 1,200 units (126 subset tests plus 12 matchings of 81 edges) |
| Check of one `sandwich-distance@1` node | ≤ 150 units; `sandwich-segment@1` ≤ 20 |
| Sandwich rule maintenance, one line, one pass | ≤ `m²` units plus one per proof node (81 on a classic line) |
| A basic step on a board with 18 sandwich lines and no other variant rule | ≤ 15,000 units, twice the classic figure M2.6 reports |
| K03 and K04 discovery, per state | ≤ 1,500 units per live cage, no enumeration of a box |
| K05 and K06 discovery, per state | ≤ 64 containers × 80 cage sets × residual size, ≤ 100,000 units |
| K07, SW02 (tiers 4 and 3) | Exhaust or propose inside the 100,000-unit tier cap of `explain-fair@3` on at least 95 % of corpus states |
| SW01 (tier 2, strict exhaustion) | ≤ 50,000 units per line per state |
| Any step of the new families | ≤ 2,048 nodes and ≤ 1,000,000 bytes, half the step limits |
| Exact count of every generated sandwich, large-cage and mixed case | Conclusive within 1,000,000 exact units and `exactNodes`, equal to the oracle |

## 11. What the UI integration needs from the engine

This is the contract the M4 design and the later M5 UI work can rely on. It designs no screen.

- **Capability report.** A pure function exported beside `productionRules()`, `ruleSupport()`, lists for each registered rule type: its id and version; whether complete assignments are checked and whether the exact phase forward-checks it; whether rule maintenance exists; and the ids of the technique families that reason about it. The UI derives its "what the solver understands" display from this list and from nothing else.
- **Rule ids and versions the definition format must carry.** Each constraint keeps a stable `id`, a `type` written `name@version`, its `cells` in the order the rule gives meaning to, and flat scalar `parameters` (`exact.ts:93-120`). After M5 the types are: `all-different@1` (rows, columns, boxes, diagonals), `order@1` (one per thermometer link or inequality), `difference@1` (one per adjacent pair, `consecutive`, `ratio` or `neither`), `cage@1` (`total`), `arrow@1` (circle first), `sandwich@1` (line in order, `total`). A stored definition names the version it was written for; the engine assembles that version or rejects it, and never reinterprets it as a newer one.
- **Limits a definition must respect** before it reaches the engine: 256 rules, of which rules plus the profile's technique rows stay within 256 jobs; cages and arrows of at most 16 cells; a sandwich line that is a declared house; a sandwich total from 0 to `M`.
- **Unsupported rules.** Assembly fails as a whole with one `unsupported-rule` issue per constraint, naming its id and type; malformed instances fail with `invalid-scope` or `invalid-parameters`. No run starts, so no count, no Unique and no Perfect claim exists. The engine offers no option to drop a constraint and analyse the rest. If the UI ever wants a partial analysis, it must build a different problem itself and label every result as partial; such a result can never feed a full-puzzle claim.
- **Supported but not solved by logic.** A rule the engine understands and whose families find nothing ends in `stalled-within-profile` with the exclusion reasons of §7 in the technique coverage of the M2.6 result contract; the count still comes from the exact phase.
- **Identity.** Every result carries the profile id, the policy id and the exact method, so a stored trace can be replayed against the same identity.

## 12. Risks and open items

- **Unverified.** No code was run. The work-unit figures, the 30 live pairs, the 12 combinations and the node estimates are computed by hand. M2.6 was read on its branch and is not merged. The sibling M4 proposal was not read.
- **Exact count on sandwich puzzles with few givens.** A sandwich clue constrains far less than a cage. With bounds-level pruning a puzzle with almost no givens may not reach a count, in the engine or in the oracle that generates the corpus. The generator therefore thins givens only while the oracle still proves uniqueness; the fallback for the engine is distinct-digit combinations in the hook.
- **Proof size of the sandwich families.** A branch needs restricted domains, two to three nodes per cell that still holds a crust candidate. The estimate for a fresh line is about 220 nodes per crust target. If measured proofs exceed the budget, the fallback is to let `sandwich-segment@1` conclude the restricted domain of a line cell directly (sound for the same reason as §4.4), which is one more conclusion form to review.
- **Rule-root lemmas are a new pattern.** SD and SG are the first ordinary strategies that read a rule instance from the problem. The independent review of that task must check that a forged `rule` premise cannot exist (only `rule-instance@1` concludes one) and that a root of another type is refused.
- **K07 touches reviewed ALS code.** It must be additive; the C18/C19 fixtures and traces are the gate. It may also never fire on generated puzzles.
- **Job headroom.** `variants-expanded@2` has 42 technique rows and `variants-conditional@2` 47, so a problem may hold 214 and 209 constraints, against 221 and 216 today. A board with negative kropki (171 constraints), 18 sandwich lines and 40 cages has 229 and fails with `profile-job-limit`. No such board exists in the corpus; raising the limit is outside this proposal.
- **One unit per `prune` call.** The sandwich hook does roughly ten times the work of a cage hook for the same unit. If the measured units per millisecond on sandwich boards fall well below the 120 the M2.6 budget assumes, the options are a declared per-module weight (new modules only, so no existing accounting moves) or accepting that the time stop binds earlier on such boards.
- **Default profile.** Moving variant problems to `@2` by default is compatible with D094 only because the profile is identity. Any stored variant result from before M5 replays under `@1`.
- **Segment sums are not retained.** Once both crusts are placed, the segment is a cage in all but name. Publishing its sum as a fact (the way a Tridagon guardian clause is published) would let K04 and K07 use it. It needs fact deduplication and a facts-only bundle in the scheduler and is left out.
- **Weak links from distances.** Each SD clause is a weak link between a `lo` and a `hi` candidate that chains could use. Not connected to the implication index in this proposal.
- **Tiers** are explanation preference, not difficulty (D070), and provisional as K01's and K02's were.
- **Suite time.** New property tests lengthen a suite that already takes 17–40 minutes; the 300-problem composition test has no margin on battery (M2.5 verification).

## 13. Alternatives rejected

1. **A `sandwich` proposition and capability list.** Codec, transport, replay and fact-store work for a fact that is only read (§4.2).
2. **One line lemma that enumerates crust pairs, combinations and matchings inside the checker.** One node per removal and exact line consistency, but a large trusted checker and a proof that explains nothing; the case tree is what a person does.
3. **Sandwich maintenance with the full case split at tier −1.** Needs assumptions, which rule jobs may not use (`select.ts:363`), and costs the most on every pass. M2.5 excluded sandwich for this reason.
4. **Publishing every infeasible crust pair as a `relation`.** Up to 36 relations per line, static only.
5. **Raising K01's input box.** Hundreds of leaves for five cells, impossible for six.
6. **A `combination` proposition** (M2.5 §4.2). Lemma CC gives the same deductions and stores nothing.
7. **Adding rows to `variants-expanded@1`**, or changing `k01-profile@1` or `k02-profile@1`. Changes existing traces (D094).
8. **Dropping K01 from the `@2` profile** because K03 covers it. Kept for now: its table proof is fully explicit and its traces on small cages continue. Revisit after the E11 measurements.
9. **Sum-restricted sets proved by tables.** Works with existing rules but inherits the box bound; lemma CC is already needed for K03.
10. **Extending `corpus.json`.** Changes the hash `model-1` pins.

## 14. Provisional tasks

One reviewed commit per task on one branch, each followed by an independent review, as in M2.5 and M2.6. Starts after M2.6 is merged. Paths are relative to `web/`.

| Task | Deliverable | Acceptance |
| --- | --- | --- |
| E01 | Baseline pins: golden traces of 6 existing variant cases (two killer, thermometer, kropki, arrow, mixed) under `variants-expanded@1` and `explain-fair@1`, recorded before any other change. | Recorded from the merge base, committed, and the test passes on it. |
| E02 | Oracle and generators: sandwich in `oracle-variants.ts` and `generate-small.ts`; sandwich, large-cage and mixed-with-sandwich families in `bench/generate.ts`; a separate M5 corpus file with partitions and hashes. | Oracle equals brute force on 200 4×4 and 100 6×6 instances; at least 100 sandwich, 100 large-cage and 50 mixed cases, each unique by the oracle; `corpus.json` byte-identical. |
| E03 | `cage-combination@1`. | The CC fixtures of §8; a check stays within the §10 unit bound (asserted). |
| E04 | `sandwich@1` module without logic: normalize, validate, `checkComplete`, `prune`. | Module fixtures; engine count equals oracle on every E02 sandwich and mixed case; the prune property on 500 problems; the unsound-variant test fails as intended; exact counts within the §10 budget or the miss reported with measurements. |
| E05 | `sandwich-distance@1` and rule maintenance `rule-sandwich@1` with its grammar. | SD fixtures; per-elimination oracle test; totals 0 and `M` place the crust candidates by maintenance alone; replay from original clues. |
| E06 | `sandwich-segment@1`, SW01 and SW02 with grammars and fixtures. | SG fixtures; five evidence kinds per family; proofs within the node and byte budget on the corpus, or the fallback of §12 proposed with measurements. |
| E07 | K03 and K04. | The five-cell full-domain cage and an eight-cell cage get steps; K03's removals equal K01's on every in-profile corpus cage (differential test); five evidence kinds each. |
| E08 | K05 and K06. | Two-row and three-row containers; an over-profile grouping excluded with its reason; a two-innie residual narrowed by combination where bounds leave it; five evidence kinds each. |
| E09 | K07. | XZ and XY-Wing fixtures with a sum-restricted set; C18/C19 fixtures and traces unchanged; hit rate on the killer corpus reported, including zero. |
| E10 | Profiles `variants-expanded@2` and `variants-conditional@2`, catalogue rows, exclusion reasons, `ruleSupport()`, the conditional profile mapping. | Classic golden traces and the E01 traces byte-identical; composition property on 300 mixed problems; determinism under every policy; an unknown rule type yields `unsupported-rule` and no result claim (test). |
| E11 | Budget measurement and `docs/history/m5-engine-benchmark.md`. | Every row of §10 measured in work units, with wall time and power state; misses listed with options. |
| E12 | Documentation: `docs/solver/architecture.md`, `docs/solver/techniques/killer.md`, a new `docs/solver/techniques/sandwich.md`. | Describes only what E01–E11 verified. |
| E13 | Whole-suite gate and verification record; golden traces under `variants-expanded@2` reviewed once. | `npm test`, `npm run typecheck`, `npm run lint` run one at a time with zero failures other than documented earlier ones; merge only on the user's word. |

Order: E01 → E02 → E03 → E04 → E05 → E06 → E07 → E08 → E09 → E10 → E11 → E12 → E13. E03 and E04 are independent; E08 and E09 can be dropped without touching the others.

## 15. Decisions for the user

Each has a recommended default. Nothing below is decided.

| # | Question | Recommended | Alternatives |
| --- | --- | --- | --- |
| 1 | Which killer families enter M5 beyond the two the roadmap names (K03 large cages, K07 sum-restricted ALS)? | All three found missing: K04 cage locks, K05 multi-house innies/outies, K06 residual combinations. K04 and K06 cost little once lemma CC exists; K05 completes what M2.5 designed. | Roadmap minimum only (K03, K07); or K03, K04, K07 without the multi-house work. |
| 2 | How far must logic go on sandwich puzzles? | Rule maintenance plus SW01 and SW02, as in §4. | Module, exact count and maintenance only: every sandwich puzzle is counted, but most stall in logic and cannot be Perfect. Or the single line lemma of §13.2: stronger and smaller proofs, less readable and more trusted code. |
| 3 | Sandwich semantics offered to the product. | The standard rule only: crusts are the least and greatest digit, the clue is the sum strictly between, a clue of 0 is legal, a line may have no clue. | Also parameterised crusts (any two digits), which needs a second parameter and its own fixtures. |
| 4 | Tiers (explanation order, D055 and D070). | K03 1, K04 2, K05 3, K06 3, K07 4, SW01 2, SW02 3; sandwich maintenance at tier −1 with the other rules. | Any other order; SW01 at tier 1 if crust placement should come before subsets. |
| 5 | Default profile of a variant problem once M5 is in. | `variants-expanded@2`; `@1` stays selectable and its traces frozen. | Keep `@1` as the default until the UI ships, with `@2` opt-in. |
| 6 | When does this start, and under which name? | After M2.6 merges and before M4, engine only, as M2.5 ran ahead of M3 and M4; the roadmap row M5 is split into an engine stage and a UI stage. | After M4, as one M5; or interleaved with M3. |

## 16. Entries to apply on approval

No `D` number is assigned in this draft. The next free number is read from `docs/decisions.md` on `master` at merge time (the last entry today is D103).

- **Decision entry** (new `D<n>`): "Approve the M5 engine design: rule module `sandwich@1` (sum strictly between the least and greatest digit of a house line) with a trusted exact-phase forward check, assumption-free rule maintenance and the families SW01 and SW02; proof rules `cage-combination@1`, `sandwich-distance@1` and `sandwich-segment@1` and no new proposition; killer families K03 to K07 as chosen in §15.1; a sandwich evaluator in the independent variant oracle; new profiles `variants-expanded@2` and `variants-conditional@2`, with every existing profile, policy and trace unchanged (D094). Preserved: D049 as restated by D103, D052, D055, D056, D061, the 81/9 caps, D101's defaults. Provisional: the tiers, the profile bounds and the budgets of §10, which E11 measures." Alternatives rejected: §13.
- **Roadmap** row M5, replaced by two rows if §15.6 is accepted: "M5 engine | `sandwich@1` and the remaining killer families (large cages, cage locks, multi-house innies/outies, residual combinations, sum-restricted ALS), engine only. | Oracle differential and per-elimination tests for every module and family; lemma fixtures; mixed problems by property; budgets measured; existing traces unchanged. | This spec under D<n>." and "M5 UI | Round-trip, graphics and capability display for the M2.5 and M5 engine rules. | Unsupported rules never ignored in full-puzzle claims; trace replay. | Its own spec, after M4."
- **README index** line under the other proposals, linking this document as "Proposed, not approved: M5 engine, sandwich and the remaining killer families".
- **At implementation, not at approval:** `docs/solver/architecture.md`, `docs/solver/techniques/killer.md` and a new `docs/solver/techniques/sandwich.md` (task E12).
