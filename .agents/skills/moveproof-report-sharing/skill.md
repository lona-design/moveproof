---
name: moveproof-report-sharing
description: Handle versioned report publication, private sharing, recipient verification, revocation and optional receipt acknowledgement.
---
# Report sharing and verification
**Load when:** Working on F06 report drafts, PDFs, links, version history, F07 shared attachments, F08 receipts or revocation during deletion/archive sharing.
**Skip when:** Editing private room UI or uploading an unshared file with no change to report permissions.
**PRD basis:** F07: “Require the intended recipient’s email before issuing access to a selected file. Verify a code sent to that email before serving the file from the web report or PDF.”

## Procedure
1. Read F06–F08, F02/R06, F04/R01, §3.5, §4.1, A10–A13/A16/A18/A21/A22 and O04–O08. Confirm affected assumptions and optional feature release before implementation. No app work in Phase 0.
2. Require owner authorisation to prepare a draft. Include only reviewable, explicitly approved contents; label missing dates and unmatched images. Apply partial-report rules only after O04 approval. Keep supporting documents excluded unless explicitly selected.
3. Publish a new version only after tenant review and successful generation. Preserve earlier versions and their own receipt state; retry a failed generation without creating a second version for the same logical action. Do not auto-email reports.
4. Create unpredictable links for eligible available versions using the approved expiry choices and default. Explain that anyone holding a valid link can view selected report photos/notes, and PDF copies already distributed cannot be recalled. Recheck authorisation, retention, revocation and deletion state at each media/export/receipt request; do not reveal details on invalid links.
5. Serve only reviewed report image derivatives, without location metadata, through scoped access; never serve private original URLs, private thumbnails, unselected files or reusable public file URLs. Prevent indexing. Apply the proposed A16 controls only after owner approval.
6. Keep protected document contents out of PDFs. Use protected references bound to the issuing link, exact version, selected file, intended mailbox and purpose as proposed in A12. If no protected reference can be issued, follow the approved review path; do not silently embed the document.
7. For optional F07, verify an OTP sent to the tenant-designated email before serving a selected document. Enforce approved code lifetime, rate limits, scope and single use; recheck the parent link and eligibility at the access action. Receipt verification is not document permission.
8. For optional F08, require entered name, verification and explicit receipt confirmation. Apply A13 recipient/repeat policy only when approved. Store receipt against the exact version; never imply agreement or verified property ownership. Only the tenant sees recipient identity; opening a link is not acknowledgement.
9. If code delivery fails, preserve ordinary report viewing and deny the protected action. Apply A22 retry after approval; expired or revoked links remain denied even with a correct code. Do not expose codes or identifiers in logs.
10. Revoke affected links before confirmed photo removal or account deactivation completes, in coordination with the lifecycle skill. Block affected new shares/exports while removal is pending; on revocation failure keep the photo, show remaining links, and do not restore already revoked links. Never rewrite receipt history. Apply the proposed A11 rules for historical versions only after owner approval.
11. For an eligible unchanged archived version, allow a fresh link without restoring the property. Check ownership, version availability, retention and active deletion; no new draft or content edits in the archive. Never revive a revoked reference or withdrawn version.

## Done checklist (future tests)
- [ ] Excluded photos/documents remain inaccessible through report, PDF, derivative and direct requests.
- [ ] Each version and its receipt stay distinct; partial generation does not publish an incomplete report.
- [ ] All expiry choices and early revocation deny later access; wrong, expired, reused and cross-purpose codes fail.
- [ ] Forwarded PDF cannot bypass intended-recipient verification (E06); correct code after revocation fails (E07).
- [ ] E16: new share/export during deletion is blocked; failed revocation stops removal and unrelated versions remain available.
- [ ] E18: fresh archived link works when another home is active; old references stay invalid and receipt history is unchanged.
- [ ] Optional F07/F08 controls are hidden until released; protected content and recipient identities are not leaked.

## Example
A tenant shares V1 and later revokes its link while a recipient is entering a code. Even the correct code must fail because the parent link is inactive. A new eligible archive link does not reactivate that code or change V1's acknowledgement. Test E06, E07 and E18; do not claim tests ran during planning.
