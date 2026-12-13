# MoveProof · PRD debate and review

**13 December 2026 · Step 4 · Simulated product standup**  
**Product owner** — Ananya Bhuyan  
**Review verdict for v0.1** — **Not ready to build.** The core tenant journey is defined. A photo deletion can collide with new sharing, and the draft can direct an archived tenant to a link they cannot issue.

## Review scope

This is a simulated discussion based on MoveProof PRD v0.1, the [original idea](../idea.md) and the [45 discovery answers](prd-questions.md). It records recommended revisions for PRD v0.2 (historical draft). It contains no participant interviews, live service checks or application test results. Owner selections, including the revised sign-in priority and the later Q35 answer, take precedence over proposals.

| Reviewer | Role | Question they bring to the review |
| --- | --- | --- |
| Aditi Menon | Product manager | What can launch without making the handover depend on optional features? |
| Rohan Das | Sceptical web engineer | What happens if a save succeeds but the response never reaches the phone? |
| Isha Kapoor | Working professional who rents an apartment | Can I find and share the right record after changing phones and homes? |
| Farah Khan | Privacy and trust reviewer | Who can still see a file after the tenant withdraws access? |

### How to read the evidence

Each speaker begins with an exact line from the reviewed Markdown, including any table delimiters. Line numbers count blank lines and refer to the 477-line draft headed “Version 0.1 · 13 December 2026 · Ananya Bhuyan”. The quoted lines remain here when the project moves on to v0.2. Each exchange ends with the wording placed in v0.2, an acceptance check and the decisions still open. The R numbers identify review topics. Severity order appears in the ranking below.

## Four-person debate

### R01 · Deleting a photo from an acknowledged report

**Farah** · v0.1 §3.2, line 196

> - Confirm deletion. If a shared version uses the photo, warn the tenant and revoke every affected link before removal. On failure, stop deletion. Move the photo to Trash for 30 days. Apply F03 to the affected phase. Keep past receipt records distinct from image availability (A11).

A link list can change while the owner reads the warning. If another device issues a third link, the tenant could believe a private photo is gone while a recipient can still open it.

**Rohan** · v0.1 §5.2, line 405

> | A11 | If a photo is removed, keep the historical version identifier, generation date and receipt record. Disable further viewing, re-export and sharing of affected versions. Keep them unavailable after restore. A new version requires review. Delete service-held copies containing the photo by its erasure deadline. | Review how erasure interacts with version history and downloaded copies. |

Taking down a whole version would also hide the other rooms. Why not redact just the deleted photo?

**Isha** · v0.1 §3.2, line 221

> - Store each final version separately with its own creation date and acknowledgement status. A new version never inherits an earlier receipt. Editing a draft never changes the contents at an existing link.

If my landlord acknowledged a version with that photo, silently removing it would change what the acknowledgement refers to. Show me the affected versions before I confirm. Keep the receipt separate from the images.

**Fix R01** · F04 and F06 · E04, E16

When deletion is confirmed, prevent new sharing and export of affected versions until the outcome is known. Revoke all affected links before the photo enters Trash. If any revocation fails, keep the photo in its room, show the remaining active links and leave already revoked links disabled. Unrelated versions remain available.

**Acceptance check** — Use acknowledged V1 and unacknowledged V2 containing one photo, plus V3 without it. Try to share V1 during deletion. No new access succeeds. Force one revocation to fail, retry, then restore the photo. V3 stays available. No old link reopens and no receipt transfers.

**Decision status** — Q18, Q29 and Q45 fix the order of operations. A11 proposes what stays visible after deletion. O05 still needs a decision. Withdrawing a whole version protects its history but can hide other rooms. Under A11, the tenant must review a replacement.

### R02 · A forwarded PDF and a replacement link

**Aditi** · v0.1 §3.2, line 223

> - Show protected documents only through verification links in the PDF. Exclude document contents and private thumbnails. If no protected access link can be issued, offer a PDF without those references or let the tenant finish setup (A12).

