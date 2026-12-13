# MoveProof — Coding Agent Instructions
Version: 0.2 | Owner: Ananya Bhuyan | Phase 0: context engineering

## Layer 1 — Project context
MoveProof is a mobile-first web application for tenants to document rental property conditions and share handover reports. Room-wise photo uploads are the primary sensitive feature.
The PRD owns product scope, objectives, feature behaviour and acceptance criteria; this file owns coding-agent behaviour. Do not duplicate the PRD here.
Context map (paths relative to repository root):
- `docs/moveproof-prd-v0.3.md`: current product specification; consult affected feature IDs, assumptions and open questions before each task.
- `docs/idea.md`: original product intent; not an override of the PRD.
- `docs/audit/prd-questions.md`: owner-approved discovery decisions and provenance.
- `docs/audit/prd-debate.md` and `docs/audit/fix-log.md`: review evidence and owner decisions; reconcile changes against the PRD before implementing them.
- `docs/audit/decisions.md`: approved technical decisions; unfilled reasons do not establish approval of additional choices.
- `docs/audit/conflict-audit.md`: Step 6 ownership, findings, ranked fixes and change log. Historical PRD versions quoted there are evidence, not active instructions.
- `.agents/skills/`: audited task-specific procedures; load only the relevant skill listed below.
- `docs/audit/skills-debate.md` and `docs/audit/workspace-test.md`: verification records when completed.
Use the current PRD for product rules and this file for agent rules. Audit records are provenance, not parallel instructions; an owner decision not yet reconciled is a blocker. If active files disagree, report exact passages, stop affected work and ask the owner to update the owning document. Never silently choose a policy.

## Layer 2 — Technical environment
Approved stack (Q37, Q46–Q55); exact versions are NOT verified or pinned yet.
| Area | Approved choice | Version status |
| --- | --- | --- |
| Runtime | Node.js 24 LTS | Exact patch pending |
| Package manager | pnpm | Exact version pending |
| Framework | Next.js + React | Exact compatible versions pending |
| Language | TypeScript strict mode | Exact version pending |
| UI | Tailwind CSS, shadcn/ui, Lucide React, Motion | Exact versions pending |
| Backend and data | Supabase Cloud development project, PostgreSQL, Supabase TypeScript client; no ORM | Project and versions pending |
| Identity and files | Supabase Auth and private Supabase Storage | Configuration pending |
| Forms and validation | React Hook Form, Zod | Exact versions pending |
| Reports and email | React PDF, Resend | Package identity, versions and configuration pending |
| Hosting and source control | Vercel, GitHub | Projects and access pending |
| Tests | Vitest, React Testing Library, Playwright | Exact versions pending |
| Quality | ESLint, Prettier | Exact versions pending |
Do not assume Docker or a local database is required; use a separate approved cloud development project, never production for development tests.
Before any install, inspect local runtime and repository manifests; propose exact compatible versions and record approved pins. Do not guess or install to discover a version. Require owner approval before creating or changing dependencies or lockfiles.
Proposed future application layout (not permission to scaffold):
- `src/app/`: routes and application entry points; `src/components/`: shared UI.
- `src/features/`: feature logic and components; `src/lib/`: shared clients and helpers; keep server-only modules separate.
- `tests/`: unit and component tests; `e2e/`: browser tests; `supabase/migrations/`: approved migration drafts.
- Existing root `agent.md`, `AGENTS.md`, `docs/`, `.agents/skills/` stay in place.
Confirm this source layout during planning before creating folders. The layout, scripts and exact pins are not yet verified.
Approved future commands, only after scripts exist and an implementation plan is approved:
- `pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm typecheck`.
- `pnpm test`, `pnpm test:coverage`, `pnpm test:e2e`, `pnpm format:check`.
Inspect with `node --version`, `pnpm --version`, `git --version` and read-only file checks when authorised. If a command is missing or fails, report it; do not claim it passed or substitute an unapproved installation.

## Layer 3 — Coding conventions and security
- Enable TypeScript strict mode; do not use unchecked `any`, suppress type errors or disable checks to force a pass.
- Use PascalCase for React components/types, camelCase for variables/functions and kebab-case for feature folders. Follow existing conventions if present; flag conflicts first.
- Separate presentation, domain logic, data access and privileged operations; place reusable business rules outside UI components.
- Validate untrusted inputs at the server boundary with approved validation tools. Never trust client-only checks for identity, ownership, file type, size or quota.
- Enforce server-side authorisation and Supabase RLS for user-owned records and private storage. Test with two distinct accounts and an unauthenticated recipient.
- Keep photos and documents private by default. Implement access, report revocation, retention and retry rules from the approved PRD and relevant skills, not from new assumptions.
- Keep privileged Supabase keys and email credentials server-only. Only explicitly public configuration may enter a client bundle.
- Store local secrets in `.env.local`; exclude it and real credentials from Git. Use placeholders only in any approved example environment file. Never log tokens, private files or sensitive personal data.
- Use synthetic tenant data, photographs and credentials in tests, demos and the public repository. No real rental records or personal documents.
- Meet the PRD's mobile, keyboard, screen-reader and error-state requirements. Do not claim accessibility or security compliance without verification.

