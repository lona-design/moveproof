---
name: moveproof-account-lifecycle
description: Handle tenant identity and ownership, archival retention, account deactivation, Trash, recovery and erasure.
---
# Account and private data lifecycle
**Load when:** Changing F01 authentication or account deletion/recovery, F02 archive/restore, F04 Trash, retention, data export or ownership policies.
**Skip when:** Styling the login form only, working on ordinary read-only UI, or changing uploads without lifecycle effects.
**PRD basis:** F01: “Offer export before deletion, verify identity, ask for explicit confirmation, deactivate and revoke all links immediately. Allow verified recovery for 30 days.”

## Procedure
1. Read F01–F04, F06, §3.5, §4.1–4.2, A06/A07/A11/A15/A16/A18/A20 and O02–O05/O07–O09. Resolve affected assumptions, backup and deadline rules with the owner before implementation. No app code in Phase 0.
2. Enforce authenticated ownership at the server and storage boundary. Keep Google and email/password sign-in, no unauthenticated property creation or upload. Use approved recovery methods; never infer identity from a report link or a receipt OTP.
3. For archive, explain read-only state and require confirmation. Keep the active property if cancelled. Preserve earlier records; restore only when the active slot is empty and arbitrate concurrent create/restore so at most one active property results. Do not implement the proposed archive-without-report exception until approved.
4. Keep archived records for the approved five-year period from confirmed archiving; offer export and expiry notice. Apply earlier account/record erasure deadlines. Do not choose a re-archive deadline, backup erasure policy or notice schedule without resolving O08/O07.
5. For photo deletion, list affected versions and recovery deadline; ask confirmation. Load report-sharing for R01. Block new shares/exports, revoke affected links before moving to Trash, and stop removal if revocation fails. Leave unrelated versions available. Recalculate completion if the last photo is removed.
6. Allow photo recovery for 30 days, subject to the approved space and account rules. Restore only after authorisation, deadline and quota checks. Only if the owner approves A15, keep the item in Trash until its original deadline when space is insufficient and explain how much space to free. Require manual room completion after restoration only if the owner approves A07.
7. Before account deletion, offer an export and verify identity. On explicit confirmation deactivate the account and immediately revoke all links. Deny ordinary access and new sharing/export; coordinate with report-sharing to check revocation and with the owner on failure handling before implementing this gate.
8. Allow verified account recovery only within the approved 30-day window. Keep earlier revoked links disabled and never restart earlier deletion deadlines. Erase unrecovered account data, including archives, after the deadline under the approved erasure/backup policy. Retain no hidden derivative or report copy beyond its applicable deadline.
9. Test against two tenants, signed-out users, competing browser tabs, affected/unaffected report versions and controlled clocks. Use synthetic records only; never delete live records as a test. Do not log names, tokens, private files or addresses.

## Done checklist (future tests)
- [ ] Both login methods reach the correct workspace; cross-account access fails.
- [ ] Archive cancellation keeps the property active; simultaneous create/restore yields at most one active property (E10).
- [ ] Archived records remain available until applicable expiry and offer export (E11); eligible archived reports remain shareable without content edits (E18).
- [ ] E04/E16: affected link revocation is completed before Trash; failure preserves the original and reports remaining links.
- [ ] E17 applies only if the owner approves A15. From a full property, free 10 MB and use 6 MB. Verify that restoring the 10 MB item requires freeing 6 MB and that the original deadline stays unchanged.
- [ ] E12: confirmed account deletion deactivates access, revokes links, permits verified recovery before the deadline and erases unrecovered data under approved rules.
- [ ] Recovery cannot revive revoked links or expired data; backup/erasure verification is not claimed until policy is approved and tested.

## Example
A tenant archives a home, then creates a new active property. Restoring the old home is blocked because one active property already exists. The old archive remains readable and its eligible report may receive a fresh link without restoration. This combines E10 and E18; no app test has run yet.
