# AI Merge Hunk Packet: `13-execute-parent-task-with-n-steps-v10.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+   Deep Code/Playwright UI Visual/Coding-Guideline Audit, and Cumulative
+   Multi-Round Delta-Plan Loop engine (V10 v10.5.0). Stamps the Origin
+   push, verifies actual code against task assumptions, opens UI-based tasks in
+   Playwright to inspect screenshots and log UI/UX notes, audits full coding
+   guideline compliance (small files, <=15L functions, simplified if/else, zero
+   nested ifs, positive booleans), and loops back to the same executor instance
+   with cumulative context across 2-3+ rounds until GREEN (PASS) or maxRounds.
+ PROMPT_VERSION  = 10.5.0                                (Full V6 Parity + 7-Part Low-Tier Blueprint Standard + Anti-Thin-Plan Gate + Deep Code/Playwright UI Visual/Coding-Guideline Verification, CLI/MCP --new/--pin/--unpin/rp Parity & Cumulative Multi-Round Delta Loop)
+ PHASE_3_VERIFY  = ORIGIN_SKEPTICAL_AUDIT                (Independent read-only audit on HEAD: Actual Code + Playwright UI + Coding Guidelines -> GREEN | DELTA_PLAN_LOOP | ESCALATED_MAX_ROUNDS)
+ MAX_ROUNDS      = 3                                     (Default 3 bounded Origin <-> Executor correction rounds — runs 2-3+ rounds as needed until GREEN, adding cumulative context every round; never stops after 1 shallow pass when defects remain)
+ > **Prompt Version:** 10.5.0 (Full V6 Parity + 7-Part Low-Tier Blueprint Standard & Anti-Thin-Plan Gate — Weighted First-Class `Task-01..Task-NN`, Continuous Anti-Early-Stop Self-Loop, SQLite Task DB & Cognitive Heatmap, `mbud` Red Alert, 4 Completion Tables, Masked Verification Script, Verbatim Accountability Block + Closed-Loop Origin-Aware 800-Step Engine + **V10.3 Deep Verification:** Actual-Code vs. Task-Assumption Audit, Mandatory Playwright Live UI Visual Inspection & Screenshot Notes, Explicit Coding-Guideline Verification Scorecard [`<=300L` files / `.tsx<=100L`, `<=15L` funcs, simplified `if/else`, zero nested `if`s, positive `is*`/`has*` booleans, leaf error sovereignty], and Cumulative-Context Multi-Round Delta Loops [`2-3+` rounds back to the SAME executor instance])
+ | **Combining with Running/Queued Prompts** | Standard non-cancelling FIFO (`agm loop plan-run` / `agm orchestrate send` / `agm handoff send`) | Use `agm orchestrate compact-combine --write-compact-file` or `agm loop plan-run --combine-all --compact-combine` (Line 1 `Compacted Prompt File: @[<rel-path>]` + full compacted text inline) |
+ #### C. CLI & MCP Conversation Flags, Pinned-First Reuse & `agm instance rp` (`v10.4.0`)
+ - **`--new` (`isNewChat: true`):** Creates a fresh chat **only** when explicitly passed or when zero chats exist for the repo/instance; always names auto-created or `--new` conversations `<folder-slug>-run` (never literal `"project-run"` or `"-run-run"`).
+ - **`--pin` / `--unpin` (`isPin` / `isUnpin`):** Strictly idempotent updates to `annotations/<cid>.pbtxt` (`pinned:true`, preserving `title:`, `last_user_view_time:`, `plan_execute:`); mutually exclusive with each other and `--new` + explicit `--conversation <uuid>` returns a validation error.
+ - **Pinned-First Reuse Ladder (when `--new` is omitted):** `Pinned existing root chat -> Active/Latest existing root chat -> Auto-Create <folder-slug>-run (pinned only if --pin)`.
+ - **`agm instance rp` (`running-prompts`, `agm instances rp`):** Live CLI snapshot of running & queued prompts; MCP equivalents: `agm_instance_running_prompts` and `agm_pin_conversation` (`lowerCamelCase` JSON).
+ 9. **Low-Tier Blueprint & Anti-Thin-Plan Gate Passed:** Every spec file and wave guide passes the 7-Part Low-Tier Model Blueprint Standard below (zero thin 16L–60L summaries, zero missing BEFORE/AFTER anchors).
+ ### Low-Tier Model Blueprint Standard & Anti-Thin-Plan Gate (MANDATORY PRIMARY GOAL)
+ Making every plan, spec, and wave file detailed enough for **low-tier models** (`Gemini Hydrogen Low`, `Flash`, `Llama`) to execute blindly without guessing is a **PRIMARY GOAL** of planning — NOT optional polish.
+ Every single planned edit across `02-spec/21-app/<nn>-<slug>/` and `.ai-memory/plans/subtasks/<nn>-<slug>/` MUST include ALL 7 fields:
+ 1. **Exact Repo-Relative Path & Verified `file:line` Range:** Verified against current `HEAD` via `gitmap cat` or `gitmap aum search` (zero guessed paths, zero stale line numbers, zero absolute drive paths).
+ 2. **Exact Symbol / Selector / Route / Table Name:** The concrete function, struct, method, CLI flag, MCP tool, SQLite table/column, React component, or CSS selector being modified.
+ 3. **Verbatim `BEFORE` Anchor (3–10 lines):** Exact current lines copied from `HEAD` so the low-tier model can locate the edit target immediately without searching blindly.
+ 4. **Verbatim `AFTER` Replacement (Exact Target Code / Text):** Complete drop-in code or Markdown snippet — NEVER write vague verbs like "update logic", "improve handling", "refactor nicely", or "add tests".
+ 5. **Invariants, Edge Cases & Error Contract:** State what MUST NOT change, boundary checks (`nil`, empty, overflow, dirty-file preservation), and exact error wrapper (`*appfault.AppError`, `AppError`, `useErrorStore`, `record_ignored` + `// Justification:`).
+ 6. **File-Size / Function-Size & Disjoint Owner Guard:** Confirm `<= 300L` files (`.tsx <= 100L`), `<= 15L` functions (`<= 8L` preferred), zero nested `if`s, positive `is*`/`has*` booleans, and single `Owned Files` owner per wave.
+ 7. **One-Command Verification Proof & Expected Output:** Exact command to verify the edit (plus expected exit code `0` and concrete stdout/regex/DOM assertion).
+ #### Anti-Thin-Plan Gate (AUTO-REJECT Before Execution or Dispatch)
+ - A spec or wave execution guide (`01-`..`05-`, `02-waves-execution-guide.md`) that is **under 120 lines** when planning multi-file changes, OR contains **thin `16L–60L` summaries** instead of `BEFORE`/`AFTER` blueprints, is an **AUTO-REJECT DEFECT** — expand it before coding or dispatching.
+ - Any row or step using placeholders (`[N]`, `<TBD>`, `TODO`, `"similar to above"`, `"fix as needed"`, `"update accordingly"`) is an **AUTO-REJECT DEFECT**.
+ - Never compress or delete existing specification details to save tokens. Keep each spec file modular (`120–195L` max per file) by splitting into numbered files rather than summarizing away details.
+ - For UI tasks, include exact viewport sizes (`1440x900`, `390x844`), light/dark tokens, exact CSS transitions/radii, and Playwright assertions.
+ - For bug fixes, include the grounded **4+1 `RCA`** (**What**, **Why**, **How**, **Solution**, **+ What to learn**) citing real `HEAD` lines before writing the fix blueprint.
+ - When dispatching cross-instance (`V9`, `V10`, `V11`), the **disk** spec/wave files MUST pass this Anti-Thin-Plan Gate completely before `--dry-run` or live send; compact mode compresses only the prompt envelope via `@[rel-path]` pointers, NEVER the files on disk.
+ 2. Execute all required local verification gates `V01..VNN` (`R1`, `R2`, `R3`) and write **verbatim command outputs, exit codes, `<headSha>`, exact touched file list (`git diff --name-only`), `gitmap lines --max 300` file-size results, and coding-guideline self-check** (simplified `if/else`, zero nested `if`s, `<=15L` functions, `<=300L` files / `.tsx <=100L`, positive `is*`/`has*` booleans, zero swallowed errors) into `verificationLedgerPath` (ZERO `NOT DONE` or fake-green rows).
+ 3. **If UI-based:** record the exact local preview/dev URL, captured Playwright screenshot paths (`1440x900` desktop + `390x844` mobile, dark + light where supported), console/network error check, and any known visual caveats inside `verificationLedgerPath`.
+ 4. **If executing Delta Round `>= 2`:** explicitly list every prior `GAP-xx`, `CG-GAP-xx`, and `UI-GAP-xx` ID and state whether it is now `RESOLVED` (with exact `file:line` & proof) or `REMAINING` (with blocker).
+ 5. Persist any newly discovered bugs or process traps as 4-part RCAs (`.ai-memory/rca/resolved/` or `02-spec/22-app-issues/`) and append durable anti-patterns below `<!-- gitmap-local -->` in `.ai-memory/strictly-avoid.md`.
+ 6. Commit & push ONLY task-owned files immediately once written via atomic GitMap semantic verbs (`gitmap cpf`/`cbf`/`cfr`/`cpc` — `"No Push = Not Done"`), then record `<headSha>` (`git rev-parse HEAD`). **Immediate Commit-When-Written Mandate (Multi-Agent / Multi-Instance):** Code does NOT have to be perfect to commit, and NEVER wait for blocked/deferred tests or other agents'/instances' dirty or pre-staged WIP to clear; stage strictly explicit task-owned paths and mark any unverified/env-blocked tests honestly as `NOT DONE` / `IN_PROGRESS`.
+ ### 5.1 Mandatory 7-Step Skeptical Verification Checklist (`V10.3`)
+ 2. **Step 2 — Actual-Code vs. Task-Intent & Assumption Audit:**
+    - Using GitMap (`gitmap cat`, `gitmap aum search`), read the **actual implemented code on disk** — NEVER trust executor self-reports alone!
+    - Explicitly challenge every task assumption: Does the real code actually solve what the task needed end-to-end? Verify wiring, edge cases, error paths, CLI/API/MCP contracts, and state transitions. Flag any missing requirement, partial stub, TODO/FIXME placeholder, dead wire-up, missing UI/CLI/MCP parity, or undocumented deviation as `GAP-xx`.
+ 3. **Step 3 — Mandatory Playwright Live UI Visual Inspection & Notes *(Required for ALL UI-Based Tasks)*:**
+    - **Trigger:** Any change touching frontend/UI files (`.tsx`, `.jsx`, `.vue`, `.svelte`, `.css`, `.html`, embedded web UI, desktop/Tauri/WebView UI, modals, menus, cards, notifications, or slides).
+    - **Mandatory Procedure (Read-Only Against Running/Built App):**
+      1. Start or connect to the local app, preview, or embedded UI server cleanly (do not leave zombie processes behind).
+      2. Open **every** changed/affected UI route, modal, dropdown, and state using **Playwright**, capturing screenshots at desktop (`1440x900`) AND narrow/mobile (`390x844`), across dark and light modes where supported. Assert zero console errors, zero failed network requests, zero horizontal overflow (`scrollWidth <= clientWidth`), and zero clipped/overlapping interactive rects.
+      3. **Visually inspect EVERY captured `.png` screenshot directly via `read_file`** (TOTAL BAN on claiming UI passes without viewing the actual rendered images!).
+      4. Write an explicit **`### UI/UX Visual Verification Notes (Playwright)`** section in the audit report documenting: routes/viewports opened, screenshot paths inspected, observed layout/alignment/contrast/spacing/hover/truncation issues, and concrete UI/UX improvements needed (checked against `02-spec/07-design-system/` `00-`, `47-`, `53-`, `69-`, `80-`..`83-`, `D-THEME-31`).
+      5. If ANY visual defect or actionable UI/UX improvement is observed, record it as `UI-GAP-xx`, **DO NOT emit `GREEN`**, plan the fix in the next Delta Round, and send it back to the same executor instance!
+ 4. **Step 4 — Mandatory Coding-Guideline Verification & Scorecard Audit *(Exact `file:line` Inspection)*:**
+    - Run `gitmap lines --max 300 -r <touched-files>` (plus `.tsx <= 100L` check) and targeted guideline linters (`05-guideline-autofixer.py --check-only`, `check-design-system.py` for UI, `check-relative-paths.py`, `check-forbidden-strings.py`), **AND** directly inspect touched code files for every rule below:
+      - **File Line Caps:** `<= 300L` hard max (`<= 100L` for React `.tsx` components) — report exact line count for every violator.
+      - **Function Line Caps:** `<= 8L` preferred, `<= 15L` hard max — report exact `file:line` for every oversized function.
+      - **Simplified `if/else` & Zero Nested `if`s:** Zero nested `if` blocks; flatten conditionals with guard clauses / early returns; replace repetitive `if/else` ladders with map dispatch or exhaustive enum switches.
+      - **Positive Booleans Only (`is*`/`has*`):** Zero `can`/`should`/`was`/`will`/`did`/`must`, zero `isNot*`, zero `!isSuccess`, zero `== true`/`== false`, zero mixed-polarity conditions.
+      - **Error Sovereignty & Zero Swallowed Errors:** Typed `*AppError`/`Result[T]`, zero `_ = err` or empty `catch`, zero leaf `os.Exit`/`cliexit.HandleError`, zero raw exit integers.
+      - **Constants / `byteenum`, Parameter Structs (`>2-3` args), Multiline Formatting, SQL Repository Isolation, Centralized `timeutil`, Branch Immutability, UNIX LF, Repo-Relative Paths & Zero Secrets.**
+    - Emit a mandatory **`### Coding Guideline Compliance Audit`** table in every Phase 3 Verdict Card listing `PASS`/`FAIL`, compliance score (e.g., `8/10`), and exact `file:line` violations (`CG-GAP-xx`).
+ 5. **Step 5 — Audit `verificationLedgerPath` & Re-Verify Thin Claims:**
+    - Read `verificationLedgerPath` verbatim. Confirm ZERO `NOT DONE`, skipped, mocked-out-subject, weakened-assertion, or fake-green rows.
+    - If any gate output looks thin, stale, or inconsistent with `HEAD`, re-run targeted read-only verification checks/linters independently on `HEAD`.
+ 6. **Step 6 — How Verification Information Is Sent Back & Cumulative-Context Multi-Round Delta Plan (`2-3+` Rounds):**
+    - When ANY `GAP-xx`, `CG-GAP-xx`, or `UI-GAP-xx` exists AND `loopRound < maxRounds` (default `3`, running `2-3+` rounds as needed until `GREEN`), author `05-delta-round-2-goal-instructions.md` (`06-delta-round-3-goal-instructions.md` for Round 3) and send it back to the **SAME `executorInstanceId`** via non-cancelling FIFO + `agm confirm-running`.
+    - **Mandatory Cumulative Context Escalation (Every Round Adds MORE Context — NEVER Resend a Vague Prompt!):**
+      1. **Cumulative Round Ledger (`Round 1..N`):** Prior commit SHAs, what is now `PASS` (do not regress!), and what remains `FAIL` or newly regressed.
+      2. **Exact Code-Assumption & Functional Gaps (`GAP-xx`):** `file:line`, expected behavior vs actual code on `HEAD`, concrete before/after patch spec.
+      3. **Exact Coding-Guideline Remediation List (`CG-GAP-xx`):** Every file `>300L` (`.tsx >100L`), function `>15L`, nested `if` / unsimplified `if/else`, invalid boolean, swallowed error, or magic string with exact refactor target (extract helper name, invert guard clause, split file).
+      4. **Exact Playwright Visual Observation Notes & UI/UX Improvement Plan (`UI-GAP-xx`, when UI task):** Screenshot path, exact visual/UX defect observed, design-system token/rule violated, and concrete component/CSS fix.
+      5. **Same Origin Return-Address Envelope (`loopRound = N+1`):** Same `originInstanceId`, `originConversationId`, `executorInstanceId`, `planPath`, `specDir`, `verificationLedgerPath`, plus Mandatory Return-to-Sender callback so the same executor fixes everything, re-verifies, pushes, and returns back to Origin for the next audit round.
+ 7. **Step 7 — Autonomous Origin Verdict & Loop Decision (`GREEN` vs. `DELTA_PLAN_LOOP` vs. `ESCALATED_MAX_ROUNDS`):**
+ #### Outcome A — `GREEN` (`PASS`, Zero Gaps, Zero Guideline Violations, Zero UI Defects)
+    **GREEN — All requirements, code assumptions, coding guidelines, and Playwright UI checks verified; nothing missing; loop closed.**
+    | Version / Round | Commit | Verification Gates | REQs Verified | Guideline Score | UI Check | Known Gaps |
+    | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
+    | V10 Round `<loopRound>/<maxRounds>` | `<shortSha>` | `V01–VNN PASS` | `NN / NN` | `10/10` | `PASS` / `N/A` | `0` |
+    - Independently verified actual code on `<headSha>` against `<planPath>`, `<specDir>`, and `<verificationLedgerPath>`. Zero missing requirements, zero 12-Pillar violations, zero `/learn` RCA regressions, and verified Playwright UI screenshots (when applicable).
+    ### Coding Guideline Compliance Audit
+    | Check | Status | Score | Evidence / `file:line` |
+    | :--- | :---: | :---: | :--- |
+    | File line caps (`<=300L`, `.tsx <=100L`) | `PASS` | `PASS` | `gitmap lines --max 300` clean |
+    | Function line caps (`<=15L`, `<=8L` pref) | `PASS` | `PASS` | Checked across touched files |
+    | Zero nested `if`s & simplified `if/else` | `PASS` | `PASS` | Flattened guards / map or enum switch |
+    | Positive booleans (`is*`/`has*` only) | `PASS` | `PASS` | Zero `can`/`should`/`was`/`will`/`isNot*` |
+    | Error sovereignty & zero swallowed errors | `PASS` | `PASS` | Typed `*AppError`/`Result[T]` |
+    | Constants/`byteenum`, SQL repo, LF, paths, secrets | `PASS` | `PASS` | Linters exit `0` |
+    ### UI/UX Visual Verification Notes (Playwright)
+    - Routes/viewports opened, screenshot `.png` paths inspected via `read_file`, zero visual/overflow/contrast defects observed (or `N/A — non-UI task`).
+    <!-- agm:loop-verdict-json {"status":"PASS","decision":"GREEN","loopRound":<loopRound>,"maxRounds":<maxRounds>,"commitSha":"<headSha>","missingCount":0,"gapCount":0,"cgGapCount":0,"uiGapCount":0,"handoffId":"<handoffId>"} -->
+ #### Outcome B — `DELTA_PLAN_LOOP` (`CONTINUE`, Functional / Guideline / UI Gaps Found AND `loopRound < maxRounds`)
+    - Reason explicitly in visible chat over every missing item, code-assumption gap, coding-guideline breach, or Playwright UI/UX issue. Confirm whether an automated bounded follow-up Delta Plan is safe and unambiguous (if a true product ambiguity requires user input, record it in `.ai-memory/ambiguity/new/` and pause for user decision instead of guessing).
+ 2. **Author Cumulative-Context Delta Plan (`Round N+1`):**
+    - Include: **Cumulative Round Ledger (`Round 1..N`)**, exact `GAP-xx` (code/assumption), exact `CG-GAP-xx` (file size, function size, nested `if` / `if/else`, booleans, errors, enums), exact `UI-GAP-xx` (Playwright screenshot paths, visual notes, UI/UX improvement spec), atomic fix steps (`D001..D_K`), exact re-verification gates, full 12-Pillar + Stack Override rules, Mandatory Return-to-Sender Final Gate, AND the **EXACT SAME Origin Return-Address Metadata Block** with `loopRound: <loopRound + 1>`, `maxRounds: <maxRounds>`, and updated `instructionFile`.
+ 3. **Emit Weighted Markdown `CONTINUE` Card + Dispatch Non-Cancelling FIFO Back to the SAME `executorInstanceId`:**
+    **DELTA_PLAN_LOOP — `<K>` concrete gap(s) detected on `<shortSha>` (`GAP`: `<g>`, `CG-GAP`: `<c>`, `UI-GAP`: `<u>`); dispatching cumulative Delta Plan Round `<loopRound+1>/<maxRounds>` back to `<executorInstanceId>`.**
+    | Round | Commit | Gaps Found | Guideline Score | UI Check | Delta Plan File | Next Action |
+    | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
+    | `Round <loopRound>/<maxRounds>` | `<shortSha>` | `<K>` | `<score>/10` | `FAIL` / `PASS` / `N/A` | `02-spec/21-app/<nn>-<slug>/05-delta-round-<N+1>-goal-instructions.md` | Dispatch FIFO -> Same Executor -> Await Return |
+    ### Cumulative Round Ledger (`Round 1..N`)
+    - `Round <r>` (`<sha>`): Resolved `[...]` | Remaining / New `[...]`
+    ### Coding Guideline Compliance Audit
+    | Check | Status | Violations (`file:line`) |
+    | :--- | :---: | :--- |
+    | File caps (`<=300L`, `.tsx <=100L`) & Function caps (`<=15L`) | `FAIL`/`PASS` | `<rel-path>:<line> (<N>L)` |
+    | Zero nested `if`s, simplified `if/else` & positive `is*`/`has*` booleans | `FAIL`/`PASS` | `<rel-path>:<line>` |
+    | Error sovereignty, enums/`byteenum`, SQL repo, LF, paths, secrets | `FAIL`/`PASS` | `<rel-path>:<line>` |
+    ### UI/UX Visual Verification Notes (Playwright)
+    - `<route> @ <viewport> (<theme>)`: screenshot `<rel-path.png>` inspected via `read_file` -> `<exact observed defect or improvement>`
+    - `GAP-01`: `<rel-path>:<line>` — `<code assumption / functional defect>` -> `<exact fix>`
+    - `CG-GAP-01`: `<rel-path>:<line>` — `<guideline violation>` -> `<exact refactor target>`
+    - `UI-GAP-01`: `<rel-path>:<line>` — `<Playwright observation>` -> `<exact UI/UX fix>`
+    <!-- agm:loop-verdict-json {"status":"CONTINUE","decision":"DELTA_PLAN_LOOP","loopRound":<loopRound>,"nextRound":<loopRound+1>,"maxRounds":<maxRounds>,"commitSha":"<headSha>","gapCount":<K>,"cgGapCount":<c>,"uiGapCount":<u>,"deltaInstructionFile":"02-spec/21-app/<nn>-<slug>/05-delta-round-<N+1>-goal-instructions.md","handoffId":"<handoffId>"} -->
+ - [ ] **Origin Phase 3 Skeptical Verification & Bounded Delta-Plan Loop Enforced (`v10.3.0`):** On return, Origin pulls `HEAD`, reads actual code against task assumptions (`GAP-xx`), opens UI-based tasks in Playwright to inspect rendered `.png` screenshots via `read_file` and writes `UI/UX Visual Verification Notes` (`UI-GAP-xx`), emits the `Coding Guideline Compliance Audit` table (`<=300L` files / `.tsx <=100L`, `<=15L` funcs, zero nested `if`s, simplified `if/else`, positive `is*`/`has*` booleans, error sovereignty — `CG-GAP-xx`), sends cumulative-context Delta Plans back to the **same executor instance** across 2–3+ rounds (`loopRound < maxRounds`), emits Weighted Markdown `## Audit Verdict — PASS|CONTINUE|FAIL` + hidden `<!-- agm:loop-verdict-json ... -->`, archives on `GREEN`, and escalates `ESCALATED_MAX_ROUNDS` cleanly at `maxRounds`.
```
