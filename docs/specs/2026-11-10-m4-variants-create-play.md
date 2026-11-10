# M4 Variant creation and play — diagonal, killer cage, thermometer — proposal

Status: **proposed, not approved.** No decision number is assigned; see §16. Drafted 2026-11-10 from an inspection of `master` at `f07fc20`, as the design checkpoint the roadmap asks for in row M4. No code exists for it.

Related: [roadmap](../roadmap.md) rows M4 and M5, [product vision](../product-vision.md) (Create, Play; Q4, Q26, Q27), [M2.5 engine design](2026-09-17-engine-design.md) (D100), [M2.6 engine hardening](2026-09-22-m26-engine-hardening.md) (D103), [UX overhaul](../ux-overhaul-2026-09-16.md), [reference research](../history/references/reference-research.md), [decisions](../decisions.md) D010, D017, D018, D020, D021, D022, D026, D027, D032, D033, D038, D043, D100.

## 1. Objective and non-goals

A creator adds the two main diagonals, killer cages and thermometers to a classic 9×9 draft, in any combination (D032, D033), finishes it, and plays it. The rules are drawn, checked locally while playing, stored in a versioned definition, and survive storage, backups and game exports unchanged. What the application cannot do for such a puzzle is stated wherever a classic puzzle would get that service (D010).

Roadmap exit evidence, restated as this spec's gate: rule definitions round-trip (§4.4); graphics match the declared semantics (§7.5); support limitations are visible (§9).

Not in this milestone:

| Item | Where it belongs |
| --- | --- |
| Solving, counting or explaining variant puzzles in the Solve screen | M5 |
| Hints, Check against a solution, candidate assistance beyond §8 | M6 (D043) |
| Kropki dots and arrows (the engine has `difference@1` and `arrow@1`) | not in Q26; decision U1 |
| Sandwich, custom sizes, symbols, regions, classic-rule opt-outs | M5 and the geometry branch |
| Written or custom rules authored by the user | custom-rule branch; §4.2 keeps the door open |
| Import from SudokuPad, f-puzzles or other external formats | interoperability branch |
| Variant construction assistance | later branch (M3 + M5) |

## 2. Findings from the code

Read on `master` at `f07fc20`; paths are under `web/`. The selection outline was read from `feat/merged-selection-outline`.

| Finding | Where | Consequence |
| --- | --- | --- |
| The application knows only classic puzzles. A search for `cage`, `thermo` and `diagonal` in `src/domain`, `src/ui`, `src/app` and `src/storage` returns nothing. | `src/domain/model.ts:52-58` (`ClassicDefinition`, version 1, `givens` only) | Everything in §4 to §11 is new on the application side. |
| The whole library is one IndexedDB value, validated on every read and every write. | `src/storage/repository.ts:16-21`, `:40-54`, `:63` | The migration is a validator change. The database version (1) and its single store do not change. |
| `validateLibrary` accepts library format 1 or 2, emits 2, and requires every definition to be exactly `classic`/version 1/9×9. One record of any other shape rejects the whole library ("Invalid backup data."), and the start-up screen then offers only a retry or a session in memory. | `src/domain/backup.ts:157`, `:167`; `src/main.ts:17-43` | A new shape needs a new envelope version so an older build refuses it by name, and a rule for unknown content inside a known shape (§4.2). |
| Every path that creates a draft or a definition passes clue digits alone: Finish, "Edit a copy", and import, which in the interface always creates drafts through `createDraft` and drops the progress a game file carries. `importGame`, the only function that creates a finished puzzle with progress, has no caller in `src/`. | `src/domain/library.ts:34-53`, `:63`, `:77-83`, `:112`, `:175-215`; `src/ui/creator.ts:30-40`; `src/ui/library.ts:33-44`; `src/domain/puzzle-format.ts:10-18` | Each must carry constraints, `ParsedPuzzle` included. Import stays import-as-draft (§10). |
| History is per cell: an `Edit` is a label plus `CellChange[]`; the validator requires at least one cell change and replays both stacks. | `src/domain/model.ts:19-37`; `src/domain/backup.ts:110-145` | Constraint edits need their own representation in the same history (§6.5). |
| Create has a single tool. The reducer forces `value` in create mode, tool shortcuts are ignored outside play, and the keypad shows the title "Clues" where play shows the tool switch. | `src/domain/editor.ts:164`; `src/ui/puzzle-editor.ts:123`; `src/ui/keypad.ts:75-76` | Constraint tools are new interface in Create. |
| Conflicts are classic units only, and these callers depend on that one function: the board, Finish, the creator's Finish button, the clue summary of Create and Solve, import, the validator, completion, Check, the completed-digit marks, and the "Solved" badge of the library and of Solve's puzzle list. | `src/domain/classic.ts:8-33`, `:73-82`; `src/ui/board.ts:185-186`; `src/domain/library.ts:64`; `src/ui/creator.ts:208`; `src/ui/puzzle-editor.ts:179-194`; `src/domain/puzzle-format.ts:29`; `src/domain/backup.ts:169`; `src/ui/player.ts:46-49`, `:234-246`; `src/ui/library.ts:108-114`; `src/ui/solver.ts:584` | One rule-aware evaluator replaces the direct calls (§5). |
| Fill notes uses `candidatesFor` (row, column, box). The UX overhaul requires that it "must not use the solution or solving techniques". | `src/domain/classic.ts:51-55`; `src/domain/editor.ts:141-151`; `src/ui/keypad.ts:123` | §8 defines the variant equivalent with the same boundary. |
| "Mark correct digits" asks the worker for `count-classic` with the clue digits only. Solve loads clue digits only, from five entry points: the Play menu, the Create menu, the library row's Solve button, the `#/solve/…` route and Solve's own Import. All five end in `load` or `loadValues`. | `src/app/solution.ts:10-33`; `src/workers/solver.worker.ts:18`; `src/solver/classic-run.ts:182-198`; `src/ui/solver.ts:163-172`, `:335-354`; `src/ui/player.ts:316-319`; `src/ui/creator.ts:131-134`; `src/ui/library.ts:135-137`; `src/app/router.ts:26-32` | On a puzzle with rules both would silently answer for a different puzzle. They must be gated, not left to fall through, and for Solve the gate belongs in `load` and `loadValues`, where the entry points meet (§8, §9). |
| The engine's classic adapter refuses any shape but version 1 with exactly five fields, an unregistered rule type fails assembly with `unsupported-rule`, and `solveProblem` accepts any `EngineProblem`. | `src/solver/problem.ts:290-297`; `src/solver/rules/assemble.ts:149`; `src/solver/classic-run.ts:232` | The engine never drops a rule. The risk is only in the application passing clues without rules. |
| Rule instances and techniques share one cap: `constraints.length + techniques.length > 256` throws `profile-job-limit`. | `src/solver/techniques/registry.ts:205-206`; `src/solver/limits.ts:16-23` | A stored definition needs a budget, or M5 inherits puzzles the engine cannot assemble (§3.4). |
| Board layers: each cell is a `button` with `isolation: isolate`; the cell colour is its background; highlights are its `::before` at `z-index: -1`; the grid lines are one SVG at `z-index: 2`. On `feat/merged-selection-outline` the selection has a fill SVG below the cells and an outline SVG at `z-index: 3`, both in a `0 0 9 9` view box, from `selectionOutlinePath(cells, size, inset, radius)` with inset 0.06 and radius 0.12. | `src/ui/board.ts:132-150`; `src/styles.css:1594-1650`, `:1752-1793`; branch `src/ui/selection-outline.ts:14-16`, `:92-140` | Variant graphics are SVG layers in the same coordinate system; the cage outline can reuse the geometry function with a larger inset (§7). |
| Corner notes take slot `tl` first. | `src/ui/board.ts:47` | It is where a cage sum is printed (§7.2). |
| "Save image", the library thumbnail and the import preview draw clues only. "Copy puzzle" writes 81 characters. | `src/ui/game.ts:167-233`; `src/ui/library.ts:15-18`, `:104-120`; `src/ui/import-dialog.ts:53-69`; `src/ui/creator.ts:118-129`; `src/ui/player.ts:274-282` | Each either draws the rules or says that it leaves them out (§7.4, §10). |
| A game export is `sudoku-engine-game` version 1 with a clue string; the parser rejects every other version. | `src/domain/puzzle-format.ts:48`, `:145-163` | Version 2 of the export (§10). |
| The engine test tree has an evaluator that imports nothing from the engine (all-different, sum, order and difference; it has no cage kind), and a generated corpus with 150 killer, 100 thermometer and 100 mixed cases, whose thermometers are flat `order@1` pairs along orthogonal paths. | `tests/solver/oracle-variants.ts:14-28`, `:90`; `tests/solver/bench/corpus-schema.ts:38-45`; `tests/solver/bench/generate.ts:282-319` | Material for the semantic differential test (§4.4) through two small adapters; diagonal steps and `diagonal@1` need generated cases. |
| End-to-end tests run on Chromium only. Visual tests are geometric assertions plus screenshots written for review, not pixel baselines. | `playwright.config.ts:8`; `tests/e2e/visual.spec.ts` | §12 follows the same style; other browsers stay unverified (§13). |

