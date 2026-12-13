# MoveProof · Step 6 conflict audit

**Date:** 14 December 2026 · **Owner:** Ananya Bhuyan · **Phase:** 0 — Context engineering

**Inputs reviewed:** `docs/moveproof-prd-v0.2.md` (501 lines, original draft), root `agent.md` v0.1, `AGENTS.md`, `docs/audit/prd-questions.md`, `docs/audit/prd-debate.md`, and the Step 5 decisions worksheet. The two fix-log choices were read from the owner's displayed VS Code screenshot, not a separately supplied Markdown file. The actual current local VS Code files and any personal reasons added to the decisions worksheet have not been independently inspected. The audit applies to the supplied versions. Quotations below are historical evidence, not active instructions.

## 1. Audit prompt used

Act as a senior context engineer. Compare PRD v0.2 and agent.md v0.1, using the approved discovery/configuration decisions and fix log as provenance. Identify contradictory rules, duplicated or misplaced instructions, missing ownership, stale references and unnecessary repetition. Quote the affected text and identify the owning document. Rank fixes by severity and produce a change log. The PRD owns the product and objectives; agent.md owns coding-agent behaviour and exact technical execution configuration. Preserve all approved priorities and product constraints. Do not guess versions, promote assumptions into decisions, invent features, write app code or fill personal assessment notes. Produce the revised PRD v0.3 and root agent.md, keep agent.md under 150 lines, update the Codex entry point if needed and explicitly identify remaining blockers.

## 2. Ownership rule and table

**The PRD owns what the product is, its objectives, user-visible behaviour, scope and acceptance criteria. `agent.md` owns how the coding agent works, the execution environment, commands, coding rules, approval gates and definition of done.** Other files record provenance or provide specialised procedures; they must not silently override active rules. When an actual conflict remains, stop affected work until the owner updates the owning document.

| Topic | Canonical owner | Other files may contain |
| --- | --- | --- |
| Product goals, scope, priorities, journeys, screens | PRD §§1–3 | A short project summary and PRD reference in agent.md |
| File formats, limits, room completion, capture labels, retries and retention | PRD F03–F04, §§4–5 | Agent and skills may reference the applicable feature and implement its rules |
| Archive eligibility, comparisons, report versions and sharing | PRD F02/F05/F06, §3.5 | Fix log and debate retain decision history |
| Privacy, permissions, accessibility and measurable product outcomes | PRD §§3.5–4 | Agent owns implementation safeguards and tests |
| High-level architecture and single launch platform | PRD §4.3 | Agent owns detailed tooling configuration |
| Exact runtime/dependencies, approved scripts and source layout | agent.md Layer 2 | decisions.md records owner selection and verification evidence |
| Code conventions, validation, secrets, RLS enforcement | agent.md Layer 3 | PRD owns externally observable security requirements, not coding recipes |
| Git, migration approvals, dependencies, spending and scope gates | agent.md Layer 4 | decisions.md records reasons and choices |
| Plan, task size, tests, 80% core-logic coverage and completion reporting | agent.md Layer 5 | PRD defines the feature acceptance criteria and product metrics |
| Sensitive task procedures and load/skip rules | `.agents/skills/` (Step 7 pending) | agent.md will own the trigger map; skills reference PRD rules |
| Original intent, questions, debate and personal decisions | `docs/idea.md`, `docs/audit/` | Historical evidence; reconcile changes into the current owning file |
| Codex entry point | `AGENTS.md` | Directs Codex to root agent.md; contains no independent product policies |

## 3. Findings ranked by severity

Severity: Critical = risk of unauthorised access, destructive change or unsafe agent execution; High = materially wrong user behaviour or build scope; Medium = ambiguity, duplication or incomplete verification; Low = navigation/reference maintenance. A resolved documentation finding does not demonstrate a working application.

### C01 — High · Archived reports contradict the fix-log decision

**Evidence:** PRD v0.2 F02: “Issuing a fresh link requires an active property.” A18: “Require restoration before new drafts or new links.” The displayed fix log says “Allow tenants to generate new sharing links for existing reports without reopening the property.”

**Effect:** A tenant with a new active home cannot re-share an earlier report after link expiry. The agent would follow the wrong product rule even though the fix log records a change.

**Resolution:** PRD owns this rule. v0.3 F02/F06, user flows, S13–S14/S20, permissions, A18, O04 and E18 now allow an authorised owner to issue a new link for an available, unchanged archived version. No restoration or second active home. Expired/revoked links remain invalid; withdrawn/erased versions are ineligible. The archive deadline takes precedence over link lifetime. Existing content and receipts remain unchanged. Preserve the debate as historical evidence.

