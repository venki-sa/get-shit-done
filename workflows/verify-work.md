<purpose>
Validate built features through conversational testing with persistent state. Creates UAT.md that tracks test progress, survives /clear, and feeds gaps into /gsd:plan-phase --gaps.

User tests, Claude records. One test at a time. Plain text responses.
</purpose>

<philosophy>
**Show expected, ask if reality matches.**

Claude presents what SHOULD happen. User confirms or describes what's different.
- "yes" / "y" / "next" / empty → pass
- Anything else → logged as issue, severity inferred

No Pass/Fail buttons. No severity questions. Just: "Here's what should happen. Does it?"
</philosophy>

<template>
@/Users/venki/.claude/get-shit-done/templates/UAT.md
</template>

<process>

<step name="initialize" priority="first">
If $ARGUMENTS contains a phase number, load context:

```bash
INIT=$(node "/Users/venki/.claude/get-shit-done/bin/gsd-tools.cjs" init verify-work "${PHASE_ARG}")
if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi
```

Parse JSON for: `planner_model`, `checker_model`, `commit_docs`, `phase_found`, `phase_dir`, `phase_number`, `phase_name`, `has_verification`.
</step>

<step name="check_active_session">
**First: Check for active UAT sessions**

```bash
find .planning/phases -name "*-UAT.md" -type f 2>/dev/null | head -5
```

**If active sessions exist AND no $ARGUMENTS provided:**

Read each file's frontmatter (status, phase) and Current Test section.

Display inline:

```
## Active UAT Sessions

| # | Phase | Status | Current Test | Progress |
|---|-------|--------|--------------|----------|
| 1 | 04-comments | testing | 3. Reply to Comment | 2/6 |
| 2 | 05-auth | testing | 1. Login Form | 0/4 |

Reply with a number to resume, or provide a phase number to start new.
```

Wait for user response.

- If user replies with number (1, 2) → Load that file, go to `resume_from_file`
- If user replies with phase number → Treat as new session, go to `create_uat_file`

**If active sessions exist AND $ARGUMENTS provided:**

Check if session exists for that phase. If yes, offer to resume or restart.
If no, continue to `create_uat_file`.

**If no active sessions AND no $ARGUMENTS:**

```
No active UAT sessions.

Provide a phase number to start testing (e.g., /gsd:verify-work 4)
```

**If no active sessions AND $ARGUMENTS provided:**

Continue to `create_uat_file`.
</step>

<step name="find_summaries">
**Find what to test:**

Use `phase_dir` from init (or run init if not already done).

```bash
ls "$phase_dir"/*-SUMMARY.md 2>/dev/null
```

Read each SUMMARY.md to extract testable deliverables.
</step>

<step name="stub_scan">
**Scan for stubs and placeholder wiring before UAT:**

```bash
# Scan for common stub patterns in modified files from SUMMARY.md
grep -rn '={?\[\]}' --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" src/ packages/ 2>/dev/null | grep -v node_modules | grep -v __tests__ | head -20
grep -rn '"not available"\|"coming soon"\|"placeholder"\|// STUB\|// TODO\|// FIXME' --include="*.ts" --include="*.tsx" src/ packages/ 2>/dev/null | grep -v node_modules | head -20
```

If stubs found, **prepend a stub verification test** to the test list:
- name: "Stub/Placeholder Audit"
- expected: "No hardcoded empty arrays, null props, or placeholder text in shipped components. All component props receive real data from stores or API responses. Run the grep commands above — expect zero results."

This catches the class of bugs where components are built but never wired to real data.
</step>

<step name="extract_tests">
**Extract testable deliverables from SUMMARY.md:**

Parse for:
1. **Accomplishments** - Features/functionality added
2. **User-facing changes** - UI, workflows, interactions

Focus on USER-OBSERVABLE outcomes, not implementation details.

For each deliverable, create a test:
- name: Brief test name
- expected: What the user should see/experience (specific, observable)

Examples:
- Accomplishment: "Added comment threading with infinite nesting"
  → Test: "Reply to a Comment"
  → Expected: "Clicking Reply opens inline composer below comment. Submitting shows reply nested under parent with visual indentation."

Skip internal/non-observable items (refactors, type changes, etc.).

**Cold-start smoke test injection:**

After extracting tests from SUMMARYs, scan the SUMMARY files for modified/created file paths. If ANY path matches these patterns:

`server.ts`, `server.js`, `app.ts`, `app.js`, `index.ts`, `index.js`, `main.ts`, `main.js`, `database/*`, `db/*`, `seed/*`, `seeds/*`, `migrations/*`, `startup*`, `docker-compose*`, `Dockerfile*`