The landlord already has the PDF. If the tenant renews access for the same report, the most convenient outcome is for that PDF to work again.

**Farah** · v0.1 §4.1, line 338

> | Report access | Require an unpredictable version-specific link. Check that invalid, revoked and expired links reveal no report details. Check access again when serving a linked image or file. Prevent public indexing and reusable public file URLs. | Q26, Q31, Q45, A16 |

That would also renew access through every forwarded copy. A new share may even target another email address. An old reference must expire with the grant that created it.

**Rohan** · v0.1 §4.1, line 339

> | Email codes | Codes are single use and scoped to purpose and recipient. Proposed lifetime 10 minutes, maximum five failed entries per issued code, minimum 60 seconds between resends. A replacement invalidates the old code. Revocation takes effect first. | Q27, Q31, A12 |

A code can be valid when the recipient types it but the tenant can revoke access before the file opens. Check permission at the actual file request, and again before recording a receipt.

**Fix R02** · F06 and F07 · S17, E06–E07

A protected PDF reference belongs to one issuing link, version, file and intended mailbox (A12). Verify current access when serving the file or recording a receipt. Expiry or revocation invalidates that link’s references and codes. Issuing a replacement link leaves every earlier revocation in force.

**Acceptance check** — Forward the PDF to a second mailbox. Issue a code to the original mailbox, revoke its link and create a new one. The forwarded file, old reference and in-flight code cannot open the attachment. A new reference with the correct fresh verification can.

**Decision status** — Q21, Q26, Q31 and Q45. A12 defines how to keep the original revocation effective. O06 remains open for individual withdrawal. A renewed share needs new protected references. The base report already downloaded remains readable.

### R03 · When a forwarded link reaches the wrong person

**Isha** · v0.1 §3.2, line 247

> - Ask for a name, verify access to an email address by OTP and require a separate action labelled **Acknowledge receipt**. Show “I confirm receipt of this report. This acknowledgement does not indicate agreement with its findings.”

My landlord forwards the link to a broker. The broker types the landlord’s name and verifies a different email. What does the receipt actually tell me?

**Aditi** · v0.1 §5.2, line 407

> | A13 | Record name, verified email, date, time, status and version. Where an intended email has been set, use it for receipt too. Otherwise verify the entered email and identify the responding mailbox to the tenant. Keep a single receipt per version. | Decide how to handle forwarded links and multiple recipients. |

Requiring an intended email on every share adds friction to the account-free flow. Keep ordinary viewing available immediately.

**Farah** · v0.1 §3.2, line 248

> - Record receipt against that version. The verification establishes mailbox access only. No landlord account, property edit permission, dispute action or document permission follows.

Those actions can be separate. Offer a verified receipt only on a share for which the tenant has specified a recipient. Even then, show the verified mailbox only to the tenant.

**Fix R03** · F08 · S15, S18

Proposed receipt rule (A13). Anyone with a valid link can read the selected report. Enable acknowledgement only on a link with an intended email. Ask for a name, verify that mailbox for this purpose and require explicit confirmation. Only the tenant sees the saved name and verified email after confirmation. Other link holders see no recipient identity.

**Acceptance check** — Open an ordinary viewing link without signing in. Forward a receipt-enabled link to another mailbox. Only the designated mailbox can complete the receipt. A double submission creates one receipt. A second version begins without it.

**Decision status** — Q5 and Q27 distinguish receipt from consent. A13 proposes an invitation rule. Owner decision required in O06. This adds an email field when requesting a receipt. It limits misattribution without introducing a landlord account. The owner may prefer clearly attributed open responses instead.

### R04 · Ten photos, six confirmations and one lost reply

**Isha** · v0.1 §2.3, line 97

> | Leave the flat | Checks what uploaded after a signal loss | “Did everything save?” | Uncertain | Six of ten files arrived | Keep the six, show the four outstanding and offer retry. |

