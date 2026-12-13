# My technical decisions

Owner: Ananya Bhuyan

## Configuration questions and approved answers

The answers below record the owner's confirmed selections from Q46–Q55 and earlier Q37. Write your own reason in the last column for each row before submission. Do not submit this worksheet with blank reasons. Exact versions and environment checks are still pending.

| Question | My approved answer | My reason (write in my own words) |
| --- | --- | --- |
| Q46. Which Node.js version and package manager? | Node.js 24 LTS and pnpm; exact versions pending verification. | |
| Q47. Where will the development database run? | Separate Supabase Cloud development project, PostgreSQL; no Docker required for this approach. | |
| Q48. What permissions should Codex have? | Strict approval workflow; edits only within an approved task; ask before destructive or external actions. | |
| Q49a. Which testing and code-quality tools? | Vitest, React Testing Library, Playwright, ESLint, Prettier. | |
| Q49b. What coverage is required, and why only core logic? | Minimum 80% core business logic, including upload retries, permissions and report access. | |
| Q50a. Which framework, TypeScript settings and ORM? | Next.js + React; TypeScript strict mode (Q37); Supabase TypeScript client; no ORM. | |
| Q50b. Who prepares and applies migrations? | Codex may draft for review; applying requires separate owner approval. | |
| Q51. What Git actions may Codex perform? | Edit approved files; ask before commits, branch changes or pushes. | |
| Q52. When must a plan be approved and how large may a task be? | Owner approves a plan first; one small testable task or bounded feature slice at a time. | |
| Q53. Which development commands are approved? | pnpm dev, build, lint, typecheck, test, test:coverage, test:e2e, format:check; only when scripts exist and work is authorised. | |
| Q54. How are secrets and private data handled? | .env.local for local credentials; no committed secrets; private storage, server-side access checks and RLS; synthetic development data; no privileged client credentials. | |
| Q55. How are dependencies and agent work controlled? | Verify exact versions before installing; ask before package changes and deletion; no invented features; test, report and stop on conflicts. | |

## Verification still required

| Item | Verified value / owner approval |
| --- | --- |
| Installed Node.js version | Pending |
| Installed pnpm version | Pending |
| Exact approved dependency pins and compatibility | Pending |
| Supabase development project and PostgreSQL version | Pending |
| Approved source folder layout | Pending |
| Actual scripts and core coverage measurement convention | Pending |

No application code or configuration has been created in this step. Complete the reasons yourself and record the verified values when available. Never record actual secret values in this file.
