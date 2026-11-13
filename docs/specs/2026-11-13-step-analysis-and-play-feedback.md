# Step analysis and play feedback: lessons from chess.com — proposal

Status: **proposed, not approved.** Drafted 2026-11-13 from two user requests of the same day: "learn from chess.com's UI, its design is very well made and its UX is perfect; find what we can adopt in the Sudoku engine", then "adapt the move analysis panel, where it explains what you should have played on that move, to Sudoku, also for the Solver". Covers the five items the user picked from the first survey plus the analysis panel.

Decided so far: **§7.1, on 2026-11-13: D043 is to be changed for classic puzzles only** (the entry is applied at merge, §9), so hints during play (§4.4, task D1) are in scope for classic puzzles and stay in M6 for variants. The other questions of §7 are open, and the proposal as a whole is not approved.

Related: [D043](../decisions.md) (gameplay hints follow variant solving), [D105](../decisions.md) and the [technique selection proposal](2026-10-22-technique-selection-and-solve-views.md) (one Solve view), [D106](../decisions.md) and the [training puzzles spec](2026-11-10-training-puzzles.md), [roadmap](../roadmap.md) (M6 gameplay hints), [UX overhaul](../ux-overhaul-2026-09-16.md).

## 1. Objective

Adopt the interaction structure of chess.com, not its look, where it fits a Sudoku app built around a checked deduction engine:

1. **A step card**: one panel that says, for one moment of a puzzle, what happened, what the engine found there and why, revealed in levels. Used in the Solver, in Train, in a review after a game and, on classic puzzles, for hints (§7.1).
2. **Result feedback on the board and a fixed primary action**: the outcome marked on the cell, one primary button in a fixed place whose label and colour carry the outcome.
3. **Graduated hints during play**: where first, then what, then the answer.
4. **Assists chosen per game**: a mode picked when a game starts, not only global settings.
5. **Review after a game**: the player's own solve replayed against the engine, with key moments.
6. **Play in one click**: a built-in puzzle set, so a new user is never sent to an empty library.