## 3. Exact semantics

A stored rule is a product-level object (one thermometer, one cage). The engine names its modules by semantics, not by genre (engine design §3.4), so one stored rule maps to one or several engine instances. The mapping below is the contract; the three columns must agree, and §4.4 tests that they do.

### 3.1 The three rules

| Stored rule | Cells and parameters | Meaning | Engine instances |
| --- | --- | --- | --- |
| `diagonal@1` | `cells` is exactly the main diagonal `[0, 10, 20, …, 80]` or the anti-diagonal `[8, 16, 24, …, 72]`, in that order; `parameters: {}`. At most one entry per diagonal. | The nine cells hold nine different digits. | One `all-different@1` with id `diagonal:main` or `diagonal:anti` and the same cells: the instances `withDiagonals` builds (`src/solver/problem.ts:38-55`). With both present, the problem equals `withDiagonals(normalizeClassic(…))` key for key. |
| `cage@1` | `cells`: 2 to 9 distinct cells, ascending, orthogonally connected; `parameters: { total }`, an integer. | The digits in the cage are all different and add up to `total`. | One `cage@1` with the same cells and `{ total }`. The module sorts cells (`rules/cage.ts:67-69`), requires at least two cells and a positive total (`:71-87`), and accepts a complete assignment only when the digits are distinct and sum to the total (`:89-99`). |
| `thermometer@1` | `cells`: an ordered path, bulb first, 2 to 9 distinct cells, each step to one of the eight neighbours; `parameters: {}`. | The digits strictly increase from the bulb to the tip. | One `order@1` per step, cells `[path[k], path[k+1]]`, which holds when `value(cells[0]) < value(cells[1])` (`rules/order.ts:16-18`). The chain is equivalent to every pairwise order by transitivity, so no all-different instance is added. |

### 3.2 What follows from the engine, and what is added for drawing

| Point | Engine | Stored definition |
| --- | --- | --- |
| Repeated digits in a cage | Never allowed; repeat-digit cages are out of the engine's scope (engine design §3.4, §8). | Same. A cage that crosses boxes still forbids repeats. |
| Equal digits on a thermometer | Never allowed; `order@1` is strict. | Same. "Slow" thermometers are not offered. |
| Cage total range | Any positive integer up to the structural bound. | For `n` cells the total must lie in `n(n+1)/2 … n(19−n)/2`: 3–17, 6–24, 10–30, 15–35, 21–39, 28–42, 36–44 and 45 for 2 to 9 cells. Outside it no assignment exists. |
| Cage size | 2 to 16 cells (`limits.ts:27`). | 2 to 9. More than nine distinct digits do not exist. A single-cell cage is rejected, as in the engine; the creator enters a clue instead (decision U8). |
| Cage shape | Any set of cells. | Orthogonally connected, so that it has one outline and one place for its sum. |
| Cage overlap | Allowed; each cage is an independent instance. | Not allowed at Finish in the recommended default (decision U3). |
| Cage coverage | Not required. | Not required. Cages may cover any part of the grid; the creator sees how many cells they cover. |
| Thermometer step | Any two distinct cells (`rules/binary-relation.ts:54-70`). | Neighbouring cells, diagonals included, so the line is unambiguous. |
| Thermometer length | Unbounded. | 2 to 9. Ten strictly increasing digits do not exist. |
| Branching thermometer | Not a concept; orders are independent. | Stored as several thermometers that share the bulb (and possibly a first stretch). They are drawn merged. |
| Rules sharing cells | Free. | Thermometers may cross and share cells with each other, with cages and with diagonals. Two entries with the same rule and the same cells are a duplicate and block Finish. |
| Single diagonal | An ordinary instance. | Allowed; "diagonal Sudoku" is the puzzle with both (decision U5). |