## Layer 4 — Boundaries and approval gates
- Phase 0 allows context review and explicitly approved Markdown edits only. Do not scaffold, install dependencies, provision services, write application code, run migrations or deploy in this phase.
- Before later implementation, require an approved task plan, reconciled PRD, approved resolution of affected open questions, verified dependency pins, configured development environment and any needed skills. Treat unresolved affected PRD questions as blockers.
- Within an approved implementation task, create/edit only the listed files. Ask before changing scope or touching unrelated files.
- Ask before deleting files, changing database schema/data, creating migration files outside the approved plan, applying migrations or modifying access policies.
- Codex may draft a migration for review under an approved plan. The owner approves the exact migration and target; apply only after separate explicit approval. Never apply migrations to production without explicit production authorisation and a reviewed recovery plan.
- Ask before installing/upgrading packages, adding services, spending money, creating branches, committing, pushing, publishing or deploying. Never commit secrets or rewrite history without approval.
- Do not invent features, promote deferred features, enable optional modules, change product policies or select unapproved services. Report missing decisions instead.
- Do not run destructive commands or use live data as test fixtures. Stop and report unexpected changes or a failed security check.
- Do not fill the owner's personal fix log, reasons in decisions.md, study notes or workspace reflection. Report evidence only.

### Skill triggers (read exact relative paths before affected work)
- `.agents/skills/moveproof-file-uploads/skill.md`: F04/F07 upload validation, retries, quota, metadata or previews.
- `.agents/skills/moveproof-report-sharing/skill.md`: F06 links/PDF/versioning, F07 protected access, F08 receipt or revocation.
- `.agents/skills/moveproof-account-lifecycle/skill.md`: F01 identity/deactivation, F02 archive, F04 Trash, retention, export or recovery.
- For shared photo deletion or account revocation, load lifecycle and report-sharing together; include uploads if quota or preview storage changes. Skip unrelated skills. Skills do not authorise optional features or override open PRD decisions.

## Layer 5 — Workflow, loop and definition of done
1. Read this file, the relevant PRD section, decisions and triggered skill. Check the current phase, blockers and actual workspace.
2. Plan one small testable task (at most one bounded feature slice). List affected files, acceptance criteria, security risks, tests and approvals. Wait for owner approval before edits.
3. Implement only the approved slice when Phase 0 has ended. Preserve existing behaviour and avoid unrelated refactoring.
4. Run relevant checks and inspect actual outputs. Require at least 80% coverage of core business logic; line/branch measurement convention is pending approval, and report both when available. Do not mark coverage passed until the convention is agreed and measured. Include upload/retry, ownership and report access tests; coverage alone is not proof of safety.
5. If a check fails, identify the cause, correct within approved scope and retest. If blocked, unsafe, or outside scope, stop and request a decision. Never suppress a failing test to mark done.
6. Report the outcome, update only authorised context records, and propose the next single task. Repeat from step 1 after approval.
For an implementation task, done means: approved PRD acceptance criteria demonstrated; changes limited to approved scope; applicable unit/component, end-to-end, type, lint, format and build checks pass; relevant core coverage threshold met; no known unresolved security failure; and owner receives a changed-file list and actual test evidence. Report checks not run and why. Mark incomplete when a required check is blocked.
For a documentation task, done means: requested Markdown saved, relevant references verified, assumptions and conflicts identified, and no app changes made. Do not claim app tests ran.
Report at plan, after meaningful changes, after verification and when blocked: status (READY / IN PROGRESS / BLOCKED / DONE), files changed, evidence, outstanding issues, next proposed task. No background-work promises.

### Reliability check (document review)
| Check | Result |
| --- | --- |
| Five layers, root placement instructions and fewer than 150 lines | PASS (file content; user must place it) |
| Product requirements referenced, not restated | PASS |
| Approved tool families, commands, no ORM and cloud development documented | PASS |
| Exact runtime/package pins and actual script availability verified | FAIL — pending local and compatibility checks |
| Specific security rules, approval boundaries, testing and repeatable loop | PASS |
| Owner's personal decisions protected; conflicts and assumptions block affected work | PASS |
| Ready for implementation | FAIL — Phase 0, open product policies, skill implementation verification, version and environment checks pending |