Then **prepend** this test to the test list:

- name: "Cold Start Smoke Test"
- expected: "Kill any running server/service. Clear ephemeral state (temp DBs, caches, lock files). Start the application from scratch. Server boots without errors, any seed/migration completes, and a primary query (health check, homepage load, or basic API call) returns live data."

This catches bugs that only manifest on fresh start — race conditions in startup sequences, silent seed failures, missing environment setup — which pass against warm state but break in production.

**External dependency check injection:**

After the cold-start test, scan SUMMARY files for references to external tools or services (e.g., `LibreOffice`, `Pandoc`, `OnlyOffice`, `Puppeteer`, `Chrome`, `Docker`, `Redis`, `PostgreSQL`). For each detected dependency, prepend an environment test:

- name: "Environment: {dependency}"
- expected: "Verify {dependency} is available on this machine. Run the detection command (e.g., `which pandoc`, `ls /Applications/LibreOffice.app`). If not installed, verify the application has a fallback path that doesn't crash."

This catches missing-dependency failures where code assumes external tools exist without fallbacks.

**Data-flow wiring test injection:**

After extracting feature tests, scan SUMMARY frontmatter for `provides` and `key-files` to generate
data-flow tests that verify components are WIRED to real data, not just existing.

```bash
# Extract provides and key-files from SUMMARY frontmatter
for summary in ${PHASE_DIR}/*-SUMMARY.md; do
  grep -A5 "^provides:" "$summary" 2>/dev/null
  grep -A5 "^key-files:" "$summary" 2>/dev/null
done
```

For each `provides` entry that implies a data source (API endpoint, store, service), trace forward
to the consumer by grepping for imports/fetch calls:

```bash
# Example: SUMMARY says provides: /api/documents endpoint
# Check if any component actually fetches from it
grep -r "fetch.*api/documents\|axios.*api/documents\|useQuery.*documents" src/ --include="*.ts" --include="*.tsx" 2>/dev/null | head -5
```

Generate data-flow tests for detected provider→consumer pairs:

- name: "Data Flow: {provider} → {consumer}"
- expected: "Trigger the flow that loads data from {provider}. Verify: (1) {consumer} shows REAL data, not empty state or placeholder text. (2) Changing data at the source is reflected in the consumer. (3) Error states show meaningful messages, not blank screens."

**When to inject these tests:**
- SUMMARY provides an API endpoint AND a UI component exists that should consume it
- SUMMARY provides a data store/hook AND a component renders data from it
- SUMMARY provides a service AND another component/route depends on its output

**When to skip:**
- Pure backend phases with no UI consumers yet
- Infrastructure/config phases with no data flow
- Phase creates the provider but consumer is in a later phase (integration tests handle this)

Append data-flow tests AFTER the feature tests but BEFORE the integration tests.

This catches the class of bugs where components exist but render `[]`, `null`, or "No data" because
the fetch call was never added, the API response is never stored in state, or the state is never
passed as props to the rendering component.
</step>

<step name="discussion_log_tests">
**Inject positive verification tests from DISCUSSION-LOG.md (if exists):**

```bash
DISCUSSION_LOG=$(ls ${PHASE_DIR}/*-DISCUSSION-LOG.md 2>/dev/null | head -1)
```

**Skip if:** No DISCUSSION-LOG.md exists for this phase.

**Purpose:** The discussion log captures the user's SELECTED options from discuss-phase — specific
choices like "Heavy equation complexity with nested fractions" or "Card-based layout with infinite scroll".
These selections are stronger verification signals than SUMMARY accomplishments because they represent
what the user explicitly asked for, not what the executor claims it built.

**Extraction process:**

1. Parse the discussion log for selected options:
```bash
# Extract all selected options — lines with ✓ or **SELECTED** marker
grep -E '✓|\*\*SELECTED\*\*' "$DISCUSSION_LOG" 2>/dev/null
```

2. For each selected option, also extract:
   - The question/area it belongs to (the `## Area` or `### Q` header above it)
   - The option label and description

3. **Generate verification tests** from selected options:

For each selected option that describes a user-observable behavior or capability:
- name: "Discussion Choice: {area} — {option label}"
- expected: "The implementation should reflect the selected approach: {option description}. Verify this specific choice is present in the built feature, not a simpler or different alternative."

**Examples:**

- Selected: "Heavy equation complexity — nested fractions in matrices, chemical formulas"
  → Test: "Discussion Choice: Equation Complexity — Heavy"
  → Expected: "Conversion handles nested fractions inside matrices and chemical formula notation. Verify with a test document containing these patterns — output preserves structure, not just inline math."