**Acceptance evidence:** E18 and F06 Done when define a future test: archive A, create active B, expire A's link, issue a new eligible link and verify A stays archived, B stays active and old access fails. No test has been executed. **Document status: resolved**, subject to owner validating the displayed fix-log choice.

### C02 — High · Photo pairing contradicts the fix-log decision

**Evidence:** v0.2 F05: “Under A09 the tenant picks one earlier and one current image from the same room.” A09: “Let tenants manually pair one photo from each phase in the same room.” Displayed fix log: “Let the system suggest matching photographs, but allow users to review and confirm them.”

**Effect:** A manual-only workflow ignores the recorded preference; adding unapproved AI would also conflict with §3.1: “No AI runs inside the product.”

**Resolution:** PRD F05, F05 flow, S11, A09 and O04 specify suggestions with explicit tenant confirmation, manual selection/replacement and unmatched photos supported. The proposed non-AI candidate approach uses the same room; ranking and default view are still open. No AI damage detection, automated liability findings or auto-confirmed pair. This is a deliberately limited interpretation, not approval for an image-recognition service.

**Acceptance evidence:** F05 Done when covers unconfirmed suggestions, manual replacement, consistent paired views and a standalone move-out photo. **Document status: resolved for desired behaviour; implementation method open.**

### C03 — Critical · Sharing must not bypass privacy or deletion gates

**Evidence:** v0.2 §3.5: “Account deactivation takes priority over sharing. Revocation or expiry takes priority over a valid verification code.” F04 R01: “Revoke all affected links before the photo enters Trash.” Agent Layer 3: “Enforce server-side authorisation and Supabase RLS for user-owned records and private storage.”

**Effect:** C01 must not permit an archive to bypass deletion, revoked file references, recipient verification or content immutability. Existing requirements are complementary, not a contradiction.

**Resolution:** Keep access eligibility and deletion precedence in PRD, including §3.5 and §4.1. Keep RLS and server-side enforcement in agent.md. A replacement link is new, not reactivation, and cannot publish an unavailable version. Do not treat retention rules or exact backup deletion procedures as verified.

**Acceptance evidence:** F04/F06 and E04, E06–E07, E16, E18. **Document status: boundary clarified; O05/O06/O08 remain release blockers.**

### C04 — High · Stale context map and parallel instruction sources

**Evidence:** agent.md v0.1 Layer 1 points to “docs/moveproof-prd-v0.2.md”. PRD v0.2 §4.3 states “The planned root `agent.md` and `.agents/skills/` belong to later steps.”

**Effect:** Removing v0.2 without changing the pointer prevents Codex from locating the active PRD. Treating debate/notes as a parallel current specification creates competing policies.

**Resolution:** Agent v0.2 points to `docs/moveproof-prd-v0.3.md`; PRD §4.3 references the root instructions, technical decisions and conflict audit. Keep historical audit quotes, but identify them as provenance. Update AGENTS.md as a short entry point. Step 7 skills are still pending, not falsely described as available.

**Document status: resolved in delivered files; local placement unverified.**

### C05 — Medium · Duplicate detailed technology inventory

**Evidence:** PRD §4.3 lists Next.js, React, TypeScript, Tailwind, shadcn/ui, Lucide, Motion, forms, validation, Supabase, PDF, email, hosting and tests. Agent Layer 2 has the complete stack and version status as well.

**Effect:** Duplicated lists can drift when dependencies change, and add unnecessary context for the agent.

**Resolution:** Retain the product-level platform and architecture in PRD §4.3 (the assignment requires technology choices). Refer to agent.md Layer 2 for the complete approved tooling inventory, pins and commands. Preserve all Q37 tool choices there, including the later decision to use the Supabase client with no ORM. Do not duplicate exact version details in the PRD.

**Document status: resolved.**

### C06 — Medium · Product security and implementation security are related, not duplicates to remove indiscriminately

**Evidence:** PRD §4.1: “Reject unauthenticated workspace operations.” Agent Layer 3: “Never trust client-only checks for identity, ownership, file type, size or quota.”

**Effect:** Removing the PRD's security criteria would remove a testable product obligation; repeating the whole permissions matrix in agent.md would add drift.

**Resolution:** Keep observable user permissions, storage privacy, access revocation, file rules and verification outcomes in PRD; retain server validation, RLS, secrets, synthetic fixtures and permission tests in agent. Specialist skills later reference these rules instead of inventing alternate limits.

**Document status: resolved ownership; implementation verification pending.**

### C07 — Critical · Implementation readiness is not established

**Evidence:** Agent Layer 2: “exact versions are NOT verified or pinned yet.” Agent Layer 4: “Phase 0 allows context review and explicitly approved Markdown edits only.” PRD v0.2 says “not ready to build” and leaves O01–O11 open.