I see six successes and four pending files. I will tap Retry as soon as I get signal, even if the automatic retry has already begun.

**Rohan** · v0.1 §3.2, line 195

> - Show the state of each file. Keep successful files, retry only unfinished transfers on reconnection and support manual retry without a second saved copy. A newly selected duplicate triggers a warning before saving (A08).

Four pending does not mean four missing. The seventh original could be stored while its confirmation never reached the phone. Simply sending the four again can consume storage twice.

**Aditi** · v0.1 §5.4, line 438

> | E02 · Deliberate duplicate | Tenant picks an already saved file again | Warn before a second save. Keep a retry of the same attempt silent. | Duplicate warning with the existing preview | Skip or explicitly confirm under A08. |

A warning for every retry makes me decide which copy survived. Reserve the warning for a new selection and reconcile the original attempt without asking.

**Fix R04** · F04 · S08, E01–E02, E15

After reconnecting, check which original selections are already saved before resending. Overlapping automatic and manual retries of one selection must produce one saved original, one deduction from the storage allowance and one upload result. Warn before saving a duplicate only when the tenant makes a fresh selection.

**Acceptance check** — Run both variants. If six saved, transfer four. If seven saved but only six were confirmed, transfer three. Overlap manual and automatic retry. Both end at ten originals with the same total bytes. Selecting photo seven again produces the warning.

**Decision status** — Clarification of Q16–Q17 and Q45. A08 still proposes how to match a newly selected duplicate. Rechecking can delay a retry briefly. It avoids making the tenant guess whether an interrupted photo saved.

### R05 · Recovery windows collide with a full property

**Rohan** · v0.1 §5.2, line 409

> | A15 | Apply 500 MB per property in the free pilot, using decimal MB and GB. Count live originals, cover images and documents. Exclude Trash and generated reports from user quota. Recheck capacity on save and restore. A restore that would exceed quota waits for space until the original Trash deadline. | Review cost, quota races and how a tenant makes space without losing records. |

This policy lets me delete a 10 MB photo, fill the freed space and then lose the chance to restore it. The deadline alone cannot guarantee recovery.

**Isha** · v0.1 §4.1, line 341

> | Data recovery | Demonstrate that a recoverable photo or account can be restored before the stated deadline. Confirm that expired data cannot reappear through a preview, export, report or recovery action. Backup handling is open in O08. | Q18, Q32–Q33, A11, A18 |

I want the space back now. Reserving the deleted bytes would stop me adding the last room. Show me what restoring will require before I use that space.

**Farah** · v0.1 §3.5, line 322

> Account deactivation takes priority over sharing. Revocation or expiry takes priority over a valid verification code. The 30-day photo Trash period, 30-day account recovery period and five-year archive retention are separate clocks. The earliest applicable erasure deadline governs a record under A11 and A18. A copied PDF outside the service remains outside these controls.

A separate risk is bringing an expired photo back during account recovery. The tenant needs the actual expiry of each item. Recovery must respect those deadlines even if they fall inside another window.

**Fix R05** · F01, F04 and §4.2 · E09, E12, E17

Proposed recovery rule (A15, A18). Before moving a photo to Trash, display its expiry and explain that restoration needs free space. If capacity is insufficient, show the shortfall and keep the item until its original deadline. Restoring an account never restarts an earlier deletion clock or reinstates revoked links.

**Acceptance check** — At 500 MB, trash 10 MB and add 6 MB. Show a 6 MB shortfall on restore. Free 6 MB and restore before expiry. Separately, delete an account on day 20 after trashing a photo. Recover the account on day 31. The expired photo stays gone.

**Decision status** — Q18, Q32, Q33 and Q45 define the clocks. A15 and A18 propose quota and erasure behaviour. O08–O09 remain open. Immediate space recovery carries a risk of losing a photo at expiry. Reserving the bytes until expiry would reduce usable space. The owner must decide before promising unconditional restoration.