### 3.3 Engine identifiers

Engine ids are a pure function of a rule's content, never of the stored id or of the list position: `diagonal:main`, `diagonal:anti`, `cage:<cells joined by ".">`, `thermo:<path joined by ".">:<step>`. Two definitions with the same rules then yield the same canonical problem key, whatever order the creator drew them in (`canonicalProblem` sorts by id, `src/solver/problem.ts:263-265`). The exact spelling is M5's to refine; the property is the requirement.

### 3.4 Budget

A finished definition holds at most 160 cages plus thermometer steps (a thermometer of `n` cells counts `n − 1`). With 27 houses and two diagonals that is at most 189 rule instances. The engine's cap of 256 counts rule instances plus techniques, and the largest profile a variant puzzle runs under, `variants-conditional@1`, registers 40 techniques: the 38 coverage rows plus K01 and K02 (`src/solver/techniques/registry.ts:169-178`, `src/solver/techniques/killer.ts:249`, `:481`). That uses 229 of 256 and leaves 27 for techniques M5 adds. The figure is provisional and V03 confirms it by assembling a definition at the limit.

## 4. Definition format, version 2

### 4.1 Shape

```ts
/** One rule as stored: the engine's ConstraintInstance envelope, with `type` named `rule`. */
interface StoredConstraint {
  id: string; // unique in the definition; opaque; engine CONSTRAINT_ID alphabet, at most 64 characters
  rule: string; // "<name>@<version>", engine VERSION_ID pattern, at most 64 characters
  cells: number[]; // 0…80, at most 81 entries; whether order matters is the rule's business
  parameters: Json; // a plain JSON object, at most 2 KB when serialized; the domain declares its own Json type
}
interface ClassicDefinition {
  kind: "classic"; // the classic base of D033: 9×9, digits 1–9, rows, columns and boxes
  version: 2;
  width: 9;
  height: 9;
  givens: Value[]; // 81
  constraints: StoredConstraint[]; // sorted by id; may be empty; at most 256 entries
}
```

`kind` names the base and `version` the shape of that base. A later geometry milestone adds a new `kind`; it does not stretch this one. In memory there is one shape: a version 1 definition is read as version 2 with `constraints: []`.

Known rules in M4 are `diagonal@1`, `cage@1` and `thermometer@1`, each described by one entry of a rule registry in `src/domain/rules/` (label, one-sentence rule text, shape checks, and the three evaluators of §5.2). The domain does not import the solver (`src/domain/invariants.ts:1-5`); the mapping of §3 lives in `src/app/`, which may import both.

### 4.2 Unknown and newer rules

An entry whose `rule` is not in the registry (an unknown name, or a known name with a higher version such as `cage@2`) is validated as an envelope only, stored and exported byte for byte, never interpreted and never dropped. A puzzle holding one is marked as having unsupported rules, with the consequences of §9.

The principle is: **the envelope version decides which shapes exist; inside a shape the rule list is open.** A build refuses an envelope newer than it knows, by name, and cannot write over it (the commit path re-validates the stored value first, `src/storage/repository.ts:40-54`). Inside a known envelope it keeps what it does not understand. This is also the route by which a later build adds kropki, arrows or a written rule without another migration.

### 4.3 Versions and migration

| Record | Today | After M4 | Reading older data |
| --- | --- | --- | --- |
| Library (`formatVersion`) | 2; 1 accepted | 3 | 1 and 2 accepted and normalized; 4 or more refused with "Unsupported data version." |
| Puzzle definition | version 1 | version 2 | Version 1 becomes version 2 with `constraints: []`. `id`, `name`, `createdAt` and `givens` are untouched. |
| Draft | `editor` with cells and history | `editor.constraints` and `Edit.constraints`, both omitted when empty (§6.5); two more tool values | Unchanged records stay valid byte for byte, by the existing rule that empty optional layers are omitted (`src/domain/model.ts:9-12`). |
| Play session | cells, history, timer | unchanged | — |
| Backup envelope | version 2; 1 accepted | 3 | 1 and 2 accepted. Both sides of a restore are normalized before they are compared (`src/domain/backup.ts:267-268`), so a version 2 backup of an existing puzzle is still recognized as the same record and skipped. |
| Game export | version 1 | version 1 when the puzzle has no constraints, version 2 otherwise | Version 1 accepted. A classic export stays byte-identical to today's. |
| IndexedDB | database version 1, store `library` | unchanged | — |

Finished definitions stay immutable (D021, D022): the migration changes the shape of the record, not its content, and the tests of §4.4 assert it. The first save after the upgrade writes format 3; an older build then refuses the library by name and leaves it intact (§13).

Validation depth differs by record, as it already does for clue conflicts: a draft's known rules are checked as envelopes only, so a draft with problems survives a reopen (D021); a finished definition must also pass every check of §5.1, the way it must have no clue conflict today (`src/domain/backup.ts:169`).

### 4.4 Round-trip tests

| Test | Assertion |
| --- | --- |
| Migration | Fixtures of real format 1 and format 2 libraries load as format 3 with identical ids, names, dates, clues, sessions and histories; loading the result again changes nothing. |
| Storage | A database seeded with a format 2 value opens; the first commit stores format 3; a format 4 value is refused and left untouched. |
| Backup | `parseBackup(exportBackup(x))` equals `x` for a library holding every rule, a draft with constraint edits in both history stacks, and an unknown rule. A version 2 backup restored over its own migrated library adds and copies nothing. |
| Game export | `parsePuzzles(gameExport(x))` returns the same clues, constraints, progress cells and elapsed time; importing the file creates a draft with those clues and constraints, and finishing that draft yields a definition deep-equal to the original; a classic export is byte-identical to the current golden output. |
| Unknown rule | An entry `kropki-dot@1` with arbitrary parameters comes back identical through storage, backup and game export, and its puzzle is marked unsupported. |
| Engine mapping | Every generated definition (property test, 200 cases) maps to a problem that `canonicalProblem` accepts and `assemble(productionRules())` assembles; both diagonals equal `withDiagonals`; permuting the stored list leaves the problem key unchanged; a definition at the §3.4 budget assembles; an unknown rule makes the mapping fail with `unsupported-rule`. |
| Semantic differential | On at least 300 complete grids from the killer, thermometer and mixed corpus cases and on mutated copies of them, the domain evaluator, the engine module's `checkComplete` and the independent `satisfied` of `oracle-variants.ts` return the same verdict for every rule. Two test adapters connect them: the corpus's `order@1` pairs are joined into `thermometer@1` paths, and a stored cage is given to the oracle as an all-different plus a sum. The corpus has no diagonal step and no `diagonal@1`, so the test adds generated thermometers with diagonal steps and both diagonals. |

