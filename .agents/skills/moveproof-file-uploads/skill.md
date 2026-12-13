---
name: moveproof-file-uploads
description: Handle private room photos and optional document uploads, retry reconciliation, capacity and preview failures.
---
# Private file uploads
**Load when:** Planning or implementing F04 uploads, F07 document ingestion, photo metadata, preview generation, upload quotas or retries.
**Skip when:** Editing ordinary UI, pairing existing images without changing storage, or working only on report viewing or account recovery.
**PRD basis:** F04: “Keep successful files, show a state for each pending file and automatically retry unfinished transfers on reconnect. Allow manual retry.”

## Procedure
1. Read F03–F04, applicable F07 rules, §4.1–4.2, A08/A15/A16/A21 and O03/O09/O10. Stop affected implementation for unapproved policy or unverified HEIC processing. Phase 0 permits planning only.
2. Require an authenticated owner, an active property and, for photos, a valid room and phase. Verify these on the server for each write, not just in the UI. For F07 use its own document categories; do not enable F07 merely because the skill exists.
3. Offer camera and gallery input for photos. On denied camera access, offer gallery selection. Apply F04/F07 format and size limits on the server; reject unreadable or mismatched content. Reject excess batch selections before transfer; retain valid siblings after per-file errors.
4. Keep originals unchanged in private storage. Generate separate private previews, keep notes/annotations separate, label capture and upload dates independently. Never manufacture a capture date. Apply A08 date rules only after approval.
5. Track each logical selection through checking, waiting, uploading, saved, interrupted or failed states. Reconcile saved objects and records before retrying; use a stable logical operation identity scoped to owner, property, room/phase and selection. Do not count a retransmission as a fresh selection.
6. On reconnect, resume unfinished selections if the sources remain available. Allow manual retry without racing the automatic path into two saves. If a tab closes and sources are unavailable, show confirmed saves and ask the user to reselect missing files, subject to A08 approval.
7. Distinguish deliberate duplicate selections from retries. Warn before saving a new duplicate; apply the proposed skip/explicit-save rule only after O03 is settled. Never deduplicate across unrelated tenants or rooms.
8. Check and reserve remaining quota at the authoritative write boundary, including competing tabs. Commit exactly one deduction per successful logical selection; reconcile failures and incomplete objects without deleting confirmed originals. Previews do not consume tenant allowance. Resolve other quota accounting under O09.
9. If an original saved but preview generation failed, display that distinction and retry the preview only. Apply A21 after approval; do not publish an image the tenant could not review. Never substitute a private original in a shared report.
10. Use F03 completion rules; upload success does not itself mark a room complete. For Trash or shared-photo removal, also read the account-lifecycle and report-sharing skills.

## Done checklist (future tests)
- [ ] Accepted formats and boundary sizes work; unsupported, unreadable and oversized files fail with a reason.
- [ ] A second tenant and a signed-out visitor cannot access another owner's originals or previews.
- [ ] E01: six saved, four retried, exactly ten saved originals and one allowance deduction per selection.
- [ ] E15: six confirmations but seven saved, reconcile before retrying only three; overlapping retries do not duplicate.
- [ ] E09: competing uploads cannot exceed the approved quota; existing records remain intact.
- [ ] E02/E03/E13/E20: duplicate warning, missing date, camera fallback and preview-only retry behave as approved.
- [ ] Room completion stays manual; no private files, metadata or tokens appear in logs or shared originals.

## Example
A tenant selects ten photos. Six confirmations reach the phone, but seven saves reached storage before the network drops. On reconnect, show “Checking saved photos”, reconcile the seventh save and retry only the missing three. The user ends with ten records, not eleven. If source files are no longer available, request reselection rather than claiming recovery. This is the E15 test, not an executed result.