### R06 · An archive can block the next handover

**Aditi** · v0.1 §3.2, line 168

> - Suggest archiving after generating a move-out report. Require confirmation. Keep multiple archives read-only by default for five years from confirmation. Restore only into an empty active slot. Account deletion can end retention sooner.

I would put Archive first once the final report is ready. It frees the active slot for the next apartment.

**Isha** · v0.1 §5.2, line 412

> | A18 | Keep archived records read-only. Allow private export, PDF download for available versions and link revocation. Disable new drafts and link creation until restoration. Existing links expire on schedule. On re-archiving, provisionally start a new five-year period. Apply the earliest relevant deletion deadline. Treat personal export as a private collection of records and originals. | Confirm export content, recovery cutoffs, backup deletion and repeated archiving. |

That sequence can trap me. I archive the old home, add a new one, and my landlord asks for a fresh link. I cannot restore the old home while the new one is active.

**Rohan** · v0.1 §5.4, line 446

> | E10 · Archive conflict | Tenant tries to restore while another home is active | Keep the earlier home read-only. No active home is replaced. | One-active-property explanation and export option | Leave the archive intact or restore once the active slot becomes free. |

Two tabs can also try to restore the old home and add the new one at the same time. Accept only one of those actions. Keep a usable way to export earlier work even if no new link can be issued.

**Fix R06** · F02 and F06 · S13–S14, S20, E10, E18

Offer Share, Download PDF and Archive together after generation. Before confirming Archive, explain the effect on new links. Under A18, the tenant can export an available archived version or revoke its existing links. Issuing a fresh link requires an active property. If creation and restoration compete for the same active slot, only one succeeds.

**Acceptance check** — Archive the first home after sharing. Add a second, then expire the earlier link. The archived view offers the available PDF, never promises protected access and never displaces the second home. With an empty slot, submit create and restore together and verify one active home.

**Decision status** — Q9, Q26, Q30 and Q45. A18 keeps archived records read-only. An exception for a missing report is proposed in A20 and O04. Read-only history limits renewed access. O04 asks whether the tenant should be allowed to reissue an unchanged version from the archive.

### R07 · An incomplete inspection should remain honest

**Isha** · v0.1 §3.2, line 209

> - Allow an unpaired move-out photo even if the move-in inspection is incomplete. Label the missing reference. Apply manual completion independently to move-out rooms (A07).

I have a move-out photo of the bathroom tap, but I never photographed it at move-in. The earlier kitchen photo also has no capture date. Can I share those records without suggesting I had a full inspection?

**Aditi** · v0.1 §5.2, line 404

> | A10 | Prepare a draft from available property details, phase dates, room summaries, chosen photos, dates, descriptions, marks and optional protected file references. Show generation date and receipt state where available. Permit a partial report only after explicit confirmation of clearly labelled gaps, with at least one saved move-out photo. | Decide the minimum record and whether partial handover permits archive. |

I would require a complete move-out inspection before publishing. A landlord might mistake a polished partial report for a complete account.

**Rohan** · v0.1 §5.3, line 422

> | O04 | Which comparison defaults and report sections are required? Can an incomplete inspection produce a final report and qualify for archive? How can a tenant move on if no report is generated? | F02, F05–F06, A09–A10 |

That rule would strand tenants who have already returned their keys. Even the current one-photo proposal has no exit if the tenant cannot re-enter. Distinguish an unmatched view, an incomplete inspection and an archive without a report.

**Fix R07** · F05–F06 · S11–S12, E03, E05, E19

Under A10, label a lone move-out photo “No matching move-in photo”. A missing capture date stays “Capture date unavailable” beside its upload date in the room, draft, web report and PDF. If rooms remain incomplete, show the gaps before generation and in both outputs. Require explicit confirmation for a partial report. With no move-out photo, the proposed minimum prevents generation. A20 describes a separate archive exception.