## 5. Validation and conflicts

### 5.1 Finish

Finish stays the gate of D017 and D021: a draft may hold any of these problems and is saved with them; Finish is disabled while one remains, and each is listed in the creator with a link to the rule.

| Code | Blocks Finish when |
| --- | --- |
| `clue-conflict` | a digit repeats in a row, column or box (unchanged) |
| `rule-conflict` | the clues already break a rule (§5.2) |
| `cage-size` | a cage has fewer than 2 or more than 9 cells |
| `cage-shape` | a cage is not orthogonally connected |
| `cage-overlap` | two cages share a cell (decision U3) |
| `rule-shape` | a known rule's cells or parameters are not in the form §3.1 gives: a diagonal on other cells, cage cells repeated or out of order, a total that is not an integer, parameters other than those listed. The creator cannot produce these; they arrive only in files, and without this check such a definition would fail engine assembly in M5. |
| `cage-total-missing` | a cage has no total (decision U4); a draft stores such a cage with `parameters: {}` |
| `cage-total-range` | the total is outside the range of §3.2 for the cage's size |
| `thermo-length` | a thermometer has fewer than 2 or more than 9 cells |
| `thermo-shape` | a thermometer repeats a cell or takes a step that is not to a neighbour |
| `duplicate-rule` | two entries have the same rule and the same cells |
| `rule-budget` | cages plus thermometer steps exceed 160 |

Finish does not check solvability, uniqueness, or contradictions that need search, such as two thermometers running opposite ways over the same cells. That is unchanged from classic (D017: "not proof of solvability"). The "fewer than 17 clues" warning (`src/ui/creator.ts:188-194`) is a classic fact and is shown only when the draft has no rules. Unknown rules do not block Finish; the confirmation names them.

Coverage is information, not an error: the creator's summary reads, for example, "24 clues · 12 cages on 54 cells · 3 thermometers · both diagonals".

### 5.2 Conflicts during play

One principle for every rule, the one classic already follows: **a conflict is a rule broken by the digits already placed, judged without reasoning about the empty cells.**

| Rule | Conflict | Cells marked |
| --- | --- | --- |
| Row, column, box | the same digit twice | those cells (unchanged) |
| `diagonal@1` | the same digit twice on the diagonal | those cells |
| `cage@1` | the same digit twice in the cage | those cells |
| `cage@1` | the placed digits add up to more than the total, or the cage is full and the sum differs | every filled cell of the cage |
| `thermometer@1` | two placed digits where the one nearer the bulb is not smaller | those two cells |
| unknown rule | never | — |

Three functions per rule come from this one definition, and the registry holds nothing else:

- `conflicts(values)`: the cells above. Shown in Create always, in play when "Warn on conflicting digits" is on (D017, D026).
- `allows(values, cell, digit)`: placing the digit would not create a conflict. It drives the note warning ("Warn on conflicting notes") and Fill notes (§8). For classic units it equals today's `candidatesFor`.
- `satisfied(values)`: on a full grid. For these three rules it equals "no conflict", which a test asserts, so completion stays "full grid and no conflict" as in `isComplete` (`src/domain/classic.ts:27-33`).

Deliberately left out: a digit that is possible now but cannot be completed, such as a 3 at the bulb and a 4 two steps later, or a cage whose remainder no distinct digits reach. Those are deductions about empty cells; they belong to Check and hints in M6. Decision U6 offers the stronger alternative.

A broken rule also changes its own graphic (§7.3), so a sum conflict shows which cage is meant. A cage that has no total yet, which only a draft can hold, is checked for repeated digits alone.

## 6. Editing in the creator

The reference research records SudokuPad's selection and input conventions, and that its author pointed setters to external editors such as f-puzzles; it does not establish what authoring tools either offers today. The gestures below keep the convention the application already took from SudokuPad, select cells and then act. They were not checked against f-puzzles' editor (§14).

### 6.1 Tools

The creator's keypad header gets the tool switch that play already has, with three tools: **Clues**, **Cage**, **Thermo**. Below it a "Rules" group holds two switches, **Main diagonal** and **Anti-diagonal**. The first three tool shortcuts of Settings (defaults Z, X, C) select the three tools in that order in Create; no new setting is added. The tool is stored in the draft like the play tool is.

The tool decides what digits, drags, Enter and the erase keys mean; nothing else changes. In a rule tool the erase command (Delete by default, and the fixed 0 and Backspace) acts on the selected rule and never on clues. Three points follow from how keys reach the board today:

- Cells are buttons that hold focus, so Enter and Space on a cell fire its click, which deselects a lone selected cell (`src/ui/board.ts:91`, `:105-119`). In a rule tool the board handles Enter itself and suppresses that click; Space keeps its present behaviour.
- Configured shortcuts win over fixed keys (`src/ui/input.ts:59-65`), and the screen sees a command before the shared handler does (`src/ui/puzzle-editor.ts:98-99`). The deselect command (Escape by default, `src/domain/settings.ts:24`) therefore goes to the creator first: while a thermometer is being drawn it cancels the drawing, and only otherwise clears the selection. A user who has bound Enter, Home, End, Page Up or Page Down to a command keeps that command; the pointer gestures and side-panel buttons remain.
- The selected rule and a thermometer being drawn are view state, like the selection. Neither is stored, and a drawing enters the history only when it is finished. While a drawing lasts, arrows and digits add steps (§6.3) instead of moving the selection.

Rules are drawn in every tool. Outside a drawing, arrows, Tab, click, Ctrl+click, Shift+arrow and multi-select mode select cells in every tool. Undo and redo act on one history shared by all tools.