The visual identity (chess.com's board colours, characters, icons, sounds) is not adopted. Ads, sign-up pressure and ratings are out of scope.

## 2. What was observed on chess.com

Observed 2026-11-13 in the in-app browser, as a guest, at 1366×800: home, Play hub, Play Bots (setup, a game with Move Feedback and the evaluation bar on, a takeback, two hint levels), rated Puzzles (a wrong and a right answer), Puzzle Rush (intro only, play needs an account), Analysis (a pasted game), Daily Puzzle and the board settings dialog.

**Not observed:** Game Review needs an account. Its description here (accuracy summary, evaluation graph, key moments, "retry" a mistake, coach text per move) is from prior knowledge of the product, not from this session. The per-move card below was observed during a bot game, where Move Feedback shows the same classification inline.

| Pattern | Where seen | Why it works |
| --- | --- | --- |
| **Board plus one side panel on every screen.** Even the Play menu keeps the board on the left; setup, the game and the result replace each other inside the same panel. The panel has a header, a scrolling body and a fixed footer for the main actions. | Play hub, Play Bots, Puzzles, Analysis | The board never leaves the screen; the eye only learns one place for actions. |
| **Per-move card.** After a bad move: a badge on the moved piece (`??`), its from and to squares tinted red, and a panel card: "Ba6 is a blunder −3.65" and below it "Nc3 is best" with the engine line. After a book move: a book badge and "e4 is a book move". | Play Bots with Move Feedback on | What you did and what was better sit together, both on the board and in words, at the moment it matters. |
| **Hints in levels.** First press: the piece to move is highlighted. Second press: an arrow shows the whole move. | Play Bots, Hint button | The player can stop at the level that unblocks them; the first level teaches, the last one only gives the answer. |
| **Outcome on the board, primary action in a fixed place.** Wrong: a ✗ badge on the piece, red squares, "Incorrect"; the footer becomes Retry (red, primary), Solution, Analysis, Next. Right: a ✓ badge and "Solved"; the primary button becomes a green Next in the same place. | Rated Puzzles | The result is read without reading; the next action is always under the same finger. |
| **Assists picked before the game.** Toggles for Evaluation Bar, Threat Arrows, Suggestion Arrows, Move Feedback and Engine sit in the game setup, next to the time control. The Daily Puzzle has a "Hard Mode" that can only be turned on before the first move. | Play Bots setup, Daily Puzzle settings | Help is a property of this game, decided up front, which gives the result its weight. |
| **Play without setup.** A guest plays a bot or a puzzle immediately; the first puzzle is a one-move mate with a coach line explaining the goal. | Home, Play Bots, Puzzles | The first minute is playing, not configuring. |
| **One-time intro per mode.** A card with an icon, one sentence and three bullets ("Miss three puzzles and your Rush is over", "Puzzles start easy and get harder"), shown once. | Bots, Puzzles, Rush, Analysis, Daily | Rules are learned in five seconds and never repeated. |
| **Review navigation.** Large first / previous / next / last buttons fixed at the bottom of the panel; engine lines at the top; the move list between them. | Analysis | Stepping through is the main action, so it is the biggest control. |

## 3. Findings in the code (2026-11-13, `master` at `e06a6d6`)

| Finding | Where | Consequence |
| --- | --- | --- |
| Every screen already uses board plus side column; the Solver step box shows the technique name and its effects only ("Naked Single · G8 = 8; removes 8 from I8"). | `web/src/ui/solver.ts`, `web/src/ui/solver-copy.ts` | The layout principle is in place; the step text has no "why". |
| A step event carries `technique`, `name`, `effects`, `values`, candidates before the step, `cells`, `workUnits`, `budgetLimited` and `setLimited`, but **not the pattern**: `patternCells` flattens it to a cell list. | `web/src/solver/classic-run.ts:61-84`, `:362`, `:660` | A sentence that names the house, the digits or the pivot needs the pattern passed through (§5.1). |
| Patterns are structured and validated field by field: singles carry `cell`, `symbol`, `house` or `cover`; intersections `cover`, `group`, `symbol`, `cells`; subsets `cells`, `symbols`, `house`/`houses`, `form`, `complement`; wings `pivot`, `wings`, `x`, `y`, `z`, and W-Wing `endpoints`, `bridge`, `cover`, `bridgeSymbol`, `eliminationSymbol`. | `web/src/solver/techniques/grammar.ts:205-370`, `intersections.ts:75`, `pattern-contracts.ts:18-25`, `:366-367` | Templates can be written per family from data the checker already guarantees. |
| Train builds its result card in the side panel (`train.ts:160-172`) and fills it after the answer (`:478-496`): "Not this time", "E5 = 1 is not the solution's digit", the intended placements, "Found with XY-Wing" and the effects, then Next and Back to Train inside the card. A correct answer is already drawn on the board as a placement with a `correct` mark (`:498-512`); **a wrong digit is not drawn**, and Next moves with the card's length. | `web/src/ui/train.ts`; seen in the running app | Train is the closest screen to chess.com's puzzle flow; it lacks the mark of a wrong digit, the "why" and the fixed footer. |
| Play announces completion with a "Solved" section at the top of the side column, with a dismiss button and "Back to library". "Check puzzle" is a menu item that reports conflicts or the number of empty cells in a toast. | `web/src/ui/player.ts:126-149`, `:234-254` | No summary, no review, no next puzzle. |
| Assists are global settings: `showConflicts`, `showNoteConflicts`, `markCorrectDigits`, `checkOnFinish`. | `web/src/domain/model.ts:118-140`, `web/src/domain/settings.ts:62` | A per-game mode needs a field on the game, with the settings as defaults. |
| Play history is an **undo stack**, not a log: undo pops the edit from `past`, a new edit clears `future`, and an `Edit` has no time. Restart adds a `reset` edit to the same session and can reset the clock. | `web/src/domain/editor.ts:57-67`, `:118-129`, `web/src/domain/model.ts:20-38`, `web/src/ui/player.ts:209-222` | A wrong digit undone leaves no trace and stalls cannot be timed. A review needs its own append-only log (§5.3). |
| The solver takes `givens` only; there is no run from a player state. Passing the player's correct placed digits as givens gives the position at that moment. There is no "stop when cell X is placed" option; runs can be cancelled. | `web/src/solver/classic-run.ts:263`, `:431`; `web/src/app/solver-controller.ts` | Review and hints reuse `solveClassic` and cancel the run once the wanted placement appears; no algorithm change. |
| A play session must point to a puzzle in the library (`requireValid(... Object.hasOwn(puzzles, key))`). | `web/src/domain/backup.ts:355` | A built-in puzzle must be copied into the library before it is played (§4.7). |
| There is no production puzzle generator. Train's 500 positions come from 368 generated puzzles built offline under `up-to-wings-fish@1` (D106). A new user's Play leads to "No puzzles yet". | `web/tests/solver/bench/`, `web/src/ui/library.ts:81` | A starter set is shipped as data, like the Train pack (§5.5). |
| D043: gameplay hints, including "next-step explanations", "correction tools" and the "response to player contradictions" of M6, follow variant solving (M6 after M5). | `docs/decisions.md` D043, roadmap M6 | Hints during play (§4.4) need that decision changed, and the user decided on 2026-11-13 to change it for classic puzzles (§7.1); the Solver card and Train never needed it. |

## 4. Behaviour

### 4.1 The step card

One component, used by every screen in §4.2–4.5. It describes one **moment**: a position and one engine step, or a short engine path, from it.

| Part | Content |
| --- | --- |
| Badge on the board | On the cell the moment is about: ✓ correct, ✗ wrong, ⏱ a stall, 💡 a hint, or the step's target. Same placement as chess.com's move badge. |
| Headline | One line: "B4 = 7 was not the solution's digit", "The engine's first step here: Hidden Single", "XY-Wing". |
| Why | One or two sentences generated from the pattern and the position before the step (§5.2): "In box 3, 7 fits only in G2: the other empty cells of the box see a 7 in row 1, row 2 or column 9." A family without a template falls back to today's text (name and effects). |
| Effects | The existing effect line ("removes 9 from E3; then D2 = 9") and the existing board overlay: reasoning cells, changed cells, struck-through eliminations. |
| Actions | Up to three, in the panel's fixed footer, primary first (§4.5). |

**Reveal levels.** The card can open at any of three levels, and the player steps up one level per press:

1. **Where**: the reasoning cells are highlighted; no name, no effect.
2. **What**: the technique name and the house or unit ("There is a Hidden Single in box 3").
3. **All**: the sentence, the effects and the result.

This is chess.com's two-press hint with one more level, because a Sudoku step has a location, a technique and a result where a chess move has a piece and a destination.

**Wording rule** (D106 label honesty): the card says what the engine found ("found with", "the engine's first step here"), never what the position "requires", and a step flagged `budgetLimited` or `setLimited` says that a simpler step may exist. Every engine run of this proposal names its technique set: the Solver uses the user's set; review, hints and the starter set use `up-to-wings-fish@1`, the set the Train pack was built with.

### 4.2 Solver

- The step box becomes the step card at level 3, with the sentence added. Step navigation (first, previous, next, last) moves to the panel's fixed footer, as on chess.com's analysis board.
- New option **Try it first**. When it is on, moving to the next step opens the card at level 1. The player may type a digit in any empty cell. As in Train (D106 decision 1), the answer is **correct when it equals the solution's digit in that cell**: the cell gets ✓ and the card goes to level 3, saying whether it is the step's own placement or another correct digit. A different digit gets ✗ and the card stays at its level. "Show" steps up one level; an elimination step, which has nothing to type, is revealed only with Show. Nothing is recorded and the board returns to the step's position after the card closes.

### 4.3 Review after a game

Available from the Play completion card ("Review") and from the library for a solved puzzle with a unique solution and a play log (§5.3). Read-only. It does not change the game.

**Scope of a game.** The review covers the log entries after the last Restart. A Restart that also resets the clock starts the time axis again at 0.

**Timeline.** Every digit placement of the game in order, with its active time. Each placement gets **one label**, by this precedence, and up to two **attributes**:

| Label (precedence) | Condition | Cost |
| --- | --- | --- |
| 1. **Wrong** | The digit differs from the unique solution's. | Comparison with the solution. |
| 2. **Single** | Correct, and a naked or hidden single from the correct placed digits at that moment (candidates from rows, columns and boxes). | Local check, no solver. |
| 3. **Technique** | Correct, not a single at that moment. The card shows the engine's path from that position until this cell was placed: Explain from the correct placed digits, cancelled when its first placement of this cell appears, inside the usual budget. The path may include steps elsewhere on the board, and the card says so. If the budget runs out first: "not reached within the limit". | One solver run, on demand, cached. |

| Attribute | Condition |
| --- | --- |
| **Stood for N** | On a Wrong placement: the number of placements before it was erased, replaced or undone. A review only exists for a solved game, so every Wrong placement was removed at some point. |
| **Hint** | The placement was a hint's Apply (only once §4.4 exists). |

No "brilliant / best / blunder" scale: the app cannot know which reasoning the player used, only whether the digit was right and what the engine found.

**Key moments**, jumped to with "Next key moment": the first Wrong placement; every **stall**, an active gap before a placement at least 30 s long and at least three times the game's median gap (both values settings), where the card shows the engine's first step from that position; every Technique placement. Undo and redo are in the log, so time spent on a digit later undone is not mistaken for a stall before the next placement.

**Summary** at the top: active time, placements by label, hints used, longest stall, and the highest-tier technique found on a Technique placement's path.

**Try again**, the equivalent of chess.com's "retry": from any key moment, open that position with the clock and Train's answer check; the card opens at level 1 and the attempt is not recorded in Train's statistics.

The analysis uses the correct placed digits only. Player notes, which may be wrong, are never input to the engine. A position that still holds an uncorrected wrong digit is analysed without it, and the card says so.

### 4.4 Graduated hints during play (classic puzzles; D043 changed by §7.1)

A Hint button in the play panel. The first press runs Explain once from the current correct placed digits, until its first placement, and keeps that path until the board changes; each press opens the step card one level higher: where, what, all. At level 3, **Apply** places that digit as one undoable edit labelled `hint`; elimination steps on the path are shown on the overlay and in the text, and applying them to the player's notes is not offered, since the player's notes and the engine's candidates are different things. If the board holds a wrong digit, the first press says so ("A digit on the board is not the solution's") and offers to mark it, instead of explaining from a contradictory position; this is one of the "correction tools" D043 deferred. The Hint button is shown on classic puzzles only; on a variant game it stays absent until M6. Hints are counted on the game and shown in the summary and the review.

### 4.5 Result feedback and the fixed primary action

- **Train**: a wrong digit is drawn in its cell with a ✗ badge; the correct answer keeps its existing mark and gains a ✓ badge. The side card keeps the explanation, now with the sentence. Next and Back to Train move to a fixed footer, with Next as the primary button, green after a correct answer and neutral after a miss, at the same coordinates whatever the card's length.
- **Play**: the completion card becomes a summary (time, hints, the label counts of §4.3) with a fixed footer: **Review** (primary), **Next puzzle** (the next unsolved puzzle of the same starter level for a starter puzzle, otherwise the next unsolved puzzle in the library's order), Back to library.
- A one-time intro card per mode (Train sprint, Train timed run, Solver Try it first, Review): an icon, one sentence and at most three bullets, remembered per mode in settings and reachable again from Help.

### 4.6 Assists chosen per game

When a game starts (from the library, the starter set or a puzzle with no placement yet), the side panel shows the game setup instead of the keypad, as chess.com's bot setup does:

| Mode | Conflicts | Note conflicts | Mark correct digits | Hints | Check puzzle |
| --- | --- | --- | --- | --- | --- |
| **Relaxed** | On | On | On | Allowed | Allowed |
| **Standard** (default) | Off | Off | Off | Allowed | Allowed |
| **Hard** | Off | Off | Off | Off | Only when full |

"Custom" exposes the five switches; the current global settings are its defaults. `checkOnFinish` stays a global setting. The mode is stored on the game and shown as a small label next to the timer and in the review. After the first placement each switch can only move towards more help (an assist turned on, a restriction lifted), never back, as chess.com's Hard Mode can only be turned on before the first move.

### 4.7 Play in one click

Home's Play card and an empty library both offer **Play a puzzle now**, with three levels (Easy, Medium, Hard) from a built-in starter set. Choosing one copies the puzzle into the library as an ordinary puzzle that records its starter origin, then opens the game setup of §4.6. The copy is what makes saving, sessions and backups work unchanged (§3, `backup.ts:355`). A starter puzzle already copied is reopened, not copied again.

## 5. Design

### 5.1 Pattern pass-through

`ClassicSolveEvent` `step` gains `pattern: Json`, a bounded structured copy of `proposal.pattern` (the same bound `patternCells` already walks). The Solver, review and hints read it; storage never does. The Train pack gains the key step's pattern in its next pack version so its card can use the same sentence.

### 5.2 Sentence templates

A presentation module next to `solver-copy.ts`, one template per family and alias, reading only checked pattern fields and the position before the step. First version: the families of tiers 0–2, C01–C06, C10, C11 and C13 (`web/src/solver/techniques/manifest.ts`). Every other family uses today's name-and-effects line. A sentence may name only what the pattern holds or what the position before the step shows: a cell, house or digit of the pattern, or a house that contains a placed digit the sentence cites as the reason (the "sees a 7 in row 1" of a hidden single).

### 5.3 Data and storage

| Change | Where | Migration |
| --- | --- | --- |
| `PlaySession.log?: PlayEvent[]`, append-only, bounded at 2,000 entries: `{ at, kind, cell?, digit? }` with `at` the play clock's active ms and `kind` one of `place`, `erase`, `undo`, `redo`, `reset`, `hint`. The undo stack is unchanged. | `web/src/domain/model.ts`, the play controller | Old sessions have no log; their review is unavailable and the library says why. |
| `PlaySession.assist?: { mode, conflicts, noteConflicts, markCorrect, hints, check }` and `hintsUsed?: number`. | same | Absent means Custom with the current settings, which is today's behaviour. |
| `Puzzle.origin?: { kind: "starter", id, level }`. | same | Absent for every existing puzzle. |
| `Edit.label` gains `hint`. | `EDIT_LABELS` | None. |
| Settings: stall thresholds, the default mode, intro cards seen. | `web/src/domain/settings.ts` | Defaults. |

These change the library and backup formats. The version number is taken at merge time: Train took 4, and the Train spec (§5.4) assigns 5 to M4 (proposal on the `docs/m4-variants-create-play` branch, `docs/specs/2026-11-10-m4-variants-create-play.md`, whose own draft still says 3). This work takes the next free number when it merges.

### 5.4 Screens

The panel structure of §2 becomes the rule for the play, Train, Solver and review screens: header, scrolling body, fixed footer with at most three actions. The review gets a route, `#/review/<puzzleId>`. No new dependency.

### 5.5 Starter set

`starter-pack@1`, a committed JSON data asset built offline next to the Train pack tooling: puzzles generated by the repository's own generator, unique by the test oracles, explained under `up-to-wings-fish@1`, and placed in a level by the highest tier their Explain trace was found with: **Easy** tier 0, **Medium** exactly 1, **Hard** exactly 2. A puzzle whose trace has a `budgetLimited` or `setLimited` step, or that the set does not solve, is left out. About 50 per level, loaded on demand. Same determinism rule as the Train pack: the same seeds give a byte-identical file.

## 6. Tasks (provisional)

Each task ends with its own checks and one commit, as the other milestones do. Group A comes first; B and D use the A2 step card; C depends on nothing else here.

| Task | Deliverable | Acceptance |
| --- | --- | --- |
| A1 | Pattern pass-through and sentence templates for C01–C06, C10, C11, C13. | For every step of those families in the Explain traces of the Train pack's 368 source puzzles (regenerated from the pack's seeds by `web/tests/solver/bench/training-pack.ts`), a sentence is produced without fallback; a unit test per alias checks the sentence on a fixed position; every cell, house and digit a sentence names is in the pattern, or is a house holding the placed digit the sentence cites (§5.2). |
| A2 | Step card component and reveal levels; the Solver uses it, with the fixed step footer. | Playwright: the Solver card shows the sentence at level 3; first, previous, next and last keep the same coordinates on every step; visual test in both colour modes. |
| A3 | Solver "Try it first". | Playwright: with the option on, the next step opens at level 1; the solution's digit in the step's cell gives ✓ and level 3; the solution's digit in another empty cell gives ✓ and says it is another correct digit; a wrong digit gives ✗ and the level does not change; an elimination step reaches level 3 in two Show presses. |
| A4 | Train feedback: ✗ on a wrong digit, ✓ badge, fixed footer, sentence in the card, one-time intros. | Playwright on a fixed position: a wrong digit is drawn with ✗ in its cell; Next has the same coordinates after a correct answer and after a miss; each intro shows once per mode. |
| B1 | Play log, the review screen, labels and attributes, key moments, summary. | Unit tests on scripted logs: each label and attribute, the precedence, a wrong digit removed by undo (labelled Wrong, Stood for N), a Restart (only later entries reviewed), a session without a log (review unavailable); the log never exceeds its bound. Playwright: a scripted game opens in review with the expected label counts and stalls; a Technique placement shows a path that ends with that cell placed. |
| B2 | Play completion summary with Review and Next puzzle; Try again from a key moment. | Playwright: solving a puzzle shows the summary with Review as the primary action; Next puzzle follows the rule of §4.5; Try again opens the moment's position and records nothing. |
| C1 | Assist modes per game, stored on the game; format migration. | Unit tests: a previous-version library and backup load with Custom from the current settings; after the first placement a switch cannot move towards less help; Playwright: Hard hides conflicts and blocks Check until the board is full. |
| C2 | Starter set, `Puzzle.origin`, "Play a puzzle now". | Same seeds give a byte-identical pack; for every puzzle the oracle confirms a unique solution and its trace's highest tier equals its level with no flagged step; Playwright: from an empty library one click opens a game, and choosing the same starter puzzle again reopens it. |
| D1 | Graduated hints during play, classic puzzles only (§7.1, decided). | Playwright: three presses go where → what → all with one solver run; Apply is one undo step labelled `hint` and only places a digit; with a wrong digit on the board the first press reports it and does not explain; hints appear in the summary and the review. |

## 7. Decisions for the user

| # | Question | Recommended | Alternative |
| --- | --- | --- | --- |
| 7.1 | Hints during play (§4.4) contradict D043, which defers next-step hints, reveal and correction tools until variant solving is complete (the roadmap's M6 row adds next-step explanations and the response to player contradictions). Change D043? | **Decided by the user on 2026-11-13: yes, for classic puzzles only**, as D1 at the end of this work. Hints on variant puzzles stay in M6. The answer covers hints only: D043's candidate fill stays deferred, and the Check puzzle and Mark correct digits of §4.6 are the controls that already ship, not new solver-backed tools. | (Not chosen) Keep D043: D1 moves to M6. |
| 7.2 | Is a review after a solved game a "next-step explanation" under D043? | No: it runs after the game ends and changes nothing in it, like Train's explanation after the answer (D106 §7.2). | Yes: B1–B2 also wait for M6. |
| 7.3 | Where in the sequence? | Now, before M3. The engine change is one field on the step event (§5.1) and cancelling a run; A1–A4 polish screens that exist. | After M3, or after M5 with M6. |
| 7.4 | Assist modes (§4.6): three named modes plus Custom; after the first placement a switch only moves towards more help. | As written. | Keep global settings only and drop C1. |
| 7.5 | Starter set (§4.7, §5.5): about 150 built-in puzzles in three levels, built offline, copied into the library when played. | Yes. | Ship without it: an empty library keeps sending new users to Create or Import. |
| 7.6 | Review labels (§4.3): Wrong, Single, Technique, with Stood for N and Hint as attributes, without a quality scale. | As written. | Add an accuracy percentage (correct placements over all placements). |
| 7.7 | Stall threshold: 30 s and three times the median gap, both settings. | As written. | A fixed 60 s. |

## 8. Risks and open items

- **Engine cost in review.** One Explain run per Technique placement or stall, on demand and cached per moment, not one per placement. Singles positions take about a second after M2.6; a hard moment may hit the budget and says so.
- **Label honesty.** "Single" is a statement about the board at that moment, not about what the player saw; "Technique" shows a path the engine found, not the one the player used, and may include unrelated steps. The card's wording says "the engine found", as Train says "found with".
- **Templates drift from patterns.** A1's test that every named cell, house and digit is in the pattern or cited from the position guards against a sentence claiming more than the proof.
- **Log size.** 2,000 entries cover a normal game many times over; a game that exceeds it keeps its first 2,000 entries and its review says it is truncated.
- **Format version collision** with M4 (§5.3): resolved at merge time, whichever merges second takes the next number.
- **Old games.** Games played before B1 have no log; their review is unavailable.
- **Scope.** Nine tasks in four groups is larger than Train. Group A can be approved and merged alone; C alone too; B and D need A2.
- Out of scope: ratings, a daily puzzle, sounds, board themes, community features, variants (their step card follows once M4/M5 give variant steps a pattern).

## 9. Entries to apply on approval

No `D` number is assigned in this draft. Per the git workflow, the next free number is read from `docs/decisions.md` on `master` at merge time (D106 is the last one on 2026-11-13).

- **Decision entry** (new `D<n>`): "Adopt a step card with three reveal levels for the Solver, Train and a review after a game; on-board result marks with a fixed primary action; assist modes per game; a built-in starter set. Graduated hints during play on classic puzzles (§7.1, decided 2026-11-13); D043 is superseded for classic puzzles and still holds for variants." Source: this proposal and the user requests of 2026-11-13.
- **D043** (§7.1 decided 2026-11-13): status "superseded for classic puzzles by D<n>; still holds for variant puzzles (M6)".
- **Roadmap row** in the place §7.3 decides: "Step analysis and play feedback | Step card, Solver Try it first, Train feedback, review, assist modes, starter set, hints on classic puzzles. | Acceptance of the approved groups in §6. | This spec under D<n>."
- **README index** line under the specs, linking this document.