**Acceptance check** — Create a five-room draft with four completed move-out rooms, an unmatched tap and a photo with no capture metadata. Confirm the warnings survive export. For a separate empty inspection, test cancelling and confirming the proposed archive exception. Neither path creates a report.

**Decision status** — Q14 and Q22–Q24 support date separation and Q45 allows a missing match. O04 covers A10 and A20. Both policies require approval. The partial-report proposal preserves useful records and exposes gaps. Archiving without any report adds an exception to the original sequence, so it remains unapproved.

### R08 · A saved HEIC file can still be unusable

**Rohan** · v0.1 §3.2, line 197

> - **States and alternatives.** Empty, selecting, checking, duplicate warning, uploading, saved, interrupted, failed, preview unavailable, full, trashed and restored. Separate preview failure from original upload failure. Explain when a file must be selected again (A08).

If an HEIC file saves but its preview fails, re-uploading risks another copy and another quota charge. I would let the report skip the failed preview and carry on.

**Isha** · v0.1 §2.3, line 99

> | Discuss the deduction | Pairs the photos and reviews the draft | “What will the landlord see?” | Cautious | A private receipt could be shared by mistake | Preview the selected content and leave documents unselected. |

A silent omission could remove the only photo of a stain. I need a choice before the report is created, especially when the dashboard already says the room is complete.

**Farah** · v0.1 §4.1, line 336

> | Upload safety | Validate actual file type, readable content, size, ownership, phase and remaining quota. Reject malformed files and mismatched types without publishing previews. Keep originals and workspace previews owner-only. Allow selected report images through the linked version only. | Q16, Q20, A08, A16 |

Using the original as the recipient fallback would disclose the private file. Keep the saved record and block publication of an unseen selection until a safe copy is available or the tenant excludes it.

**Fix R08** · F04–F06 · S09, S12, E20

Proposed preview rule (A21). If a saved original has no usable preview, show “Original saved · preview unavailable”. Retry preview creation without uploading again. For any selected image that cannot be reviewed, wait for a usable display copy or ask the tenant to exclude it and review the draft again. Never substitute the private original in a shared view.

**Acceptance check** — Force preview failure after saving one HEIC file. The saved count remains one. The tenant can retry preview generation. Neither web nor PDF exposes an original, silently omits a selected photo or adds a second quota charge.

**Decision status** — Q16 and Q39 preserve accepted originals. A21 proposes what to do with a missing derivative, subject to O03 and O10. Publication may take longer. The tenant keeps control of the record and can distinguish a missing preview from a failed upload.

### R09 · One photo per room makes the retrieval test too easy

**Aditi** · v0.1 §5.2, line 395

> | A01 | Run a first moderated test with ten representative tenants, at least five using phones. Use a five-room fixture and one sample photo per room. Compare successful medians with the timing targets and report all attempts. | Pilot the tasks and confirm recruitment, devices and stopwatch rules. |

A simple five-photo setup gives the moderator a repeatable timing test. I would reuse those same records to test retrieval.

**Isha** · v0.1 §2.2, line 86

> | Kabir Shah, 34, project manager, Pune | Leaving after three years. A cupboard repair is disputed. He wants to show the same handle in the two inspections. | iPhone on 5G, laptop on home Wi-Fi, 2 GB/day mobile data, comfortable switching devices | His earlier photos have unfamiliar filenames. He expects room-based retrieval, a matching view and a PDF he can check before sharing. |

Then I can pass just by opening the room. My bedroom has several pictures of handles and several scratches. Coming back years later, I need the one with the broken screw.

**Fix R09** · §1.3 and §2.4 · S03, S06, S07, S09

For the retrieval task only, use a separate sample property with five rooms and ten photos per room, including similar defects in one room (A01). Start on the dashboard of a second signed-in device. Count success only when the correct image and its capture and upload labels are visible within 30 seconds.

**Acceptance check** — Have the moderator preselect the correct image privately. Opening a similar image, seeing only a room thumbnail or needing help fails independent retrieval. Record all attempts and time to the correct image.

