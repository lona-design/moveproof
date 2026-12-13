# My study notes

## 1. Which exact PRD line would force the agent to guess if it were missing? What would it guess?

**Source:** `docs/moveproof-prd-v0.3.md` — F04

> Offer camera capture and gallery or file upload. If the camera is denied or unavailable, keep file selection available. Accept JPG, JPEG, PNG and HEIC, up to 10 MB each and 10 photos per batch. There is no ten-photo lifetime limit per room.

Without this requirement, the agent would have to guess which file formats to support, how large each photograph can be and how many photographs a user can upload at once. Different assumptions could create an inconsistent upload experience.

## 2. What are my user journey and user flow? Quote both and explain the difference in my app.

**Source:** `docs/moveproof-prd-v0.3.md` — Section 2.3

**User journey:**

> | Return at move-out | Opens the bedroom on a different phone | “Where was that old handle photo?” | Anxious | Years of unrelated photos | Show the original room record beside the new capture path. |

**Source:** `docs/moveproof-prd-v0.3.md` — Section 2.4

**User flow:**

> Choose move-in → S06 room list → S07 room → save photos via F04 → mark complete

The user journey describes what the tenant experiences, including their emotions, problems and expectations. The user flow describes the actual steps the tenant follows inside MoveProof to complete a task.

## 3. What is the exact “done when” condition for one must-have feature? How would I verify it?

**Source:** `docs/moveproof-prd-v0.3.md` — F04, Room-wise photo uploads and damage records.

> **Done when** — Each accepted format saves at the 10 MB boundary, and an invalid or oversized file is rejected. Both interruption tests E01 and E15 finish with ten selections, ten saved originals and one allowance deduction per original even when retries overlap. A fresh duplicate triggers a warning. Another tenant cannot read, change or delete a private original or preview. E04 and E16 prevent removal before revocation. A photo stays eligible for recovery for 30 days subject to the account and space rules in E12 and E17.

To verify this feature, I would test supported and unsupported files, interrupt an upload by disconnecting the internet, check for duplicate photographs, test access using another account and verify photo recovery. These tests would be performed after implementation.

## 4. Which two things did I deliberately leave out of the PRD? Where does each belong and why?

1. Coding conventions and development commands belong in `agent.md` because they explain how the agent should develop the application.
2. Detailed database implementation belongs in future technical design and approved migration files because the PRD should focus on product requirements rather than database structure.

Keeping these separate avoids making the PRD unnecessarily complicated.

## 5. What are the exact migration and Git rules in agent.md? What could go wrong for users without each rule?

**Source:** `agent.md` — Layer 4

**Migration rule:**

> Codex may draft a migration for review under an approved plan. The owner approves the exact migration and target; apply only after separate explicit approval. Never apply migrations to production without explicit production authorisation and a reviewed recovery plan.

Without this rule, the agent could accidentally change the database and affect saved property records, photographs or user accounts.

**Git rule:**

> Ask before installing/upgrading packages, adding services, spending money, creating branches, committing, pushing, publishing or deploying. Never commit secrets or rewrite history without approval.

Without this rule, the agent could publish incomplete changes or expose sensitive credentials, putting user data at risk.

## 6. Which conflict did the audit find? Which file now owns that topic and why?

**Source:** `docs/audit/conflict-audit.md` — C05

The conflict audit found that detailed technology information was repeated in both the PRD and agent.md.

The PRD now contains the high-level platform and architecture choices, while agent.md owns detailed technology configuration, versions and commands. This prevents the agent from receiving different technical instructions from two files.

## 7. When does one skill load, when does it get skipped and how would removing those rules affect token use?

**Source:** `.agents/skills/moveproof-file-uploads/skill.md`

> **Load when:** Planning or implementing F04 uploads, F07 document ingestion, photo metadata, preview generation, upload quotas or retries.

> **Skip when:** Editing ordinary UI, pairing existing images without changing storage, or working only on report viewing or account recovery.

The file upload skill should only be loaded when the agent works on relevant upload functionality. Without these rules, the agent might read unnecessary instructions during unrelated tasks, increasing token usage and context size.

## 8. Which failure does my sensitive skill handle? What does the user see at each step?

**Source:** `.agents/skills/moveproof-file-uploads/skill.md` — Example and E15.

The sensitive skill handles network interruptions during photograph uploads.

1. The tenant selects ten photographs.
2. Seven photographs reach storage, but the phone receives only six confirmations.
3. The internet connection disconnects.
4. When the connection returns, the system displays “Checking saved photos”.
5. The system identifies the seven photographs already saved and retries only the remaining three.
6. The tenant sees ten successfully saved photographs without duplicates.

This prevents unnecessary uploads and protects previously saved photographs.

## 9. Why does agent.md belong at the project root instead of inside docs?

The agent.md file contains instructions that apply to the entire project, not just product documentation.

In MoveProof, the root `AGENTS.md` acts as the Codex entry point and directs it to `agent.md`. This helps Codex locate the project rules before planning or making changes.

## 10. In the tailor shop analogy, what represents the customer's order, the shop rules and one sewing recipe in my project?

- Customer's order: The PRD, which explains what MoveProof should do and what users need.
- Shop rules: agent.md, which explains how the coding agent should work and which restrictions it must follow.
- Sewing recipe: The file upload skill, which provides step-by-step instructions for handling private photographs, upload failures and duplicate prevention.

## 11. When did I choose differently from the AI's suggestion? Why?

**Source:** `docs/audit/prd-questions.md` — Q3.

The AI originally recommended email or OTP verification before landlords could view shared reports.

I selected a shareable link without requiring landlords to create an account. This reduces friction for landlords who may only need to review a report occasionally.

Sensitive supporting documents and acknowledgement actions still have separate verification requirements.

## 12. What two things changed between my idea note and the final PRD? Why did they change?

**Source:** `docs/idea.md` and `docs/moveproof-prd-v0.3.md`.

1. The original idea mentioned room-wise photo uploads. The final PRD defines supported formats, file limits, separate capture and upload dates, network interruption handling and duplicate prevention. These details make the feature more reliable and testable.
2. The original idea focused on documenting rental property conditions. The final PRD includes versioned handover reports, time-limited sharing links, revocation and archived property access. These additions help tenants retrieve and share records even after moving out.