- Selected: "Card-based layout with preview thumbnails"
  → Test: "Discussion Choice: Layout — Card-based with previews"
  → Expected: "Documents display as cards with visible preview thumbnails, not as a flat list or table."

**What to skip:**
- Technical implementation choices that aren't user-observable (e.g., "use Redis for caching")
- Claude's Discretion items (Claude chose these, not the user)
- Deferred ideas (explicitly out of scope)

**Ordering:** Append discussion-derived tests AFTER data-flow tests but BEFORE cross-phase integration tests. These are higher-signal tests that verify the user's explicit intent was honored.
</step>

<step name="cross_phase_integration">
**Check cross-phase data flow (phases 2+ only):**

Skip this step if this is Phase 1 or the first phase in the milestone.

```bash
# Find prior phases' SUMMARY files
PRIOR_SUMMARIES=$(find .planning/phases/ -name "*-SUMMARY.md" -type f 2>/dev/null | sort)
CURRENT_PHASE_NUM="${PHASE_NUMBER%%.*}"  # Strip decimal if gap-closure phase
```

If prior phases exist, spawn the integration checker to find broken seams:

```
Task(
  subagent_type="gsd-integration-checker",
  description="Check cross-phase integration for Phase ${PHASE_NUMBER}",
  prompt="
    <files_to_read>
    - .planning/ROADMAP.md
    - .planning/STATE.md
    - ${PHASE_DIR}/*-SUMMARY.md (current phase)
    - All prior phases' SUMMARY.md files
    </files_to_read>

    <scope>
    Focus on connections TO and FROM phase ${PHASE_NUMBER} only.
    Do NOT audit the entire milestone — just check that this phase's
    artifacts properly connect to prior phases' exports and vice versa.
    </scope>

    <output>
    Return ONLY broken or missing connections as a structured list:

    ## Cross-Phase Integration Findings

    ### Broken Connections
    - from: {source file/export} (Phase X)
      to: {consumer file} (Phase Y)
      issue: {specific problem}

    ### Missing Connections
    - expected: {what should be wired}
      from: Phase X
      to: Phase Y
      reason: {why it's expected}

    ### Broken E2E Flows
    - flow: {flow name}
      broken_at: {specific step}
      reason: {what's missing}

    If all connections are healthy, return:
    ## Cross-Phase Integration: OK
    No broken or missing connections found.
    </output>
  "
)
```

**If broken connections or missing seams found**, inject integration tests into the test list:

For each broken connection:
- name: "Integration: {from} → {to}"
- expected: "{from} (Phase X) should connect to {to} (Phase Y). Verify: {specific check — e.g., 'Component fetches from API and renders response data, not empty/placeholder content'}."

For each broken E2E flow:
- name: "E2E: {flow name}"
- expected: "Complete the full {flow name} flow end-to-end. Starting from {first step}, each step should hand off to the next. Currently broken at: {broken_at} — {reason}."

Append these AFTER the phase-specific tests (so phase tests run first, integration tests follow).

This catches the class of bugs where each phase works in isolation but the seams between them are broken — e.g., Phase 2 builds an API that Phase 3's UI never calls, or Phase 1's auth exports are never checked in Phase 4's protected routes.
</step>

<step name="create_uat_file">
**Create UAT file with all tests:**

```bash
mkdir -p "$PHASE_DIR"
```

Build test list from extracted deliverables.

Create file:

```markdown
---
status: testing
phase: XX-name
source: [list of SUMMARY.md files]
started: [ISO timestamp]
updated: [ISO timestamp]
---

## Current Test
<!-- OVERWRITE each test - shows where we are -->

number: 1
name: [first test name]
expected: |
  [what user should observe]
awaiting: user response

## Tests

### 1. [Test Name]
expected: [observable behavior]
result: [pending]

### 2. [Test Name]
expected: [observable behavior]
result: [pending]

...

## Summary

total: [N]
passed: 0
issues: 0
pending: [N]
skipped: 0

## Gaps

[none yet]
```

Write to `.planning/phases/XX-name/{phase_num}-UAT.md`

Proceed to `present_test`.
</step>

<step name="present_test">
**Present current test to user:**

Read Current Test section from UAT file.

Display using checkpoint box format:

```
╔══════════════════════════════════════════════════════════════╗
║  CHECKPOINT: Verification Required                           ║
╚══════════════════════════════════════════════════════════════╝

**Test {number}: {name}**

{expected}

──────────────────────────────────────────────────────────────
→ Type "pass" or describe what's wrong
──────────────────────────────────────────────────────────────
```

Wait for user response (plain text, no AskUserQuestion).
</step>