**Decision status** — Q41 keeps its 30-second goal. The sample records and test conditions are proposed under A01 and O01. A larger fixture takes more preparation. It tests the original problem without changing the first-time recording task.

### R10 · A quick report can still be the wrong report

**Aditi** · v0.1 §1.3, line 62

> | Generate a handover report | Complete the final move-out room | Open the reviewed, generated report version | ≤1 min |

The one-minute target is clear. I would stop the timer as soon as a final version opens.

**Farah** · v0.1 §3.2, line 227

> **Done when** — A tenant can exclude a photo, review and generate version 1, share it without requiring a landlord account and download a matching PDF. Version 2 leaves version 1 and its receipt status intact. Each expiry option and an early revocation block subsequent access at the correct time. No protected attachment is embedded in the PDF.

That rewards speed even if a private photo reached the finished version. The moderator should seed an image the tenant must leave out and verify the output before scoring success.

**Isha** · v0.1 §1.2, line 49

> | G7 · Learn whether records helped in an actual dispute | Proposed pilot threshold of ≥60% of respondents facing a questioned deduction reporting that a MoveProof record helped clarify or resolve it (A03) | Proposed follow-up within 30 days of move-out over the first 12 months. Publish respondent count and unresolved cases. A response cannot establish that a dispute was prevented. |

Getting a handover out quickly does not tell you whether a disputed deduction changed. Keep the follow-up separate and count unresolved cases too.

**Fix R10** · §1.3 and F06 · S12–S15

For the timed report task, identify one sample photo that must stay private before the task begins (A01). Keep the one-minute clock. Check the selected version afterwards. A leaked item fails the task regardless of time. Report task performance, confirmed access incidents and later dispute outcomes separately.

**Acceptance check** — A 40-second handover containing the excluded item fails. A correct 65-second handover counts as completed but misses the time target. No eligible dispute respondents yields “no data”.

**Decision status** — Q24, Q25, Q41 and Q42. A01–A03 propose measurement details and O01 remains open. The added check separates speed from correct sharing. The outcome threshold in G7 is a proposed research target.

### R11 · A slow email service must not disable a basic handover

**Rohan** · v0.1 §3.2, line 218

> **Entry and dependencies.** A signed-in tenant with property records. Depends on F02–F05, PDF generation and time-limited access. F07 and F08 add independent capabilities.

A single successful test with both optional features off misses the mixed states. What happens if receipts are supported but documents are absent, or mail delivery stops?

**Farah** · v0.1 §3.2, line 236

> - Require the intended recipient’s email before issuing access to a selected file. Verify a code sent to that email before serving the file from the web report or PDF. Viewing a report or acknowledging it grants no file access by itself.

Sending an unprotected attachment to compensate for failed email would defeat the intended recipient check. A failure can delay a protected action without disabling ordinary viewing.

**Aditi** · v0.1 §3.1, line 127

> **MVP test.** A tenant can sign in, document one apartment, leave, come back on another device, photograph the same rooms, review a handover and send a link the landlord can open without registration. The core flow works with both Should Have features switched off.

Keep the release test small and explicit. Exercise the four possible combinations on a valid ordinary report. Then fail email during each supported protected action.

**Fix R11** · §3.1 and §4.1 · S14–S18

Test F07 and F08 in all four combinations. An active link always opens the selected ordinary report without registration. Hide controls for absent features. If code delivery fails, retain the ordinary view, disclose no protected file and record no receipt. Offer retry for the affected action when delivery is available (A22).

**Acceptance check** — With neither option, documents only, receipt only and both options, open the ordinary report. In an email outage, no attachment or receipt becomes available through a fallback. After service recovery a fresh verification can complete its own action only.

**Decision status** — Q3, Q5–Q6, Q25, Q27 and Q31 keep basic viewing independent of verification. A22 proposes failure messaging under O06–O07. A landlord may need to return later for an attachment. A temporary service outage cannot weaken file permissions.

