# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+   Deep Code/Playwright UI Visual/Coding-Guideline Audit, and Cumulative
+   Multi-Round Delta-Plan Loop engine (V10 v10.5.0). Verifies actual code
+   against task assumptions, opens UI-based tasks in Playwright to inspect
+   screenshots and log UI/UX notes, enforces full coding guidelines (small files,
+   <=15L funcs, simplified if/else, zero nested ifs, positive booleans), and
+   loops back to the same executor instance with cumulative context across
+   2-3+ rounds until GREEN (PASS) or maxRounds.
+ # Execute Parent Task V10 (`v10.5.0`) — Full V6 Parity + Low-Tier Blueprint + CLI/MCP `--new`/`--pin`/`--unpin`/`rp` + Deep Code, Playwright UI Visual & Coding-Guideline Verification + Cumulative Multi-Round Delta Loop
+ 3. **Phase 3 — `ORIGIN_VERIFY_AUDIT` (7-Step Skeptical Auditor on `HEAD`, `v10.3.0`):**
+    - Run `gitmap pull`, inspect `git log` / `git diff` / `git status`, read **actual code on disk** against task intent/assumptions (`GAP-xx` — never trust summaries alone), run **Playwright live UI inspection + `read_file` PNG review + UI/UX observation notes** for ALL UI-based tasks (`UI-GAP-xx`), emit the **Coding Guideline Compliance Audit** (`<=300L` files / `.tsx <=100L`, `<=15L` funcs, simplified `if/else`, zero nested `if`s, positive `is*`/`has*` booleans, leaf error sovereignty, enums/`byteenum`, SQL repos — `CG-GAP-xx`), re-run thin ledger checks, and loop cumulative-context Delta Plans back to the **same executor instance** across `2-3+` rounds (`GREEN` vs `DELTA_PLAN_LOOP` vs `ESCALATED_MAX_ROUNDS`).
+ | Zero `GAP-xx`, zero `CG-GAP-xx`, zero `UI-GAP-xx` (Playwright PNGs verified when UI task) | **`GREEN`** (`## Audit Verdict — PASS`) | Emit `GREEN` card + `Coding Guideline Compliance Audit` + `UI/UX Visual Verification Notes (Playwright)` + hidden `<!-- agm:loop-verdict-json ... -->`, run `agm handoff complete ... --status passed`, archive plan to `.ai-memory/plans/completed/`, **END LOOP**. |
+ | Any functional, coding-guideline, or Playwright UI/UX gap found AND `loopRound < maxRounds` | **`DELTA_PLAN_LOOP`** (`## Audit Verdict — CONTINUE`) | Author cumulative `05-delta-round-<N+1>-goal-instructions.md` (Round `1..N` ledger + exact `file:line` `GAP`/`CG-GAP`/`UI-GAP` + refactor specs + Playwright notes + **SAME Origin Return-Address Envelope**, `loopRound = N+1`); emit `CONTINUE` card + hidden JSON; dispatch FIFO back to **same `executorInstanceId`**; run `agm confirm-running`; **YIELD** (loops 2–3+ rounds until `GREEN`). |
+ | Gaps remain AND `loopRound >= maxRounds` (default `3`) | **`ESCALATED_MAX_ROUNDS`** (`## Audit Verdict — FAIL`) | Hard anti-infinite-loop stop; emit `FAIL` card with exact unresolved `GAP`/`CG-GAP`/`UI-GAP` items + hidden JSON; run `agm handoff complete ... --status failed`; **STOP FOR HUMAN REVIEW**. |
+ # 2. Preview & live non-cancelling FIFO dispatch (standard, --new/--pin/--unpin, or compact-combine)
+ # Optional conversation flags: --new (creates <folder-slug>-run, never "project-run"), --pin / --unpin (idempotent annotations/<cid>.pbtxt)
+ # Reuse ladder without --new: Pinned root chat -> Active/Latest root chat -> Auto-Create <folder-slug>-run
+ # Live running/queued snapshot: agm instance rp [<instance>] --json | MCP: agm_instance_running_prompts, agm_pin_conversation
+ # Compact / triple-source combine (preserve Return-Address!):
+   --write-compact-file \
+ ## 7. V10.3 Deep Phase 3 Verification — Actual Code, Playwright UI, Coding Guidelines & Cumulative Multi-Round Delta Loop
+ 1. **Actual-Code vs. Task-Assumption Check (`GAP-xx`):** Never trust executor summaries alone. Read real `HEAD` code (`gitmap cat`, `gitmap aum search`) and verify edge cases, wiring, error paths, and CLI/API/MCP contracts match what the task genuinely needed.
+ 2. **Playwright Live UI Inspection & Notes (`UI-GAP-xx`, Mandatory for ALL UI Tasks):** Open affected routes/modals/menus via Playwright (`1440x900` desktop & `390x844` mobile, dark & light), check console/network errors and horizontal overflow, **visually inspect EVERY `.png` screenshot via `read_file`**, and write explicit `UI/UX Visual Verification Notes (Playwright)`. Any visual bug or needed UI/UX improvement triggers a Delta Round back to the executor.
+ 3. **Coding-Guideline Compliance Audit (`CG-GAP-xx`):** Run `gitmap lines --max 300 -r <touched>` (`.tsx <= 100L`), `05-guideline-autofixer.py --check-only`, and `check-design-system.py` (when UI), AND directly inspect touched code for: `<= 15L` functions (`<= 8L` pref), simplified `if/else`, **zero nested `if`s**, positive `is*`/`has*` booleans only, leaf error sovereignty (`*AppError`/`Result[T]`, zero `_ = err`/`os.Exit`), constants/`byteenum`, SQL repo isolation, LF, repo-relative paths, and zero secrets. Output a scored `PASS`/`FAIL` table with exact `file:line` violations.
+ 4. **Cumulative-Context Multi-Round Delta Loop (`2-3+` Rounds, Same Executor):** Every Delta Round (`05-delta-round-2-goal-instructions.md`, `06-delta-round-3-goal-instructions.md`) MUST return to the **same `executorInstanceId`** with **more context than the prior round**:
+    - **Round Ledger (`Round 1..N`):** prior SHAs, resolved `PASS` items (do not regress!), remaining/new failures.
+    - **Exact `GAP-xx` + `CG-GAP-xx` + `UI-GAP-xx`:** exact `file:line`, screenshot path, guideline violated, and concrete refactor/fix spec.
+    - **Executor Pre-Return Checklist:** `<headSha>`, `git diff --name-only`, `gitmap lines --max 300`, coding-guideline self-check, Playwright screenshots/URL (if UI), and per-gap `RESOLVED`/`REMAINING` status.
+ ### Low-Tier Blueprint Rule (Mandatory for Hydrogen Low / Flash Models)
+ A primary goal of planning is making every step executable by a low-tier model **with zero guessing**. Every spec section and step-map row MUST name:
+ 1. Exact repo-relative path + verified `file:line` range on current `HEAD` (never guessed).
+ 2. Exact symbol, function, route, table, flag, or selector.
+ 3. Verbatim `BEFORE` anchor (3–10 lines) + complete `AFTER` replacement (no vague `"update X"` / `"improve Y"` / `"TBD"`).
+ 4. Edge cases, error wrapper, file/function cap (`<=300L`, `.tsx<=100L`, `<=15L` func, zero nested `if`s, `is*`/`has*` booleans), and single disjoint owner.
+ 5. One exact verification command with expected exit `0` / assertion.
+ **Anti-Thin-Plan Gate:** Spec and wave files for multi-file tasks must NEVER be thin `16L–60L` summaries. Target modular `120–195L` files with complete `BEFORE`/`AFTER` blueprints and zero placeholders (`[N]`, `TBD`, `"same as above"`).
```