### 6.2 Cage

| Step | Mouse | Keyboard |
| --- | --- | --- |
| Choose cells | click, Ctrl+click, or drag across cells (drag selects only in this tool) | arrows with Shift, or multi-select mode |
| Create | "Create cage" in the side panel | Enter |
| Enter the sum | the "Sum" field in the side panel, focused on creation | type the number, Enter to confirm, Escape to leave it empty |
| Select an existing cage | click any of its cells: the whole cage is selected and its sum is shown | move onto one of its cells, Enter |
| Change the sum | edit the field | type a digit: the field takes focus with that digit |
| Change the cells | adjust the selection, "Update cage" | adjust the selection with the keys above, Enter |
| Delete | "Delete cage" | Delete |

Enter acts on what is selected: on one cell that belongs to a cage it selects that cage; on a selected cage whose cells were changed it updates the cage; on two or more connected cells with no cage selected it creates one.

The sum is a labelled numeric field, not keystrokes captured on the board. That keeps "0" usable for totals such as 10 and 20 (on the board 0 means erase, `src/ui/input.ts:77-82`), makes the sum one history entry, and is readable by assistive technology. While the field has focus the board ignores keys, as it does for every form field (`src/ui/input.ts:9-17`). The side panel shows the valid range for the cage's size ("3 cells: 6 to 24").

A selection that is not connected cannot become a cage; the button is disabled and says why. A cage drawn over another is accepted in the draft and listed as `cage-overlap`.

### 6.3 Thermometer

| Step | Mouse | Keyboard |
| --- | --- | --- |
| Draw | press on the bulb cell and drag through the cells; a cell joins when the pointer comes close to its centre, so diagonal moves do not catch the cells beside them; dragging back removes the last step; release to finish | Enter on the bulb cell starts drawing; arrows add an orthogonal step; a digit, from the digit row or the keypad, adds a step in the direction of its place on the numeric keypad (7, 9, 1 and 3 are the diagonals; 8, 4, 6 and 2 repeat the arrows; 5 does nothing); Home, Page Up, End and Page Down are the same four diagonals on the navigation keys; Backspace removes the last step; Enter finishes; the deselect command (Escape) cancels |
| Limits | the path stops growing at nine cells and never re-enters a cell | same |
| Select an existing one | click a cell on it; another click on a shared cell moves to the next thermometer through it | move onto it, Enter cycles |
| Reverse, delete | "Reverse" swaps bulb and tip; "Delete thermometer" | Delete |

A finished drag of one cell creates nothing. Outside a drawing, digits do nothing in this tool. Each finished thermometer, reversal or deletion is one history entry.

The numeric keypad cannot be told apart from the digit row here: with Num Lock off its keys still arrive as digits (`src/ui/input.ts:3-7`), which is why digits, and not only the navigation keys, carry the directions.

### 6.4 Diagonals and the rules list

Each diagonal switch adds or removes its `diagonal@1` entry as one history entry.

The side panel lists what the draft contains: the diagonals, each cage ("Cage, 3 cells A1 A2 B1, sum 15"), each thermometer ("Thermometer, 4 cells, bulb D4, tip D7"), and the open problems of §5.1. Choosing an entry selects that rule on the board. The list is also the non-visual description of the puzzle (§11). "Clear board" becomes "Clear clues" and "Remove all rules", each one history entry.

"Edit a copy" (D022) copies the constraints into the new draft, unknown rules included; an unknown rule can be removed there but not edited.

### 6.5 State and history

- `EditorState.constraints?: StoredConstraint[]`, create mode only, sorted by id, omitted when empty. Ids are allocated by the view (as record ids are) and carry no order, so undoing a removal restores the exact previous list.
- Three reducer actions: set (add or replace by id), remove, clear.
- `Edit` gains `constraints?: { id, before?, after? }[]`, omitted when empty, and the label `rule`. An edit holds cell changes, constraint changes, or both; at least one. Undo and redo apply both kinds. The validator replays constraint changes against the list exactly as it replays cell changes (`src/domain/backup.ts:133-145`).
- Histories stay persisted (D020, D027) and untrimmed (D038).
- `EditorContext` gains `constraints`: the draft's own in Create, the definition's in play.

## 7. Rendering

### 7.1 Layers

Bottom to top. All new SVG layers use the `0 0 9 9` view box of the selection overlays, are `aria-hidden` and take no pointer events.

| Layer | Content |
| --- | --- |
| Selection fill (outline branch) | unchanged |
| Cells | cell colour, highlights, digits, notes — unchanged |
| **Rules under** (new) | diagonals and thermometers |
| Grid lines | unchanged |
| **Rules over** (new) | cage outlines |
| Selection outline (outline branch) | unchanged, kept above the cages |

Thermometers and diagonals must read as lying under the digits, yet the cells are opaque where coloured and each is its own stacking context, so nothing can be slotted between a cell's colour and its digit. The under layer is therefore painted above the cells with `mix-blend-mode: multiply` in light mode and `screen` in dark mode. A grey band multiplied over a light cell darkens the cell and barely changes dark ink, so digits and notes read as lying on top; cell colours and their patterns stay visible through it. It is an approximation, not the pixels a band beneath the digits would give: ink that is not black (`--entry`, `--note` and the danger colour of a conflict; `src/styles.css:26-27`, `:93-94`, `:1719-1720`) shifts a little where a band crosses it. V05 judges the result on screenshots. The fallback, if the visual task finds artefacts, is to move cell colours into their own layer below the rules; it touches every existing coloured state and is not the first choice (§13).

### 7.2 Geometry

| Element | Geometry | Style |
| --- | --- | --- |
| Diagonal | a line corner to corner | thin, neutral |
| Thermometer | a polyline through the cell centres in path order; a circle on `cells[0]` only | round caps and joins; body about a quarter of a cell wide, bulb about three quarters; neutral grey |
| Cage outline | `selectionOutlinePath(new Set(cells), 9, CAGE_INSET, 0)`: the selection's own geometry, further in and with square corners | dashed, about 1.2 px, ink colour |
| Cage sum | a text element inside the cage's first cell in reading order, top-left, with the surface colour behind it | small digits, ink colour |

`CAGE_INSET` is provisional at 0.13 of a cell against the selection's 0.06. The constraint is a clear gap of at least one pixel between the two strokes at the smallest board the layout produces; V05 measures it. When a whole cage is selected, the selection outline runs just outside the cage's dashes.