<step name="process_response">
**Process user response and update file:**

**If response indicates pass:**
- Empty response, "yes", "y", "ok", "pass", "next", "approved", "✓"

Update Tests section:
```
### {N}. {name}
expected: {expected}
result: pass
```

**If response indicates skip:**
- "skip", "can't test", "n/a"

Update Tests section:
```
### {N}. {name}
expected: {expected}
result: skipped
reason: [user's reason if provided]
```

**If response is anything else:**
- Treat as issue description

Infer severity from description:
- Contains: crash, error, exception, fails, broken, unusable → blocker
- Contains: doesn't work, wrong, missing, can't → major
- Contains: slow, weird, off, minor, small → minor
- Contains: color, font, spacing, alignment, visual → cosmetic
- Default if unclear: major

Update Tests section:
```
### {N}. {name}
expected: {expected}
result: issue
reported: "{verbatim user response}"
severity: {inferred}
```

Append to Gaps section (structured YAML for plan-phase --gaps):
```yaml
- truth: "{expected behavior from test}"
  status: failed
  reason: "User reported: {verbatim user response}"
  severity: {inferred}
  test: {N}
  artifacts: []  # Filled by diagnosis
  missing: []    # Filled by diagnosis
```

**After any response:**

Update Summary counts.
Update frontmatter.updated timestamp.

If more tests remain → Update Current Test, go to `present_test`
If no more tests → Go to `complete_session`
</step>

<step name="resume_from_file">
**Resume testing from UAT file:**

Read the full UAT file.

Find first test with `result: [pending]`.

Announce:
```
Resuming: Phase {phase} UAT
Progress: {passed + issues + skipped}/{total}
Issues found so far: {issues count}

Continuing from Test {N}...
```

Update Current Test section with the pending test.
Proceed to `present_test`.
</step>

<step name="complete_session">
**Complete testing and commit:**

Update frontmatter:
- status: complete
- updated: [now]

Clear Current Test section:
```
## Current Test

[testing complete]
```

Commit the UAT file:
```bash
node "/Users/venki/.claude/get-shit-done/bin/gsd-tools.cjs" commit "test({phase_num}): complete UAT - {passed} passed, {issues} issues" --files ".planning/phases/XX-name/{phase_num}-UAT.md"
```

Present summary:
```
## UAT Complete: Phase {phase}

| Result | Count |
|--------|-------|
| Passed | {N}   |
| Issues | {N}   |
| Skipped| {N}   |

[If issues > 0:]
### Issues Found

[List from Issues section]
```

**If issues > 0:** Proceed to `diagnose_issues`

**If issues == 0:**
```
All tests passed. Ready to continue.

- `/gsd:plan-phase {next}` — Plan next phase
- `/gsd:execute-phase {next}` — Execute next phase
- `/gsd:ui-review {phase}` — visual quality audit (if frontend files were modified)
```
</step>

<step name="diagnose_issues">
**Diagnose root causes before planning fixes:**

```
---

{N} issues found. Diagnosing root causes...

Spawning parallel debug agents to investigate each issue.
```

- Load diagnose-issues workflow
- Follow @/Users/venki/.claude/get-shit-done/workflows/diagnose-issues.md
- Spawn parallel debug agents for each issue
- Collect root causes
- Update UAT.md with root causes
- Proceed to `plan_gap_closure`

Diagnosis runs automatically - no user prompt. Parallel agents investigate simultaneously, so overhead is minimal and fixes are more accurate.
</step>

<step name="plan_gap_closure">
**Auto-plan fixes from diagnosed gaps:**

Display:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► PLANNING FIXES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning planner for gap closure...
```

Spawn gsd-planner in --gaps mode:

```
Task(
  prompt="""
<planning_context>

**Phase:** {phase_number}
**Mode:** gap_closure

<files_to_read>
- {phase_dir}/{phase_num}-UAT.md (UAT with diagnoses)
- .planning/STATE.md (Project State)
- .planning/ROADMAP.md (Roadmap)
</files_to_read>

</planning_context>

<downstream_consumer>
Output consumed by /gsd:execute-phase
Plans must be executable prompts.
</downstream_consumer>
""",
  subagent_type="gsd-planner",
  model="{planner_model}",
  description="Plan gap fixes for Phase {phase}"
)
```

On return:
- **PLANNING COMPLETE:** Proceed to `verify_gap_plans`
- **PLANNING INCONCLUSIVE:** Report and offer manual intervention
</step>

<step name="verify_gap_plans">
**Verify fix plans with checker:**

Display:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► VERIFYING FIX PLANS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

◆ Spawning plan checker...
```

Initialize: `iteration_count = 1`