**Effect:** Starting the app before tool versions, cost limits, private storage and applicable policies are verified would violate approvals and may expose data or create costs. Merely creating context files does not authorise implementation.

**Resolution:** Keep exact pins, runtime inspection, scripts, development project, provider configuration, spending and unresolved product choices as gates. Agent v0.2 explicitly requires resolution of affected questions before implementation. The owner must approve dependency changes and migrations. No application code, package installation, database changes, Git actions or deployment were performed.

**Document status: gate explicit; implementation BLOCKED.**

### C08 — Medium · Coverage criterion needs a measurement convention

**Evidence:** Agent Layer 5: “Require at least 80% coverage of core business logic; report line and branch coverage as a proposed measurement convention until confirmed.” PRD §1.3 describes product upload and report success rates, not source-code coverage.

**Effect:** An agent might confuse 99% upload success with code coverage, or declare a coverage pass on an unapproved denominator.

**Resolution:** Agent owns the 80% threshold and test execution. v0.2 prohibits a coverage pass until measurement convention is agreed and measured, while retaining the approved tools and proposed line/branch reporting. PRD retains product performance targets. The actual list of core modules is to be approved with the implementation plan.

**Document status: boundary resolved, measurement pending.**

### C09 — Medium · Personal decision evidence cannot be manufactured

**Evidence:** Step 5 worksheet says “Write your own reason in the last column for each row before submission.” Agent Layer 4: “Do not fill the owner's personal fix log, reasons in decisions.md, study notes or workspace reflection.”

**Effect:** A screenshot of a file's location does not verify personal reasons or authorship. The assignment requires these personal sections to be the owner's own work.

**Resolution:** Do not alter decisions.md, fix-log.md or my-notes.md. Apply the displayed product decisions as requested during the context audit, not as a claim of personal authorship. Owner must review and write their own explanations before submission. Exact version verification remains pending in the decisions worksheet.

**Document status: personal work remains the owner's responsibility.**

## 4. Gap and duplication disposition

| Gap or duplication | Action | State |
| --- | --- | --- |
| Archive reissue and pairing decisions not reconciled | Update all affected product sections, including screens, acceptance and edge cases | Revised |
| Detailed tooling in two active files | Keep detailed list in agent, concise architecture in PRD | Reduced |
| Product vs engineering security | Keep distinct product tests and enforcement instructions | Ownership clarified |
| Historical PRD links | Active pointer updated; audit evidence retained | Revised |
| Unverified runtime/dependencies, scripts, provider limits and budget | Leave as gates; do not fabricate exact versions | Open |
| Unresolved retention, report gaps, OTP rules, quota, preview handling and candidate ranking | Preserve relevant assumptions and O01–O11 | Open |
| Sensitive upload skill and triggers | Step 7; no nonexistent skill is loaded | Pending |
| Personal reasons, reflection, notes and local file verification | Owner completes/validates | Pending |

## 5. Change log

| File | Before → after | Findings |
| --- | --- | --- |
| `docs/moveproof-prd-v0.3.md` | v0.2 → v0.3; archive links, candidate suggestions, sharing eligibility, flows, screens, permissions, Done when, assumptions and edge cases reconciled; architecture/agent ownership clarified | C01–C06 |
| `agent.md` | v0.1 → v0.2; active PRD pointer, provenance precedence, open-question gates and coverage measurement clarified. Approved stack and approvals unchanged | C04–C08 |
| `AGENTS.md` | Short root entry point updated; directs Codex to canonical instructions and Phase 0 restrictions | C04, C07 |
| `docs/audit/conflict-audit.md` | New audit prompt, ownership table, severity-ranked findings, gaps, changes and verdict | All |
| Prior debate, discovery questions, fix log and decisions | No edits. Retain evidence and owner-authored records | C01, C02, C09 |

## 6. Verification and verdict

- Five PRD layers retained; F01–F10 priorities remain six Must Have, two Should Have, two Later. No extra paid features or AI capability added.
- PRD v0.3 retains 18 passing document checks and two unresolved checks; do not claim build readiness.
- Agent instructions contain five layers and are below 150 lines; the active PRD path is v0.3.
- Archive re-sharing and photo suggestion rules are reconciled in feature descriptions, assumptions, user flows, screens and acceptance tests. Still require owner review of the fix-log decisions and the proposed non-AI candidate method.
- No actual tests, compatibility checks, cost analysis or live provider configuration were performed. Local files may differ from the supplied versions.

**Verdict:** Step 6 draft deliverables ready to place in the workspace and review. Proceed to Step 7 skills authoring, not app development. Build status remains **BLOCKED** by Phase 0, applicable open decisions, verified pins/environment, approved budget where needed and skills verification. Keep the owner’s own reasons and notes separate from AI drafts.