A draft may hold overlapping cages (§6.2). They are drawn as they are: each outline at the same inset, both in the problem style of §7.3, and where two cages share a first cell the second sum is printed below the first. Nothing more is designed for a state that Finish refuses under the default of U3.

The sum is HTML inside the cell, not SVG text, so it scales with the digits and belongs to the cell's accessible name. In that cell the corner notes skip slot `tl` and use the remaining eight; the full nine-digit layout shifts the same way. V05 fixes the exact rule against screenshots.

### 7.3 Themes, palettes and states

- New tokens `--rule-ink` and `--rule-line`, derived from the theme hue like the grid tokens (`src/styles.css:24-29`, `:91-96`), with light, dark and high-contrast values. High contrast widens the strokes as it does the grid.
- **No rule is identified by colour.** A cage is a dashed outline with a number, a thermometer a bulb and a line, a diagonal a thin line. The colour-blind palette only remaps the six cell colours (`src/styles.css:121-136`) and needs no variant of its own; the six cell colours remain entirely the player's.
- A rule in conflict (play, setting on) or with a problem (Create) takes the danger colour and a second cue that is not colour: the cage outline becomes solid and its sum gets the wavy underline conflicting digits already use (`src/styles.css:1719-1724`); a thermometer or diagonal gets a danger-coloured edge.
- A rule selected in the creator is shown by the ordinary selection of its cells.

### 7.4 Other surfaces

"Save image" draws the rules in the same order (colours, diagonals, thermometers, digits, grid, cages). The import preview uses the board and so draws them. The library thumbnail stays a clue map; the row gains rule chips (§9).

### 7.5 Evidence that graphics match semantics

The geometry is pure functions of the stored cells, tested without a browser: the bulb is centred on `cells[0]`; the polyline visits the path in order; the cage path encloses exactly the cage's cells (an L shape, a ring with a hole, a nine-cell cage); the sum sits in the smallest cell index. In the browser, each drawn rule carries its constraint id, and a test checks that the bulb's box lies inside the bulb cell and the sum inside the first cell. Screenshots of one fixture with all three rules, in light, dark and high contrast, with both palettes and with patterns, are written for one review by the user.

## 8. Play

| Behaviour | Classic today | Variant puzzle in M4 |
| --- | --- | --- |
| Rules on the board | — | drawn, not editable |
| Conflict highlighting | row, column, box, when the setting is on (D026) | every known rule by §5.2, same setting. Its description becomes "Mark digits that break a rule of the puzzle". |
| Note warnings | notes ruled out by a placed digit in the same unit | notes that `allows` rejects |
| Fill notes | candidates from row, column and box | candidates that `allows` accepts: also no digit already in the cage or on the diagonal, none that exceeds the cage's remainder or completes it wrongly, none out of order with a digit already on the thermometer. Nothing is derived from empty cells. On a classic puzzle the result is identical to today's (regression test). The button text becomes "Fill corner notes from the puzzle's rules". |
| Check puzzle, completed digits, "grid is full but something is not right" | classic conflicts | conflicts of every known rule |
| Solved | full grid, no conflict | full grid, no conflict of any known rule; the message reads "Every rule is satisfied." With an unsupported rule the puzzle is never reported solved (§9). |
| Mark correct digits | the unique solution from the classic exact count | **not available.** No marks are drawn and the game settings say why. The classic count is never used for a puzzle with rules: it would count a different puzzle. |
| Library and Solve-list status | "Solved" for a full grid without classic conflicts | "Solved" only by the rule-aware completion above |
| Solve | loads the clues, from five entry points (§2) | refused inside Solve itself, where the entry points meet: a puzzle, a draft or an imported game file that has rules is not loaded, and Solve says why. The Play, Create and library entries are disabled with the same reason, and Solve's own puzzle list marks such puzzles as not yet solvable. |
| Copy puzzle | 81 characters | becomes "Copy clues", and the confirmation says the rules are not part of that text |
| Export game, Edit a copy, Save image | — | carry the rules |

Decision U2 covers bringing the engine's count forward for "Mark correct digits".

## 9. Capability display

The four capabilities are those the reference research recommended keeping apart.

| Rule | Drawn | Checked while playing | Solutions counted in the app | Steps explained |
| --- | --- | --- | --- | --- |
| Rows, columns, boxes | yes | yes | yes | yes |
| `diagonal@1`, `cage@1`, `thermometer@1` | yes | yes | no, until M5 (the engine can; the application is not connected to it) | no, until M5 |
| Any other rule | no; listed by name | no | no | no |

| Place | What is shown |
| --- | --- |
| Library row | A chip per rule kind ("Diagonals", "Killer", "Thermometers"), and "Unsupported rule" when one is present. |
| Play top bar | A "Rules" chip that opens the rule sentences of the puzzle and one line: "Checked while you play. Not yet available in Solve." Game screens stay free of standing explanations (UX overhaul); the full text lives in a new Help section. |
| Play with an unsupported rule | A persistent warning chip: "1 rule is not drawn or checked: kropki-dot@1." A full, conflict-free grid reads "Grid complete. The rules this version checks are satisfied; 1 rule is not checked." The timer stops; the library shows "Filled, unchecked", not "Solved". |
| Finish confirmation | "This puzzle uses extra rules. They are drawn and checked while you play. Solution count and step-by-step solving are not available for them yet." |
| Solve, Mark correct digits | Unavailable with a reason, as in §8. |

The application never shows a solution count, "unique", "verified" or correctness marks for a puzzle with rules in M4, and never "Solved" for a puzzle with an unsupported rule (D010; roadmap quality contract).

## 10. Import and export

- **Game export.** Version 2 adds `constraints`, the stored list as it is. Import accepts versions 1 and 2. The preview draws the rules and its status line names them ("0 clues · 12 cages · 2 thermometers", "1 unsupported rule"). Import stays what it is today, import as a new draft (`src/ui/creator.ts:30-40`): the draft receives the clues and the constraints, any problem of §5.1 is listed there, and the progress in the file is not restored, as now. `importGame` (`src/domain/library.ts:175-215`), which would create a finished puzzle with its progress, has no caller; V02 gives it the same constraints so that it cannot become a clue-only path later. Restoring progress on import is not part of M4.
- **Text formats** (81 characters, grids, `.sdk`, `.ss`, `.sdm`) stay classic. They cannot carry rules and nothing pretends they do.
- **Backups.** Version 3, per §4.3.
- **External editors.** Not in M4. The envelope (`rule`, `cells`, `parameters`) is close to what a converter would need, but no external format was inspected for this draft.