## Five-layer scorecard for v0.1

| Layer | Rating | Evidence and reason |
| --- | --- | --- |
| 1 · Product | Strong | Lines 21–49 connect deposits to retrieval, sharing and a longer outcome horizon. Lines 61–67 need the correctness check in R10. |
| 2 · Users | Strong | Lines 85–100 distinguish tenants and a landlord, data constraints and the emotions of returning years later. The one-image test on line 395 misses the real retrieval challenge in R09. |
| 3 · Scope | Weak | F01–F10 have priorities and tests, yet lines 168 and 412 can leave the tenant unable to share. Lines 196 and 221 leave a gap between deletion and report history. See R01, R06 and R07. |
| 4 · Quality | Weak | Lines 332–343 cover access and speed. The release tests omit a lost confirmation, a forwarded PDF linked to an old grant and a delivery outage. R02, R04 and R11 supply those tests. |
| 5 · Exceptions | Weak | Lines 404–412 propose workable rules separately. A15 can restrict recovery under Q18. A18 can make E07’s proposed next step impossible. See R05–R07. |

## Reliability audit of v0.1

These are the original twenty checks, independently assessed against the source. A pass for document coverage does not imply that the product passed a live test.

| # | Original check | Result | Evidence in v0.1 |
| --- | --- | --- | --- |
| 01 | All five layers appear in order | PASS | Sections 1–5 start on lines 6, 69, 121, 324 and 370 respectively. |
| 02 | Product decisions match discovery | PASS | Lines 125, 148, 188, 216 and §3.3 follow Q1, Q6, Q35 and Q36. Q45 is reflected in F04–F06. |
| 03 | Every feature has one permitted priority | PASS | §3.2 assigns one priority to each of the ten features. Lines 275–276 mark the future commercial options Later. |
| 04 | Every feature has a measurable Done when | PASS | §3.2 includes ten Done when statements, including the 10-file test on line 199. Commercial options have separate tests in §3.3. |
| 05 | Every goal has a numerical measure and window | PASS | G1–G7 on lines 43–49 have numeric targets and time windows. G7 is proposed. R10 addresses the quality of the measure. |
| 06 | At least three distinct personas are included | PASS | Lines 85–87 show two different renters and one recipient, with devices, data budgets and frustrations. |
| 07 | User journey and user flows are separate | PASS | Lines 89–100 label the journey. Lines 102–119 label flows, branches and exits. |
| 08 | All proposed MVP destinations have actions and states | PASS | S01–S23 on lines 284–306 each include actions and states. R06 clarifies access across the archive screens. |
| 09 | The sensitive upload feature has privacy and security requirements | PASS | F04 on lines 186–199 and §§3.5–4.1 define owner access and private files. R01 covers concurrent deletion. |
| 10 | Failure paths include visible feedback and recovery | PASS | E01–E14 on lines 437–450 give visible feedback and recovery. Their interactions are separately assessed under rule 20. |
| 11 | Assumptions are labelled and collected | PASS | Lines 389–413 collect A01–A19, including hypothetical personas and tentative quota rules. |
| 12 | No unapproved feature is represented as committed | PASS | Lines 125–138 identify the ten priorities and scope exclusions. Unconfirmed publication conditions are explicitly proposed on line 404. |
| 13 | No unsupported research or results are asserted | PASS | Lines 35 and 81 disclaim measured findings and label personas hypothetical. |
| 14 | Every requirement has a settled, testable acceptance boundary | FAIL | Lines 404–412 and 419–429 leave the minimum handover, recovery restrictions and several operational thresholds unapproved. |
| 15 | No application code | PASS | The five layers contain requirements, user flows, examples and tests. No source code appears. |
| 16 | No database design | PASS | §4.3 names the persistence technology without tables, migrations or schema definitions. |
| 17 | No external website links | PASS | The Markdown links on lines 35 and 368 are project-relative. |
| 18 | MVP scope and exclusions are clear | PASS | Lines 125–138 separate six core, two optional and two future features. The payment release is deferred. |
| 19 | Known unresolved decisions are listed | PASS | O01–O11 on lines 419–429 list the outstanding choices known in the draft, including the no-report exit and identity questions. |
| 20 | All cross-feature rules are settled and consistent | FAIL | Line 443 recommends another link. Line 412 blocks issuing it while archived. Line 446 can prevent restoring the home. Lines 341 and 409 also leave restoration conditional on capacity. |

