# MoveProof — Step 7 skills debate

Status: simulated five-person review of draft procedures against PRD v0.3 and Step 6 agent.md. The draft passages below are recorded as pre-revision candidates, not active instructions. No application tests were run.

## Lean skill inventory and exact PRD evidence

| Skill path (relative to root) | Purpose and trigger | Exact PRD passage |
| --- | --- | --- |
| `.agents/skills/moveproof-file-uploads/skill.md` | Private upload, retry, validation and previews | F04: “Keep successful files, show a state for each pending file and automatically retry unfinished transfers on reconnect. Allow manual retry.” |
| `.agents/skills/moveproof-report-sharing/skill.md` | Reports, links, protected files, receipt and revocation | F07: “Require the intended recipient’s email before issuing access to a selected file. Verify a code sent to that email before serving the file from the web report or PDF.” |
| `.agents/skills/moveproof-account-lifecycle/skill.md` | Authentication, archive, deletion and recovery | F01: “Offer export before deletion, verify identity, ask for explicit confirmation, deactivate and revoke all links immediately. Allow verified recovery for 30 days.” |

Three procedures are sufficient for this draft; do not add generic UI, routing, styling, comparison-only or setup skills. F07 and F08 remain Should Have. No skill authorises release of those modules.

## Debate transcript (simulated, not actual participants)

### D01 · Mira Sen — Product Manager · High
**Draft passage challenged** (`moveproof-report-sharing/skill.md`): “Publish a new version only after tenant review and successful generation.”
**Objection:** F06/Q29: avoid losing acknowledgement history; F07/F08 are optional, not automatic.
**Concrete fix in revised skill:** “Publish a new version only after tenant review and successful generation. Preserve earlier versions and their own receipt state; retry a failed generation without creating a second version for the same logical action. Do not auto-email reports.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D02 · Dev Rao — Sceptical Engineer · Critical
**Draft passage challenged** (`moveproof-file-uploads/skill.md`): “On reconnect, retry the files not confirmed by the phone.”
**Objection:** E15: six confirmations can mean seven actual saves. Reconcile at the server first; test exactly ten records.
**Concrete fix in revised skill:** “On reconnect, resume unfinished selections if the sources remain available. Allow manual retry without racing the automatic path into two saves.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D03 · Nisha Paul — Context Engineer · High
**Draft passage challenged** (`moveproof-account-lifecycle/skill.md`): “Apply a new five-year retention period every time a property is archived.”
**Objection:** A18 remains a proposal. The skill cannot override the PRD or turn assumptions into instructions.
**Concrete fix in revised skill:** “Do not choose a re-archive deadline, backup erasure policy or notice schedule without resolving O08/O07.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D04 · Farah Khan — Trust and Security Reviewer · Critical
**Draft passage challenged** (`moveproof-report-sharing/skill.md`): “Verify the email code before serving the attachment.”
**Objection:** E06–E07: verification without revocation and purpose checks would expose private files.
**Concrete fix in revised skill:** “Enforce approved code lifetime, rate limits, scope and single use; recheck the parent link and eligibility at the access action.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D05 · Isha Kapoor — Tenant persona · High
**Draft passage challenged** (`moveproof-file-uploads/skill.md`): “Show an upload error if the preview fails.”
**Objection:** E20: ambiguous wording makes tenants believe a saved original was lost and upload it again.
**Concrete fix in revised skill:** “If an original saved but preview generation failed, display that distinction and retry the preview only.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D06 · Dev Rao — Sceptical Engineer · Critical
**Draft passage challenged** (`moveproof-account-lifecycle/skill.md`): “Move the photo to Trash and revoke its links.”
**Objection:** R01/E16: wrong ordering exposes deleted photos or permits a new link during deletion.
**Concrete fix in revised skill:** “Block new shares/exports, revoke affected links before moving to Trash, and stop removal if revocation fails.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

### D07 · Nisha Paul — Context Engineer · Medium
**Draft passage challenged** (`moveproof-report-sharing/skill.md`): “Load this skill for every project task.”
**Objection:** Only load for the affected sensitive operation; shared deletion requires both skills, ordinary UI does not.
**Concrete fix in revised skill:** “**Skip when:** Editing private room UI or uploading an unshared file with no change to report permissions.”
**Disposition:** Applied in the documentation; any cited unapproved product rule stays conditional.

## Cross-review and final verdict

| Check | Result | Evidence |
| --- | --- | --- |
| Product scope | PASS | F04 is primary; F07/F08 remain optional; no new AI or paid feature. |
| Engineering feasibility | CONDITIONAL | Retry reconciliation, quota races and preview failures have test recipes; provider/HEIC feasibility still needs verification. |
| Context ownership and token use | PASS | Each skill has load/skip triggers, PRD basis and no override of open questions. |
| Security and privacy | PASS (document review) | Cross-tenant checks, link invalidation, OTP purpose, protected PDFs and erasure gates specified. Not verified in code. |
| User language | PASS (document review) | E15 distinguishes saved versus waiting; E20 separates preview failure from save failure. |
| Required skill shape | PASS | All have header, load/skip, ordered procedure, done checklist and example; each under 100 lines. |
| Ready to build | FAIL | Phase 0, O01–O11, exact dependency pins, provider setup and operating budget remain unresolved. |

Ranked fixes: D02/D04/D06 (critical), D01/D03/D05 (high), D07 (medium). All seven revised passages are present in the final skill files.

Final verdict: skill documents ready for workspace review, not implementation. The coding agent must report blockers and must not scaffold.