Spawn gsd-plan-checker:

```
Task(
  prompt="""
<verification_context>

**Phase:** {phase_number}
**Phase Goal:** Close diagnosed gaps from UAT

<files_to_read>
- {phase_dir}/*-PLAN.md (Plans to verify)
</files_to_read>

</verification_context>

<expected_output>
Return one of:
- ## VERIFICATION PASSED — all checks pass
- ## ISSUES FOUND — structured issue list
</expected_output>
""",
  subagent_type="gsd-plan-checker",
  model="{checker_model}",
  description="Verify Phase {phase} fix plans"
)
```

On return:
- **VERIFICATION PASSED:** Proceed to `present_ready`
- **ISSUES FOUND:** Proceed to `revision_loop`
</step>

<step name="revision_loop">
**Iterate planner ↔ checker until plans pass (max 3):**

**If iteration_count < 3:**

Display: `Sending back to planner for revision... (iteration {N}/3)`

Spawn gsd-planner with revision context:

```
Task(
  prompt="""
<revision_context>

**Phase:** {phase_number}
**Mode:** revision

<files_to_read>
- {phase_dir}/*-PLAN.md (Existing plans)
</files_to_read>

**Checker issues:**
{structured_issues_from_checker}

</revision_context>

<instructions>
Read existing PLAN.md files. Make targeted updates to address checker issues.
Do NOT replan from scratch unless issues are fundamental.
</instructions>
""",
  subagent_type="gsd-planner",
  model="{planner_model}",
  description="Revise Phase {phase} plans"
)
```

After planner returns → spawn checker again (verify_gap_plans logic)
Increment iteration_count

**If iteration_count >= 3:**

Display: `Max iterations reached. {N} issues remain.`

Offer options:
1. Force proceed (execute despite issues)
2. Provide guidance (user gives direction, retry)
3. Abandon (exit, user runs /gsd:plan-phase manually)

Wait for user response.
</step>

<step name="present_ready">
**Present completion and next steps:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GSD ► FIXES READY ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Phase {X}: {Name}** — {N} gap(s) diagnosed, {M} fix plan(s) created

| Gap | Root Cause | Fix Plan |
|-----|------------|----------|
| {truth 1} | {root_cause} | {phase}-04 |
| {truth 2} | {root_cause} | {phase}-04 |

Plans verified and ready for execution.

───────────────────────────────────────────────────────────────

## ▶ Next Up

**Execute fixes** — run fix plans

`/clear` then `/gsd:execute-phase {phase} --gaps-only`

───────────────────────────────────────────────────────────────
```
</step>

</process>

<update_rules>
**Batched writes for efficiency:**

Keep results in memory. Write to file only when:
1. **Issue found** — Preserve the problem immediately
2. **Session complete** — Final write before commit
3. **Checkpoint** — Every 5 passed tests (safety net)

| Section | Rule | When Written |
|---------|------|--------------|
| Frontmatter.status | OVERWRITE | Start, complete |
| Frontmatter.updated | OVERWRITE | On any file write |
| Current Test | OVERWRITE | On any file write |
| Tests.{N}.result | OVERWRITE | On any file write |
| Summary | OVERWRITE | On any file write |
| Gaps | APPEND | When issue found |

On context reset: File shows last checkpoint. Resume from there.
</update_rules>

<severity_inference>
**Infer severity from user's natural language:**

| User says | Infer |
|-----------|-------|
| "crashes", "error", "exception", "fails completely" | blocker |
| "doesn't work", "nothing happens", "wrong behavior" | major |
| "works but...", "slow", "weird", "minor issue" | minor |
| "color", "spacing", "alignment", "looks off" | cosmetic |

Default to **major** if unclear. User can correct if needed.

**Never ask "how severe is this?"** - just infer and move on.
</severity_inference>

<success_criteria>
- [ ] UAT file created with all tests from SUMMARY.md
- [ ] Data-flow wiring tests injected for provider→consumer pairs
- [ ] Cross-phase integration checked (phases 2+) and broken seams injected as tests
- [ ] Tests presented one at a time with expected behavior
- [ ] User responses processed as pass/issue/skip
- [ ] Severity inferred from description (never asked)
- [ ] Batched writes: on issue, every 5 passes, or completion
- [ ] Committed on completion
- [ ] If issues: parallel debug agents diagnose root causes
- [ ] If issues: gsd-planner creates fix plans (gap_closure mode)
- [ ] If issues: gsd-plan-checker verifies fix plans
- [ ] If issues: revision loop until plans pass (max 3 iterations)
- [ ] Ready for `/gsd:execute-phase --gaps-only` when complete
</success_criteria>