**v0.1 result — 18 pass and 2 fail.** Rules 14 and 20 fail. A named assumption gives reviewers a concrete option to assess. Owner approval is still required for that option to become policy.

## Ranked fixes and disposition

The ranking puts private access and possible record loss first, followed by blocked handovers and test quality. The status refers to what the revised draft contains. The owner will decide which proposals to accept.

| Rank | ID | Impact | Proposed correction | Coverage in v0.2 and open decisions |
| --- | --- | --- | --- | --- |
| 1 | R01 | Critical | Close the gap between revocation and deletion. | F04, F06 and E16 include the sequence. Historical visibility and erasure remain open in O05. |
| 2 | R02 | Critical | Bind a protected reference to its original link and check access again before use. | F06, F07 and E06–E07 cover renewal and forwarding. O06 retains individual document withdrawal. |
| 3 | R04 | High | Check stored selections before overlapping retries. | F04, E01, E02 and E15 cover both interruption variants. O03 retains deliberate-duplicate policy. |
| 4 | R05 | High | Show the restore shortfall and respect independent expiry clocks. | §4.2, E12 and E17 give an example. O08–O09 retain the quota and deadline decisions. |
| 5 | R03 | High | Distinguish mailbox verification from recipient identity and receipt. | F08 and S15–S18 describe A13. The designated-mailbox proposal awaits O06. |
| 6 | R06 | High | Show sharing and archive effects before confirmation. | F02 and E18 expose the blocked case. O04 retains the archive reissue decision. |
| 7 | R07 | High | Disclose missing evidence and give an explicit option when there is no report. | F05–F06 and E19 document A10 and A20. Owner approval is pending in O04. |
| 8 | R08 | High | Keep failed previews separate from originals and prevent silent omissions. | F04 and E20 contain the proposed safeguard. O03 and O10 cover completion and feasibility. |
| 9 | R11 | Medium | Check both optional features independently, including an email outage. | §3.1 and E21 define the cases. Final delivery behaviour is open in O06–O07. |
| 10 | R10 | Medium | Check a private exclusion before awarding report success. | §1.3 includes the proposed test. O01 retains pilot approval. |
| 11 | R09 | Medium | Test retrieval on a realistic second-device sample. | §1.3 and A01 separate retrieval from the first recording exercise. O01 retains sample approval. |

## Recheck of v0.2

All eleven ranked topics have corresponding wording in the revised PRD. The revised document retains the five layers, six Must Have, two Should Have and two Later priorities. The updated assumption list ends at A22. E15–E21 add concrete recovery cases. All 20 reliability checks are repeated at the end of the revised PRD.

| Check | v0.2 finding |
| --- | --- |
| 01–13 and 15–19 | PASS for document coverage. The accepted scope is unchanged. The new archive exception, preview behaviour and delivery fallback are labelled proposals. |
| 14 | FAIL. O03–O10 still require choices on partial handovers, receipt eligibility, storage recovery, service constraints and operating cost. |
| 20 | FAIL. The draft now describes consistent candidate paths. The rules linking archive and sharing, receipt and erasure, and storage and recovery remain conditional on the owner’s choices. |

**Final verdict — Not ready to build.** The review is complete. The immediate decisions are what survives removal of an acknowledged photo, who can acknowledge receipt, and whether a tenant can archive or reissue a report when their tenancy ends. The proposed wording is available for the owner to assess before the affected flows are built.