## 11. Accessibility

- Each cell's accessible name gains its rules after the existing parts: "A1, empty, cage sum 15, thermometer bulb, main diagonal"; "D5, 4, thermometer step 2 of 4". Conflict wording is unchanged.
- The rules list (Create side panel, play "Rules" chip) describes every rule in text with cell names, so the puzzle can be understood without the graphics.
- Every gesture has a keyboard path (§6). The tool switch is the existing segmented control; the sum is a labelled field; the diagonal controls are switches. Creation, deletion and refusals are announced through the existing status toast.
- No information depends on colour (§7.3). High contrast, bold digits and text scale apply to the new elements.
- Dragging uses pointer events; the board disables touch scrolling only while a rule tool is active.

## 12. Tasks (provisional)

One reviewed commit per task on `feat/m4-variants`. Each acceptance runs in isolation; the whole suite runs once, in V09.

| Task | Deliverable | Acceptance |
| --- | --- | --- |
| V01 | Rule registry and evaluators in `src/domain/rules/`: shape checks, `conflicts`, `allows`, `satisfied` for the three rules and for classic units. | Table-driven unit tests per rule (positive, negative, boundary, every code of §5.1). `satisfied` equals "no conflict" on full grids. For classic-only input, conflicts and candidates equal `classic.ts` on 500 seeded grids. The semantic differential of §4.4 passes. |
| V02 | Definition version 2, library format 3, backup version 3, game export version 2; migration in the validator; Finish, "Edit a copy", import as draft (`ParsedPuzzle`, `createDraft`) and `importGame` carry constraints. | The migration, storage, backup, game export and unknown-rule tests of §4.4. Existing unit and storage tests pass unchanged except where they pin the version number. |
| V03 | Mapping from a stored definition to an `EngineProblem` in `src/app/`. Not connected to any screen. | The engine mapping tests of §4.4, including the budget case. |
| V04 | Editor state and history for constraints: reducer actions, `Edit.constraints`, undo and redo, validator replay. | Property test: over random sequences of clue and rule edits, undoing everything returns the initial state and redoing everything the final one, deep-equal. Histories survive a backup round trip. Drafts without rules are byte-identical after validation. |
| V05 | Rendering: the two layers, geometry functions, tokens, the sum and corner-note rule, "Save image". | The geometry unit tests and browser checks of §7.5. The gap between selection outline and cage outline is at least 1 px at the smallest and largest layouts of `visual.spec.ts`. A saved image of the fixture contains the rules (pixel probes at a bulb, a dash and a diagonal). Screenshots written for review. Existing visual assertions unchanged for classic puzzles. |
| V06 | Creator: tools, cage and thermometer gestures, diagonal switches, rules list, problems, Finish checks. | Playwright: each rule created with the mouse only and with the keyboard only; sum 20 entered; reverse, reshape, delete; Enter on a lone selected cell in a rule tool does not deselect it; Escape cancels a drawing before it clears the selection; undo and redo across tools; an overlapping cage and an out-of-range sum each disable Finish with their reason; a draft with problems survives a reload; "Edit a copy" of a variant puzzle shows the same rules. |
| V07 | Play: context, conflicts, note warnings, Fill notes, completion, Check, the gates on Mark correct digits and Solve. | Unit tests for the play reducer with rules. Playwright: a killer and thermometer fixture filled with its solution reports solved; a wrong digit is flagged only with the setting on, and the broken rule changes its graphic; Fill notes on a classic puzzle is identical to today and on the fixture excludes the digits §8 lists; no correctness marks appear and the reason is shown; Solve refuses the puzzle from the Play menu, the library row, the route and an imported game file; the library badge stays "In progress" for a full grid that breaks a cage. Existing play specs pass unchanged. |
| V08 | Capability display, import preview, Help, library chips, copy wording. | Playwright: chips in the library; the Rules chip text; a game file with `kropki-dot@1` imports as a draft, finishes with the confirmation naming the rule, plays with the warning, never reports solved, and exports the entry unchanged; a classic game export matches the golden file. |
| V09 | Documents (`docs/README.md`, roadmap status, `docs/history/m4-verification.md`, the UX overhaul's data row) and the whole-suite gate. | `npm test`, `npm run typecheck`, `npm run lint`, one at a time; zero failures except documented pre-existing ones. |

Order: V01 → V02 → V03 and V04 (different files) → V05 → V06 → V07 → V08 → V09.

## 13. Risks and open items

- **The blended under layer** is verified nowhere yet and the suite runs Chromium only. If blending misbehaves, the fallback (cell colours in their own layer) changes existing coloured states and needs its own review. Firefox and Safari stay unverified either way.
- **The selection outline branch is not on `master`.** §7 reuses its geometry function and stacks against its layers. If it merges with changes, V05 adapts; if it does not merge, V05 carries the geometry function itself.
- **Older builds.** After the first save the library is format 3. A pre-M4 build refuses it and offers a retry or an in-memory session; the data stays intact. There is no downgrade path, and a format 2 backup can only be made before upgrading.
- **Boundary with M5.** V03 defines the mapping to the engine because it is the meaning of the stored rules, but M5 consumes it, and an M5 proposal is being drafted in parallel. If the two differ, the tables of §3 are the part to reconcile; the mapping code is small.
- **M2.6 is being merged** while this is written. Nothing here depends on its internals; decision U2 would.
- **The budget of §3.4** rests on the largest variant profile holding 40 techniques, counted in the registry and not run. V03's test at the limit is the check; the budget shrinks by one for every technique M5 adds beyond the 27 spare.
- **Gestures are designed, not tried.** The cage flow (select, Enter, sum, Enter) and the direction keys for thermometers are the two most likely to change after the user's first session with them. Both are confined to V06.
- **The corner-note rule in the sum cell** is a visual judgement; V05 settles it against screenshots.
- **Unknown rules from untrusted files.** The envelope bounds (256 entries, 64-character names, 2 KB of parameters each) keep a hostile backup small. They are provisional.
- **Stricter checking** (§5.2's left-out cases) will be asked for. It is a hint feature, and M6 is where disclosure levels are designed.
- **Drag selection** exists only in the cage tool in this design. SudokuPad has it everywhere; extending it to Clues and to play is a separate, small decision and is not made here.

## 14. What was verified and what is assumed

Verified by reading the code named in §2 and §3: every file-and-line statement there; the engine semantics of `cage@1`, `order@1`, `arrow@1`, `difference@1` and `withDiagonals`; the 256 job cap; the validator's behaviour on unknown shapes; the selection outline's geometry and layers on its branch; that the corpus thermometers are `order@1` pairs in path order; that the engine's identifier cap is 16,384 characters per identifier (`src/solver/proof/primitives.ts:102-109`), which the ids of §3.3 are far below.

Reviewed: a subagent that had not seen this draft's reasoning checked the citations, the semantics against the engine modules, the cited decisions and the internal consistency. Its findings are applied in this text: the import path (§2, §10), the entry points into Solve and the status badges (§2, §8), the `rule-shape` check (§5.1), the key handling of §6.1 and §6.3, overlapping cages in drafts (§7.2), the blend description (§7.1) and the test adapters (§4.4). It did not check external tools, browser rendering, or the outline function's handling of holes.

Not run: no test, type check, lint or probe was executed for this draft, by instruction, because another session was running the suite. Every number in §3.4 and §7.2 is therefore a design value, not a measurement.

Assumed, not verified:

- How SudokuPad and f-puzzles draw and edit these rules today. The reference research (2026-09-12) is the only source used, and it did not inventory f-puzzles' editor.
- That `mix-blend-mode` composes as described over isolated cells in every target browser.
- That `selectionOutlinePath` draws a cage with a hole, or two parts touching at a corner, as intended; its loop walk was read, not exercised with such shapes.
- That a puzzle with rules never needs more than the 40 techniques of `variants-conditional@1`; the profiles were counted in the registry, and no assembly was run.

## 15. Decisions for the user

Each has a recommended default, which the rest of this document assumes. None is taken.

| # | Question | Recommended default | Alternatives and cost |
| --- | --- | --- | --- |
| U1 | Add kropki dots and arrows to M4, since the engine already has both? | **No.** Q26 (D032) names diagonal, killer and thermometer; keep it. §4.2 makes adding them later a new registry entry with no migration. | *Arrows now:* one more rule of the thermometer kind (a circle and a path, drag to draw), sum semantics as `arrow@1` (a one-cell circle and at least two arm cells; arm digits may repeat). Roughly one sixth more work across V01, V05, V06 and V07. *Kropki now:* a new kind of anchor (the edge between two cells) for editing and drawing, two dot colours that need a non-colour cue, and the negative rule ("all dots are given"), which alone adds up to 144 engine instances and does not fit the budget of §3.4 together with cages and thermometers. Roughly one third more work, plus a budget redesign. Either one amends Q26. |
| U2 | Should "Mark correct digits" work on variant puzzles before M5, using the engine's exact count for variants (it exists since M2.5)? | **No; wait for M5.** M4 stays free of engine calls for variants and of any uniqueness claim. | *Yes:* one worker request that counts a mapped problem, and the first "unique" claim on a variant puzzle. It pulls part of M5's integration and its budgets into M4 and depends on M2.6's count. |
| U3 | May cages overlap? | **No.** One cell, one cage: one outline and one sum per cell. | *Yes:* the engine accepts it. The draft-only drawing of §7.2 would have to become a designed one: a second inset for nested outlines and a placement rule for two sums in one corner. |
| U4 | Must every cage have a sum? | **Yes**, matching `cage@1`. | *No:* a cage without a sum is a no-repeat region and maps to an `all-different@1` instance the engine already supports. Small, but it is a fourth rule to draw, check and explain to the player. |
| U5 | Is a single diagonal allowed, or only both together? | **Either diagonal on its own**, with two switches. | *Both only:* one switch; puzzles with one diagonal cannot be made. |
| U6 | How far do conflict marks and Fill notes reason? | **Placed digits only** (§5.2), the same boundary classic has and the UX overhaul set for Fill notes. | *Per-rule consistency:* also reject digits that no completion of that one cage or thermometer allows (a 1 in the middle of a thermometer, a digit no cage combination uses). More helpful, but it is the first step of solving done for the player, ahead of M6. |
| U7 | Are thermometers free to step diagonally, cross, and share a bulb? | **Yes** to all three, as in published puzzles. | *Orthogonal and separate only:* simpler drawing and gestures; many published thermometer puzzles could not be entered. |
| U8 | Are single-cell cages allowed? | **No**; a clue says the same and the engine requires two cells. | *Yes:* stored as a cage and mapped to a clue for the engine. Needs a rule for a cage and a clue in the same cell. |

## 16. Entries to apply on approval

No `D` number is assigned in this draft. The next free number is read from `docs/decisions.md` on `master` at merge time.

- **Decision entry** (new `D<n>`): "Approve the M4 design for variant creation and play. Scope: diagonal, killer cage and thermometer on the classic 9×9 base (D032, D033), with the answers to U1–U8. Rules are stored as a list of versioned constraints in definition version 2 (library format 3, backup version 3, game export version 2); version 1 data migrates on read; rules a build does not know are kept and shown as unsupported, never dropped. Semantics equal the engine modules of D100 and are pinned by a three-way differential test. Conflicts and Fill notes use placed digits only. Before M5 the application draws and checks these rules and makes no claim about solution count, uniqueness or correctness marks for puzzles that have them. Implementation as `feat/m4-variants`, one reviewed commit per task (§12)." Source: this proposal. It settles the open details of D010 (capability indicators), D018 (schema and versioning for the new shape), D032 (diagonal selection, cage rules and coverage, thermometer shape and overlap) and D033 (combination validation).
- **Roadmap row M4**, design checkpoint cell: "[Approved design](specs/2026-11-10-m4-variants-create-play.md) under D<n>; one reviewed commit per task (V01–V09)." The deliverable and exit evidence cells stay as they are.
- **README index** line under the proposed and approved specifications, linking this document.
- **UX overhaul**, data row: a note that M4 moves the library to format 3 and backups to version 3.
- **Product vision**: no change, unless U1 is answered yes; then Q26's list is amended in the same commit.
