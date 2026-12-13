# MoveProof · Product requirements document

**Version 0.3 · 14 December 2026 · Ananya Bhuyan**  
Reconciled after context conflict audit · Personal portfolio project · Phase 0 only

## Layer One · What is MoveProof?

### 1.1 Product snapshot

| Item | Decision |
| --- | --- |
| Product | MoveProof, a consumer property technology web app |
| Product owner | Ananya Bhuyan |
| First market and language | India, English |
| Platform | One mobile-first responsive web application |
| Primary user | A working professional renting an apartment |
| Sensitive feature | Room-wise photo uploads |
| Release model | Free MVP for validation. Premium access and payments come later. |
| Delivery status | Product discovery complete. Release date, operating budget and delivery team beyond the owner are undecided. |

MoveProof helps tenants photograph each room at move-in, find the same views at move-out and share a reviewed record with their landlord.

**Vision.** A tenant returning years after moving in can show what was already damaged, when it was recorded and what the room looks like today.

**Problem.** A tenant notices a broken cupboard handle on moving day and sends a photo to the landlord. Two years later the landlord proposes a deduction for the handle. The tenant has changed phones and cannot find the original message. The problem is finding the right record at the moment a deduction is questioned.

**Current workaround.** Tenants keep photographs in their phone galleries and discuss repairs on WhatsApp. Photos, dates and conversations end up in different places. A new photo of the same room may be hard to match to the original view.

**Solution and value.** The tenant signs in, creates one active property, records damage by room and adds notes or marks. At move-out, the earlier image guides the new photo. The tenant can review the comparison, leave private material out and share the result by link or PDF. A landlord can review it without registering. A web app fits occasional use across phones and computers, sometimes years apart.

**Product boundary.** The record helps people discuss a deposit dispute. MoveProof cannot guarantee a refund, establish who caused damage, authenticate a photo’s capture time or decide a dispute.

**Launch choices (Q43–Q45).** Ananya Bhuyan is the product owner. The draft uses the proposed launch details at her request. The operating budget awaits a cost review. The 13 closing recommendations in Q45 apply throughout.

**How to read this draft.** Q numbers refer to the [discovery record](audit/prd-questions.md). A numbers identify proposed details in §5.2. O numbers refer to unresolved decisions in §5.3. R01–R11 point to the [review and its acceptance checks](audit/prd-debate.md). A proposal remains subject to owner approval even where the draft describes how to test it. The [conflict audit](audit/conflict-audit.md) records the v0.3 changes. The displayed fix log adds two product decisions: reissue available archived reports and suggest photo matches with tenant confirmation. These supersede conflicting v0.2 proposals; implementation details remain open. No user study, pilot, build or provider verification has been reported.

### 1.2 Goals and evidence of success

The primary outcome is to help tenants prevent or resolve deposit disputes using organised records (Q40). The first two evaluations measure whether tenants can produce those records. A later follow-up is needed to evaluate the outcome itself.

| Goal | Target | When and how to assess it |
| --- | --- | --- |
| G1 · Get a tenant to their first saved record | ≥75% create a property and ≥70% upload a first photo, each within 24 hours of registration | First 90 days. Measure each separately against eligible new registrations. |
| G2 · Finish a usable move-in record | ≥60% finish within 7 days of creating their first property | First 90 days. Count each first property once when every room meets F03. |
| G3 · Retrieve and share evidence under time pressure | Find a photo in ≤30 seconds, produce a report in ≤1 minute and share it in ≤30 seconds | First usability test. Use the start and end points in §1.3. |
| G4 · Make the core flow independently usable | ≥90% of core task attempts completed without help and mean satisfaction ≥4.5/5 | First usability test. Count abandoned tasks in the denominator and report the number of ratings. |
| G5 · Validate demand for a free product | 100 registered users and ≥80% of survey respondents willing to recommend it | First 90 days. Count distinct new tenant accounts and one recommendation response per respondent. |
| G6 · Keep records dependable and private | ≥99% successful photo uploads including retries, ≥98% successful report generation and 0 confirmed unauthorised access incidents | First 90 days. Report the count and denominator for each rate and the incident count separately. |
| G7 · Learn whether records helped in an actual dispute | Proposed pilot threshold of ≥60% of respondents facing a questioned deduction reporting that a MoveProof record helped clarify or resolve it (A03) | Proposed follow-up within 30 days of move-out over the first 12 months. Publish respondent count and unresolved cases. A response cannot establish that a dispute was prevented. |

### 1.3 First usability test and launch measurement

Use the seven tasks below for Q41. Test participants use sample property records. The moderator starts a timer at the stated point and records completion, time and assistance separately (A01).

| Task | Start | Successful end | Target |
| --- | --- | --- | --- |
| Create an account | Open signup | See the signed-in dashboard | ≤2 min |
| Create a property | Choose Add Your First Property | See the saved property and its rooms | ≤3 min |
| Upload the first photo | Open an empty room | See the first photo confirmed as saved | ≤1 min |
| Document five rooms | Open the first room in a five-room property | See all five marked complete for move-in | ≤15 min |
| Find an earlier photo | On the dashboard, receive a room and damage description | Open the correct photo with its date labels on another signed-in device (A01) | ≤30 sec |
| Generate a handover report | Complete the final move-out room | Open the reviewed version, with the item marked private excluded (A01) | ≤1 min |
| Share a report | Choose Share on the version | Copy an active report link | ≤30 sec |

**Measurement assumptions (A01–A03).** For each timed task, report the median of successful attempts plus the fraction of all attempts completed within target. Report failures separately so a fast median cannot hide abandoned tasks. Ask each participant for one 1–5 satisfaction score.

**R09** · For the retrieval task only, use a separate sample property with five rooms and ten photos per room, including similar defects in one room (A01). Start on the dashboard of a second signed-in device. Count success only when the correct image and its capture and upload labels are visible within 30 seconds.

For Q42, count all new registrations through day 90. In time-limited conversion rates, count only accounts or first properties whose full 24-hour or seven-day window has elapsed at the reporting cutoff. Count each eligible file selected for upload once, even across automatic and manual retries. Count each explicit Generate request once. Under A02, a request still unfinished after 24 hours is a failure. Exclude invalid selections rejected before transfer and deliberate cancellations, but report both counts. Track a failed preview separately from a failed original upload. Exclude test traffic from launch measures. A zero denominator means “no data”. Measure incidents independently of survey responses.

**R10** · For the timed report task, identify one sample photo that must stay private before the task begins (A01). Keep the one-minute clock. Check the selected version afterwards. A leaked item fails the task regardless of time. Report task performance, confirmed access incidents and later dispute outcomes separately.

## Layer Two · Who will use it?

### 2.1 Users and jobs

| Segment | Behaviour and motivation | Job to be done | Expected experience |
| --- | --- | --- | --- |
| Primary · A tenant arriving with limited time | Walks through the rooms with a phone, sometimes without home Wi-Fi | “When I see existing damage, I want to save it against the correct room before I unpack.” | Short setup, camera or gallery, visible upload results and recoverable progress |
| Primary · A tenant leaving after a long stay | Returns on a different device, searches for an earlier defect and needs a clear comparison | “When a deduction comes up, I want to show the same area at two points in time.” | Sign-in restores records, old photos guide the new ones, sharing stays under tenant control |
| Secondary · A landlord or intended recipient | Opens a link in a message and may need to check a supporting record | “When I receive a handover, I want to review it and, if offered, confirm receipt without signing up.” | A readable report, a clear reason for email verification and no access to the tenant’s other records |

### 2.2 Three hypothetical personas

These profiles and scenarios are design assumptions (A04). They have not been validated through interviews.

| Profile | Background, motivation and scenario | Device, connection, data budget and familiarity | Frustration and expectation |
| --- | --- | --- | --- |
| Nisha Rao, 26, analyst, Bengaluru | Moving into her first rented 2 BHK before a Monday start. She wants to document a stain before the furniture arrives. | Android phone, intermittent 4G, 1.5 GB/day, comfortable with messaging and camera apps | Cannot tell which files reached the service when the lift loses signal. Wants to retry only the unfinished files. |
| Kabir Shah, 34, project manager, Pune | Leaving after three years. A cupboard repair is disputed. He wants to show the same handle in the two inspections. | iPhone on 5G, laptop on home Wi-Fi, 2 GB/day mobile data, comfortable switching devices | His earlier photos have unfamiliar filenames. He expects room-based retrieval, a matching view and a PDF he can check before sharing. |
| Meera Nair, 52, teacher and landlord, Kochi | Reviews a handover between classes. She wants to confirm she received the right version while reserving her judgement on repairs. | Android phone, variable 4G, 1 GB/day, comfortable with email and links, infrequent file downloads | Does not want another account or a button that suggests agreement. Expects clear receipt wording and a reason for any code request. |

### 2.3 User journey · From the first inspection to a disputed deduction

This illustrative journey follows one tenant across a tenancy (A04).

| Stage and goal | Action | Thought | Emotion | Friction | Product response |
| --- | --- | --- | --- | --- | --- |
| Arrive and get started | Signs in and adds a flat | “The movers will be here soon.” | Rushed | A long form interrupts the inspection | Ask for the essentials and suggest editable rooms. |
| Record existing damage | Photographs a broken handle in the bedroom | “Will I recognise this later?” | Concerned | A close-up loses room context | Keep the room, a description, a mark and separate dates together. |
| Leave the flat | Checks what uploaded after a signal loss | “Did everything save?” | Uncertain | Six confirmations for ten files | Verify saved selections and retry only the missing ones. |
| Return at move-out | Opens the bedroom on a different phone | “Where was that old handle photo?” | Anxious | Years of unrelated photos | Show the original room record beside the new capture path. |
| Discuss the deduction | Pairs the photos and reviews the draft | “What will the landlord see?” | Cautious | A private receipt could be shared by mistake | Preview the selected content and leave documents unselected. |
| Finish the handover | Shares a version and chooses whether to archive | “Can I still get this later?” | Relieved, still watchful | Receipt and agreement can be confused | Label receipt precisely, preserve the version and show the retention deadline. |

### 2.4 User flows · Steps, branches and exits

Screen IDs refer to §3.4. These flows specify actions and responses. The assumptions attached to each feature in §3.2 also apply here.

| Flow | Entry | Actions and system responses | Branch or recovery | Completion and exit |
| --- | --- | --- | --- | --- |
| F01 · Sign in | S01 | Choose Google or email/password → authenticate → load owned properties | Cancel → remain at S01. Forgotten password → S02. Deactivated account → S23 recovery. | Open S03 with an introduction or the existing property. |
| F02 · Set up a home | S03 | Add property → enter short details in S04 → adjust suggested rooms in S05 → save | Missing required field → correct in place. Active property already exists → resume it. | S03 shows the saved rooms and progress. |
| F03 · Record move-in | S03 | Choose move-in → S06 room list → S07 room → save photos via F04 → mark complete | No successful photo → stay in room. Leave early → resume the incomplete room later. | Each completed room updates S06 and S03. All rooms complete ends the phase. |
| F04 · Upload and describe | S07 | Open S08 → choose camera or files → check limits → upload → open S09 → add a note or mark → save | Camera denied → gallery. Invalid file → replace. New duplicate → decide. Interrupted session → check saved items, then retry missing ones. Preview unavailable → retry the preview. | S07 shows one record per successful selection and its date labels. |
| F04 · Delete and recover | S09 | Choose Delete → review affected versions and recovery deadline → confirm → prevent new shares → revoke links → move to S10 | Cancel → unchanged. Any revocation failure → keep photo and show remaining access. Restore before expiry → check eligible property and space. | Return to the room or Trash with current counts and link state. |
| F05 · Compare at move-out | S03 | Start move-out → reuse rooms in S06 → view earlier photos in S07 → add current photos → open S11 → review suggested candidates or pick manually → confirm a pair → switch views | No earlier image → keep the new image on its own. Missing pair member → choose another or leave unpaired. | Save selection and mark the room complete under the phase rule. Return to S06. |
| F06 · Make and share a report | S06 | Open S12 draft → review selected content and gaps → generate → open S13 → choose S14 link or PDF | Incomplete inspection → A10. Unavailable preview → retry or explicitly exclude and review again (A21). Failed generation → retain draft. Protected files require the intended email and live reference. | Copy link or download PDF. Review archive consequences before confirming. |
| F06 · View as recipient | S15 via shared link | Check access → read this version → optionally open a protected file or acknowledge | Invalid access → generic unavailable message. Contact the tenant outside the app. The owner may issue a fresh link for an available, unchanged version, including an archived version (A18). | Close or use S17 or S18 when eligible. |
| F07 · Share a document | S16 | Choose category → upload → keep private → select an individual file in S12 → set intended email in S14 → recipient opens S17 and verifies code | Invalid file stays out. Wrong, expired or reused code → no contents. Request a new code if access is still active. | Display only the selected document, then return to S15. |
| F08 · Acknowledge receipt | S15 on an eligible link (A13) | Select Acknowledge receipt → S18 → enter name → verify the designated email → explicitly confirm | Cancel, revoked link or failed delivery → no receipt. Repeat confirmation → generic existing status. | S15 shows status only. S13 shows the tenant the verified mailbox, version and receipt time. |
| F02 · Archive and restore | S13 after move-out report | Review share and export choices → inspect archive effects → confirm → S19 → S20 | Decline → stay active. Active slot taken → retain archive and explain block. A20 proposes an exceptional no-report path from S03. | Restore only to an empty slot or leave records read-only. |
| F01 · Close or recover account | S22 | Offer export → verify identity in S23 → confirm deletion → deactivate and revoke links | Cancel → no change. Recover within 30 days → verify identity and regain access. Otherwise permanently erase the account. | Sign out on deactivation or open S03 after recovery. |

## Layer Three · What are we building?

### 3.1 Scope and information architecture

The first release has six Must Have features (F01–F06). F07–F08 are Should Have features with independent release decisions. F09–F10 are Later. These are the ten priorities in Q6. Notification channels, archiving, sharing controls and account recovery are behaviours within those features. Future commercial options are recorded separately in §3.3.

**MVP test.** A tenant can sign in, document one apartment, leave, come back on another device, photograph the same rooms, review a handover and send a link the landlord can open without registration. The core flow works with both Should Have features switched off.

**R11** · Test F07 and F08 in all four combinations. An active link always opens the selected ordinary report without registration. Hide controls for absent features. If code delivery fails, retain the ordinary view, disclose no protected file and record no receipt. Offer retry for the affected action when delivery is available (A22).

**Outside the MVP.** No native mobile app, second active property, landlord account, direct email delivery of reports, in-app disputes, AI damage detection, automated liability judgement, maintenance timeline, deposit balance tracker, paid checkout or premium layout editor. No AI runs inside the product. Same-room photo candidate suggestions are not AI damage detection or automatic image matching; a tenant confirms the pair. A receipt file is distinct from a deposit balance.

| Exclusion | Reason for the boundary |
| --- | --- |
| Native mobile app and multiple active homes | Q38 selects one responsive platform for occasional use. Q9 focuses the tenant on one active tenancy. |
| Landlord accounts, edits and disputes | Q3 and Q5 allow account-free viewing and optional receipt. The tenant controls the underlying record. |
| Automatic damage findings and liability decisions | Q13 and Q23 select tenant descriptions, visual annotations and comparisons. The parties interpret the record. |
| Direct report delivery by email | Q25 keeps distribution with the tenant through links and PDFs. Email remains available for verification and notices. |
| Maintenance and deposit balances | Q6 puts these after the core documentation and handover workflow. |
| Paid plans and layout customisation | Q35–Q36 reserve premium features and payment processing for after free validation. |

**Proposed navigation (A05).** The dashboard opens the active property and its phase progress. Each room opens its photos and notes. Move-out adds comparison. Reports holds drafts, generated versions and access controls. Documents appears only when F07 ships. Archive opens earlier homes. Notifications and Account are reachable from the signed-in dashboard. Recipients enter through their version link and cannot navigate into the tenant workspace.

### 3.2 Feature requirements

The acceptance conditions below describe product tests for a future build. They have not been executed. Behaviours tagged with an A number require review.

#### F01 · Tenant signup, sign-in and account lifecycle

**Priority** — Must Have · Q1, Q4, Q7–Q8, Q32  
**Problem and story.** A tenant can change phones during a long tenancy. As a tenant, I want to sign back in and recover my own records on another device.  
**Entry and dependencies.** S01 or S22. Requires identity, recovery, private storage and link revocation.

- Require Google sign-in or email/password before property creation or upload. Allow unauthenticated entry to the shared report flow only within its separate permissions.
- Show a short introduction and **Add Your First Property** to a new tenant. Returning tenants see their saved state. Provide sign-out and email recovery (A06).
- Offer export before deletion, verify identity, ask for explicit confirmation, deactivate and revoke all links immediately. Allow verified recovery for 30 days. Permanently erase unrecovered data, including archives, after the deadline.
- **States and alternatives.** Empty dashboard, signing in, signed in, cancelled, invalid credentials, recovery pending and account deactivated. Reject failed verification without revealing another tenant’s records. Keep revoked links disabled after recovery (A06).

**Done when** — Each sign-in method reaches the correct dashboard, a signed-out visitor cannot create or upload, a second tenant cannot open the first tenant’s data, and a deletion test verifies immediate loss of access, recovery before day 30 and erasure at the deadline if unrecovered.

#### F02 · Property dashboard, archive and notifications

**Priority** — Must Have · Q8–Q9, Q10–Q12, Q28, Q30, Q33, Q45  
**Problem and story.** A tenant can lose track of which rooms remain. As a tenant, I want to resume work on the active home and keep earlier tenancies accessible.  
**Entry and dependencies.** Signed-in dashboard. Depends on F01, room progress from F03 and F05, report status from F06 and notification delivery.

- Keep the first form short. Proposed fields are nickname, type, city and move-in date. Defer full address, unit, landlord details and cover photo (A05).
- Suggest rooms by property type. Allow add, rename and remove. Protect existing records from accidental room removal (A07). Never create a second active property, including from simultaneous requests.
- Lead with active property, phase, completed room count and remaining rooms. Offer Resume (A05). Support in-app and email notices. The archive expiry notice must offer export. Other triggers and timing are proposed in A14. If an earlier tenancy lacks a report, the exceptional path in A20 is under review.
- Suggest archiving after generating a move-out report. Require confirmation. Keep multiple archives read-only by default for five years from confirmation. Restore only into an empty active slot. Account deletion can end retention sooner.
- **R06** · Offer Share, Download PDF and Archive together after generation. Before confirming Archive, explain that content becomes read-only but eligible existing versions remain shareable. The tenant can export an available archived version, revoke existing links or create a fresh link without restoring the property (fix log; A18). Recheck ownership, version availability, retention and access restrictions. Do not revive a revoked link or withdrawn version. If creation and restoration compete for the same active slot, only one succeeds.
- **States and alternatives.** Empty, loading, active, incomplete, complete, archived, nearing expiry, restore blocked and failed save. On a failed save preserve the draft for correction. A late notification cannot reverse a completed action.

**Done when** — Room changes and counts persist after refresh. Concurrent creation and restoration produce at most one active home. Declining archive leaves it active. A confirmed archive offers export before expiry, permits a fresh link for an eligible archived version without restoration, blocks sharing unavailable versions and restores only into a free slot. Check both notice channels under the approved schedule once O07 is resolved.

#### F03 · Move-in documentation

**Priority** — Must Have · Q11–Q15, Q18, Q45  
**Problem and story.** A gallery does not show which rooms have been inspected. As a tenant, I want to record each room and decide when the record is complete.  
**Entry and dependencies.** An active property, a selected room and F04.

- Keep records under the chosen property, room and phase. Allow a description and optional photo markings. Keep saved work available after sign-out.
- Enable **Mark complete** only after at least one photo has saved successfully in that room and phase. Uploading a photo alone never completes a room.
- Count a room once. If its last saved photo is deleted, mark it incomplete and recalculate progress. A restored image makes it eligible for manual completion again (A07).
- **States and alternatives.** No rooms, empty room, upload pending, upload failed, ready to mark, complete and reopened. With zero rooms, prompt for room setup. Never display zero rooms as a completed property (A07).

**Done when** — A pending or failed upload cannot unlock completion, one saved photo plus manual confirmation advances a five-room property from 0/5 to 1/5, completing all five reaches 5/5, and deleting the last photo of one room returns it to 4/5.

#### F04 · Room-wise photo uploads and damage records

**Priority** — Must Have · Primary sensitive feature · Q2, Q4, Q13–Q14, Q15–Q18, Q35, Q39, Q45  
**Problem and story.** Lost uploads and uncertain dates weaken a record. As a tenant, I want to save original photos from my phone and know exactly what reached the right room.  
**Entry and dependencies.** Authenticated owner, active property, room and phase. Requires private storage, preview generation, allowance checks, Trash and report access controls.

- Offer camera capture and gallery or file upload. If the camera is denied or unavailable, keep file selection available. Accept JPG, JPEG, PNG and HEIC, up to 10 MB each and 10 photos per batch. There is no ten-photo lifetime limit per room.
- Validate the file and remaining capacity before saving. Reject invalid files individually with a reason. Ask for a smaller selection if more than ten are chosen. Check ownership and capacity again before accepting each file (A08, A15).
- Preserve originals unchanged. Generate separate previews for the dashboard and comparison. Store annotations and notes separately. Show capture and upload dates with distinct labels. When capture information is absent show **Capture date unavailable**. Never infer it from the upload time.
- **R08** · Proposed preview rule (A21). If a saved original has no usable preview, show “Original saved · preview unavailable”. Retry preview creation without uploading again. For any selected image that cannot be reviewed, wait for a usable display copy or ask the tenant to exclude it and review the draft again. Never substitute the private original in a shared view.
- Keep successful files, show a state for each pending file and automatically retry unfinished transfers on reconnect. Allow manual retry. A08 covers duplicate matching and source reselection after closing a tab.
- **R04** · After reconnecting, check which original selections are already saved before resending. Overlapping automatic and manual retries of one selection must produce one saved original, one deduction from the storage allowance and one upload result. Warn before saving a duplicate only when the tenant makes a fresh selection.
- Warn the tenant before removing a photo used by a report. Name the affected versions and show the recovery deadline. Require confirmation. Move successfully deleted photos into Trash for 30 days. Recalculate the relevant phase under F03. Apply the proposed history rules in A11.
- **R01** · When deletion is confirmed, prevent new sharing and export of affected versions until the outcome is known. Revoke all affected links before the photo enters Trash. If any revocation fails, keep the photo in its room, show the remaining active links and leave already revoked links disabled. Unrelated versions remain available.
- **States and alternatives.** Empty, selecting, checking, duplicate warning, uploading, saved, interrupted, failed, preview unavailable, full, trashed and restored. Separate preview failure from original upload failure. Explain when a file must be selected again (A08).

**Done when** — Each accepted format saves at the 10 MB boundary, and an invalid or oversized file is rejected. Both interruption tests E01 and E15 finish with ten selections, ten saved originals and one allowance deduction per original even when retries overlap. A fresh duplicate triggers a warning. Another tenant cannot read, change or delete a private original or preview. E04 and E16 prevent removal before revocation. A photo stays eligible for recovery for 30 days subject to the account and space rules in E12 and E17.

#### F05 · Move-out documentation and comparison

**Priority** — Must Have · Q15, Q22–Q23, Q45  
**Problem and story.** Pictures from different angles are hard to compare. As a tenant, I want to use the earlier view as a guide and show both conditions together.  
**Entry and dependencies.** Active property with rooms. Depends on F03 room structure and F04 uploads. A matching move-in image is optional.

- Reuse the move-in room list. Show earlier images as references and prompt the tenant to photograph the same area from a similar angle. Save new files in move-out without changing move-in records.
- The system suggests matching candidates from the same room; the tenant reviews, changes or confirms a pair (fix log). A09 proposes non-AI candidate selection and a side-by-side default; ranking remains open. No suggestion establishes a match or damage finding. Keep the confirmed pair when switching between side-by-side and slider views. Allow manual pairing, replacement or leaving an image unpaired without replacing either file.
- Allow an unpaired move-out photo even if the move-in inspection is incomplete. Label the missing reference. Apply manual completion independently to move-out rooms (A07).
- **States and alternatives.** No reference, loading, unpaired, paired, failed preview and complete. Offer a retry for a failed preview and keep an unpaired current record usable.

**Done when** — A second inspection reuses the original rooms, suggested candidates do not create a confirmed pair until the tenant explicitly confirms, manual selection and replacement work, both views show the same confirmed pair, and a tenant can record and complete a room with a new photo and no earlier match without changing the move-in count.

#### F06 · Handover draft, versions, PDF and shared links

**Priority** — Must Have · Q3, Q5, Q21, Q24–Q25, Q26, Q29–Q31, Q45  
**Problem and story.** Scattered images require lengthy explanations. As a tenant, I want to choose what a recipient sees and keep an identifiable copy of each handover.  
**Entry and dependencies.** A signed-in tenant with property records. Depends on F02–F05, PDF generation and time-limited access. F07 and F08 add independent capabilities.

- Prepare a draft automatically. Let the tenant review, customise and explicitly generate a final version. Never add supporting documents automatically. A10 proposes how to handle inspection gaps. A21 covers preview failures.
- **R07** · Under A10, label a lone move-out photo “No matching move-in photo”. A missing capture date stays “Capture date unavailable” beside its upload date in the room, draft, web report and PDF. If rooms remain incomplete, show the gaps before generation and in both outputs. Require explicit confirmation for a partial report. With no move-out photo, the proposed minimum prevents generation. A20 describes a separate archive exception.
- Keep separate versions with their own creation dates and acknowledgement status. Editing a draft never changes a prior version. A new version starts without a receipt. If a selected photo is removed, apply R01 and mark affected historical versions unavailable under A11. Never rewrite what a recipient previously acknowledged.
- Offer a downloadable PDF and a shareable web link. The tenant chooses 7, 15, 30 or 90 days, defaulting to 30, and can revoke access anytime. Never automatically email a report. Warn that anyone with a valid link can read its selected photos and notes and that distributed PDF copies cannot be recalled.
- In the PDF, use verification links for selected supporting documents. Omit embedded document contents and private thumbnails. If no protected link is available, let the tenant either complete the setup or review a PDF without protected references (A12).
- **R02** · A protected PDF reference belongs to one issuing link, version, file and intended mailbox (A12). Verify current access when serving the file or recording a receipt. Expiry or revocation invalidates that link’s references and codes. Issuing a replacement link leaves every earlier revocation in force. An owner may issue a fresh link for an available archived version without changing its content, receipt history or active-property slot. Apply expiry, intended-recipient verification and deletion checks to the fresh link; withdrawn or expired records cannot be re-shared.
- Open only the version associated with a valid link. Recheck access before serving a protected resource. Expose no property details on an expired or revoked link (A11, A16).
- **States and alternatives.** Empty draft, preparing, ready for review, generating, generated, failed, active, revoked, expired and unavailable. A generation failure keeps the draft. An export failure allows another download attempt against the same version.

**Done when** — A tenant can exclude one photo, generate V1 and share the approved content by link and PDF without a landlord account. V2 leaves V1 and its receipt separate. Each expiry option and early revocation deny later online access. A replacement link, including for an eligible archived version, never revives a revoked reference, changes version content or displaces the active home. A withdrawn or erased version cannot be shared. PDFs contain no protected attachments. Verify E03–E07, E14, E16 and E18–E20 with the proposed rules explicitly identified.

#### F07 · Private document storage

**Priority** — Should Have · Q19–Q21, Q31, Q45  
**Problem and story.** A rent receipt can reveal details unrelated to the handover. As a tenant, I want to keep supporting documents private and choose an individual file when needed.  
**Entry and dependencies.** Owner of an active property. Requires file validation, storage, F06 and delivery of one-time passwords (OTPs).

- Accept rental agreements, security deposit receipts and rent receipts. Allow PDF, JPG, JPEG, PNG or HEIC up to 10 MB per file. Keep each document private until selected.
- Require the intended recipient’s email before issuing access to a selected file. Verify a code sent to that email before serving the file from the web report or PDF. Viewing a report or acknowledging it grants no file access by itself.
- **States and alternatives.** No documents, checking, uploaded privately, rejected, selected, verification pending, denied and accessible. Allow a new code under A12 while the parent link remains valid. Hide document controls when F07 is absent.

**Done when** — With an agreement and two receipts stored, selecting only the agreement exposes none of the receipts. A valid report link alone cannot open the agreement. The intended recipient can open it after email verification. Wrong, expired and reused codes, plus revoked and expired links, deny access.

#### F08 · Landlord acknowledgement of receipt

**Priority** — Should Have · Q5, Q27–Q29  
**Problem and story.** The tenant needs to know which version reached the recipient. As a landlord, I want to confirm receipt without accepting a damage claim.  
**Entry and dependencies.** A valid F06 link, accessible email and the verification service.

- Ask for a name, verify email access by OTP and require a separate action labelled **Acknowledge receipt**. Show “I confirm receipt of this report. This acknowledgement does not indicate agreement with its findings.”
- Record receipt against that version. The verification establishes mailbox access only. No landlord account, property edit permission, dispute action or document permission follows.
- **R03** · Proposed receipt rule (A13). Anyone with a valid link can read the selected report. Enable acknowledgement only on a link with an intended email. Ask for a name, verify that mailbox for this purpose and require explicit confirmation. Only the tenant sees the saved name and verified email after confirmation. Other link holders see no recipient identity.
- **States and alternatives.** Available, verifying, failed, cancelled, received and unavailable. Under A13 a repeated action shows status only. If the feature is absent or the share is view-only, hide the action. Never imply that opening the link signals receipt.

**Done when** — Opening a report and verifying an email alone record no receipt. On an eligible share, explicit confirmation after verification creates one receipt for that version. A forwarded link never reveals who already acknowledged. An invalid link cannot be used to acknowledge. A new version starts with no receipt.

#### F09 · Maintenance history

**Priority** — Later · Q6, Q35  
**Problem and story.** As a tenant, I may want to explain a change between inspections by finding a dated repair.  
**Proposed future behaviour (A19).** An owner opens an active property, enters a repair date and description and saves it. Require both fields. Show an empty history, saving progress, a dated entry or an error that preserves the input. Depend on F01 and F02. Keep it out of the MVP.

**Done when** — If approved later, a tenant can save two repairs, reopen them in date order and see that neither entry is visible to another tenant. A missing date prevents saving.

#### F10 · Security deposit tracker

**Priority** — Later · Q1, Q35  
**Problem and story.** As a tenant, I may want to reconcile a deposit with deductions and refunds.  
**Proposed future behaviour (A19).** The owner enters amounts for one tenancy, checks the remaining balance and saves. Require non-negative amounts and flag a total exceeding the recorded deposit. Show no record, calculating, saved and correction states. Depend on F01 and F02. No money moves.

**Done when** — If approved later, recording a ₹1,00,000 deposit, ₹10,000 deduction and ₹70,000 refund leaves ₹20,000 outstanding after reopening. An invalid amount leaves the prior record unchanged.

### 3.3 Release and commercial boundaries

Launch the MVP free (Q34–Q36). The approved future structure gives both plans one active property, move-in and move-out records, annotations, comparisons, standard PDF reports and secure sharing. Both plans get documents and acknowledgement when released. Future premium options include custom layouts and potential access to F09 and F10. The agreed plan allowances are 500 MB free and 5 GB premium per property. Applying the free limit during the pilot is A15.

| Commercial option outside the ten-feature list | Priority | Proposed scope and acceptance boundary (A19) |
| --- | --- | --- |
| Custom report layouts | Later | A premium tenant chooses a layout for a new version. **Done when** a changed layout preserves selected content and access rules, leaves older versions intact and the free standard PDF remains available. |
| Paid plan and payments | Later | After validation, a tenant may opt into premium. **Done when** a confirmed purchase grants the approved allowance once, failed or cancelled purchases preserve the existing plan and current records remain accessible. Pricing, provider and downgrade rules remain open. |

### 3.4 Screen inventory and navigation

This is a proposed grouping of screens and dialogs (A05). Each row describes a user-visible destination. S16–S17 depend on F07 and S18 depends on F08. The remaining destinations must work without them.

| ID and purpose | Entry | Primary action | Secondary actions | Visible information and states | Exit |
| --- | --- | --- | --- | --- | --- |
| S01 · Account entry | Signed-out visit | Sign up or sign in | Switch method, recover | Methods, fields, loading, cancelled, error | S02, S03 or S23 |
| S02 · Password recovery | S01 | Request or use reset | Resend, cancel | Email, confirmation, invalid or expired request | S01 |
| S03 · Dashboard | S01 or main navigation | Add or resume property | Edit, archives, notifications, account, proposed archive exception (A20) | Introduction, active home, phase totals, incomplete rooms, loading or error | S04, S06, S13, S16, S19, S21, S22 |
| S04 · Property details | S03 | Save short form | Edit optional details, cancel | Nickname, type, city, date, errors, active limit | S05 or S03 |
| S05 · Room setup | S04 or S06 | Confirm room list | Add, rename or remove | Suggestions, empty, name error, removal warning | S03 or S06 |
| S06 · Inspection overview | S03 | Open a room in the chosen phase | Edit rooms, switch phase, review draft | Room list, remaining work, complete or empty | S05, S07, S12 or S03 |
| S07 · Room record | S06 | Add photos or mark complete | Open image, compare, open Trash | Phase, reference images, notes, pending files, eligible or completed | S08–S11 or S06 |
| S08 · Upload queue | S07 | Capture or select and upload | Check saved items, retry missing, skip duplicate | Limits, capacity, per-file status, reconnecting and errors | S07 or S09 |
| S09 · Photo detail | S07 or S08 | Review photo, save note or mark | Inspect dates, retry preview, delete or cancel | Image, date labels, annotations, preview error, affected links and expiry | S07 or S10 |
| S10 · Photo Trash | S07 or S09 | Restore eligible image | Check deadline and space required | Room, phase, expiry, shortfall, empty or blocked | S07 |
| S11 · Comparison | S07 at move-out | Review suggestions and confirm a pair | Choose manually, switch view, unpair, keep single | Earlier and current images, missing match, loading or error | S07 |
| S12 · Handover draft | S06 or S13 | Review and generate | Exclude items, select eligible documents, retry | Selected items, missing matches, gaps, unavailable images, generating or failure | S06 or S13 |
| S13 · Versions and report detail | S03, S12 or S20 | Open a version | Share, export or review archive effects. In archives, create or revoke links for available existing versions only (A18). | Dates, contents, any receipt details, historical version unavailable, empty or error | S12, S14, S19, S20 or S03 |
| S14 · Share and PDF | S13 | Create or copy link for available active or archived version | Choose expiry, designate email where required, revoke, download available PDF | Version, scope, privacy warning, access state, version unavailable or export failure | S13 or recipient opens S15 |
| S15 · Recipient report | Link | Read selected version | Open chosen file or acknowledge if eligible | Shared content, version, date, generic status, expired or unavailable. No mailbox or respondent identity. | S17, S18 or close |
| S16 · Documents | S03 or S12 | Upload a private document | Set category, review selection | File list, type, size, private or selected, failure | S03 or S12 |
| S17 · Protected file | S15 or PDF link | Verify code and view | Resend, return | Masked destination, pending, denied, expired or opened | S15 or close |
| S18 · Receipt | S15 | Enter name, verify and confirm | Resend, cancel | Verification instructions, version, wording, pending, failed delivery, denied or received | S15 |
| S19 · Archive list | S03 or S13 | Open earlier home | Return | Properties, dates, upcoming expiry, empty or loading | S20 or S03 |
| S20 · Archived property | S19 | Read records | Export, create or revoke links for available versions, restore if eligible | Read-only rooms and reports, deadline, restore blocked or available | S13, S19 or S03 |
| S21 · Notifications | S03 | Open relevant record | Return to dashboard | In-app notices, timestamp, empty, unavailable record | S03, S07, S13 or S20 |
| S22 · Account and export | S03 | Request export | Sign out, start account deletion | Account, export progress, ready or failure | S01, S23 or S03 |
| S23 · Deletion and recovery | S22 or attempted return | Verify and confirm deletion or recovery | Cancel, return to export before deletion | Consequences, revocation, recovery deadline, failed verification | S01, S03 or S22 |

### 3.5 Permissions and precedence

| Action | Signed-in tenant who owns the property | Other tenant or visitor without a link | Holder of a valid version link | Verified recipient with a valid link |
| --- | --- | --- | --- | --- |
| View private rooms, originals or unshared documents | Yes | No | No | No |
| Add, mark or remove a photo | Active property only | No | No | No |
| Read a final report | Own versions subject to retention | No | Linked version only | Linked version only |
| Open a selected supporting file | Yes | No | No | Only with the intended email verification for that file |
| Confirm receipt through the shared view | Ownership alone gives no receipt permission | No | May start on an eligible link (A13) | Only after the separate name, mailbox verification and explicit confirmation flow |
| Export private records or revoke a link | Yes, including while archived | No | No | No |
| Create a fresh link for an available final version | Yes, including while archived; no restoration needed | No | No | No |
| Change a final version in place | No | No | No | No |

A recipient may forward a link. Access follows the link for ordinary report content. An email check for one purpose never grants another permission. A photo shown in a report is a selected display copy. The original and private preview stay restricted to the owner (A16). A tenant following another owner’s link has only the recipient rights in the last two columns.

Account deactivation takes priority over sharing. A fresh archive link is valid only while its underlying version and property remain available; the archive deadline overrides any later link expiry. Revocation or expiry takes priority over a valid verification code. The 30-day photo Trash period, 30-day account recovery period and five-year archive retention are separate clocks. The earliest applicable erasure deadline governs a record under A11 and A18. A copied PDF outside the service remains outside these controls.

## Layer Four · How should it work?

### 4.1 Quality and trust requirements

The following are proposed release tests unless a Q number identifies an approved rule or target. They describe expected outcomes. No implementation or compliance claim is implied.

| Area | Requirement and how to verify it | Basis |
| --- | --- | --- |
| Speed | In 20 visits to a five-room property with 50 previews, the 95th percentile time to show the dashboard’s usable room list is ≤3 seconds. Show an upload state change within 1 second of selection. Test on the proposed mobile connection in A17. | A17 |
| Accessibility | Target WCAG 2.2 AA. Complete signup, upload, review, share and receipt with keyboard and screen reader. Give buttons accessible names, announce status changes, keep focus visible, provide a non-drag comparison and use text alongside colour. Test normal text contrast ≥4.5 to 1 and large text ≥3 to 1. | A17 |
| Layout and browsers | Test at 320, 390, 768, 1024 and 1440 CSS pixels and at 200% text zoom. Core actions remain reachable without horizontal page scrolling. Check mobile camera fallback, HEIC previews and PDF access in the browser matrix below. | Q38, A17 |
| Sign-in and ownership | Reject unauthenticated workspace operations. Test a second account against every private view, original, preview, write, export, Trash action and archived item. Recheck authorisation at the time of each operation. | Q4, A16 |
| Upload safety | Validate actual file type, readable content, size, ownership, phase and remaining quota. Reject malformed files and mismatched types without publishing previews. Keep originals and workspace previews owner-only. Allow selected report images through the linked version only. | Q16, Q20, A08, A16 |
| Privacy | Serve records over encrypted connections and keep private files encrypted at rest. Keep names, addresses, photo data, filenames, codes and share tokens out of analytics and error logs. Remove location metadata from shared image derivatives. Keep originals intact and out of the recipient view. | Q21, Q39, A16 |
| Report access | Require an unpredictable version-specific link. Check invalid, expired and revoked links reveal no details. Recheck each linked image, attachment and receipt action. Race new shares and exports against deletion (E16), including archive sharing. Test E18 with another active home. Prevent public indexing and reusable public file URLs. | Q26, Q31, Q45, A12, A16 |
| Email codes | Codes are single use and scoped to purpose and recipient. Proposed lifetime 10 minutes, maximum five failed entries per issued code, minimum 60 seconds between resends. A replacement invalidates the old code. Revocation takes effect first. | Q27, Q31, A12 |
| Reliability | Test E01 and E15 with manual and automatic retries together. Verify one file and allowance deduction per original selection. Test competing uploads for the last available space and simultaneous create and restore. Apply §1.3 to each logical selection once. | Q9, Q17, Q42, A08, A15 |
| Data recovery | Test restoration with available capacity, a stated shortfall and an earlier independent expiry (E12, E17). Confirm expired files never return in service-held previews, exports, reports or account restoration. Backup handling is open in O08. | Q18, Q32–Q33, A11, A15, A18 |
| Scale | Proposed rehearsal with 20 concurrent tenants each sending a ten-photo batch. Verify room isolation, allowance enforcement and one result per selected file. Re-run the dashboard timing test during the rehearsal. | A17 |
| Cost | Prefer free-tier development and validation. Estimate monthly and five-year storage costs before committing to paid services. No monthly spending cap has been approved. | Q44, O09 |

### 4.2 File, network and cost limits

- **Photo limits.** Enforce 10 MB per file and at most ten files per batch. The same individual size ceiling applies to supported documents. A ten-file batch at the individual limit is 100 MB before any overhead. The tenant can make smaller selections.
- **Storage accounting.** Previews consume no tenant allowance (Q45). Under A15, count original photos, cover photos and documents against the property. At capacity show the current usage, explain what can be changed and block new files that cannot fit. Never evict an existing original to make room.
- **R05** · Proposed recovery rule (A15, A18). Before moving a photo to Trash, display its expiry and explain that restoration needs free space. If capacity is insufficient, show the shortfall and keep the item until its original deadline. Restoring an account never restarts an earlier deletion clock or reinstates revoked links.
- **Recovery.** While an upload session still has the source files, retry unfinished selections when the network returns. After the browser closes, show confirmed server records and ask the tenant to reselect any missing local files if necessary (A08). Offline capture with guaranteed later sync is outside the draft scope.
- **Cost review.** Estimate originals, previews, archived files, Trash, generated reports, backup copies, storage duration, data transfer, email volume, hosting and file processing. For illustration, 100 properties each using 500 MB amount to 50 GB of originals and documents under decimal units, before overhead. This scenario is neither a forecast nor a service quote. Several archived properties per user may increase costs.
- **Budget decision.** Compare expected and high-use scenarios with the available service allowances, then obtain a monthly cap from the owner. A free customer launch does not set operating expenses to ₹0.

### 4.3 Selected technologies and project references

Q37 and Q38 establish the intended architecture: a mobile-first Next.js/React web application, TypeScript, Supabase/PostgreSQL for identity, persistence and private files, PDF generation and transactional email. No database design is specified here. The complete approved technology list, exact version status, commands, code conventions and execution gates live in [agent.md](../agent.md), Layer 2, with owner choices in [decisions.md](audit/decisions.md). Do not maintain a second tooling inventory in this PRD. Exact versions, compatibility and provider feasibility remain unverified.

**Project references.** The [original idea](idea.md) describes the problem. The [question log](audit/prd-questions.md) records owner selections. The [debate](audit/prd-debate.md) gives the evidence for R01–R11. The [workspace entry](../AGENTS.md) points to project context. The [root agent instructions](../agent.md) own execution and coding rules. The [conflict audit](audit/conflict-audit.md) records ownership and changes; the [fix log](audit/fix-log.md) and [technical decisions](audit/decisions.md) record owner choices. Step 7 procedures live in `.agents/skills/` (file uploads, report sharing and account lifecycle); [skills-debate.md](audit/skills-debate.md) records their review. Root agent.md owns load triggers. Skills do not resolve open product policies.

## Layer Five · What could go wrong, and what is undecided?

### 5.1 Risks, dependencies and blockers

| Risk | Consequence | Mitigation and evidence needed before release |
| --- | --- | --- |
| Photos reach the wrong person | Private interiors or personal belongings become visible | Test every role in §3.5 with two properties, a forwarded link and a revoked link. Verify all media access paths. |
| Weak connectivity or preview conversion failure | A tenant believes a record was lost and uploads it twice | Test HEIC and interrupted batches on actual target browsers. Distinguish a saved original from a missing preview. |
| A timestamp is misunderstood | A capture claim appears stronger than the underlying metadata | Show both date sources and unknowns. Use sample files with absent or contradictory dates. |
| A shared record changes after acknowledgement | Two parties see inconsistent evidence | Keep immutable versions and separate receipt history. Resolve the erasure policy in O05 before building shared reports. |
| A landlord ignores a link or cannot receive a code | A tenant mistakes silence for consent or cannot share a document | Keep viewing independent of receipt. Show pending receipt separately. Test failed email delivery and code replacement. |
| Tenants return after years | Forgotten sign-in credentials, expired archives or failed reminders prevent retrieval | Test sign-in recovery and export, and settle the archive deadline, reminders and recovery rules in O07–O08. |
| Archived files grow faster than registrations | A free launch becomes expensive | Model cumulative storage, bandwidth and email. Set a spending limit before paid operation. |
| A narrow pilot gives misleading results | Fast uploads are presented as proof of deposit recovery | Report denominators, incident counts and qualitative outcomes separately. Keep G7 exploratory. |
| Two optional features delay the core release | The main tenant flow cannot ship on its own | Verify every core task with documents and acknowledgement disabled. |
| Service capabilities remain untested | Private storage, image conversion, PDF layout or email may fail under load | Verify provider compatibility, selected versions, delivery limits and export behaviour before committing to implementation. |

**Blocking decisions.** O02–O08 affect record integrity, access, delivery or retention. O09–O10 affect feasibility and spend. Resolve applicable items before implementing each dependent flow. O01 affects evaluation. O11 concerns post-MVP work. The owner still needs to review the proposed rules, especially A10–A13, A15, A18 and A20–A22.

### 5.2 Assumption register

Each entry is proposed for review except where a specific owner choice is identified. A09 and A18 retain only their unresolved implementation/policy details; the fix-log decisions take precedence over the superseded assumptions. The remaining choices are separate from the owner’s Q1–Q45 answers.

| ID | Assumption used in this draft | How to check it |
| --- | --- | --- |
| A01 | First moderated test with ten representative tenants, at least five on phones. Use five rooms with one photo each for recording. For retrieval use 50 photos across five rooms on a second device. For reporting give the tenant one specified exclusion. Record time, errors, independence and all attempts. | Pilot these separate samples and timing rules. |
| A02 | Day 90 is the reporting cutoff. Use completed eligibility windows, one logical selection per upload and a 24-hour outcome window for upload and report attempts. At cutoff, show attempts younger than 24 hours as a separate cohort until the window closes. Exclude explicit cancellations and rejected selections from technical success rates and publish them separately. | Walk through a retry, a cancellation and an attempt made on day 90. |
| A03 | Use the 60% self-reported outcome threshold, a 30-day follow-up and a 12-month observation period in G7. | Validate the wording, follow-up consent, baseline and sample size. |
| A04 | The three personas, individual data budgets, scenarios, journey and personal motivations illustrate plausible situations. | Interview renters and recipients before treating these as research. |
| A05 | Use the four short-form fields and deferred details in F02, a room list with counts and Resume, and the proposed S01–S23 grouping and interface copy. Require a nonblank name, type, city and valid calendar date in the draft flow. | Test a first setup and decide required fields, room presets and navigation. |
| A06 | Provide email password recovery and verified reactivation. Old links stay revoked after account recovery. | Check provider support and the lost-email case. |
| A07 | Count each phase independently, require at least one room, and keep restored rooms incomplete until reconfirmed. Require distinct nonblank room names within a property. Block removal while records depend on a room and explain why. | Review removal, rename, phase and restoration examples with the owner. |
| A08 | Match deliberate duplicates by identical original contents within one room and phase. Default to skipping but allow an explicit second save. Reject overlarge batches before upload. Keep accepted files when siblings fail. Reselect missing sources after a closed tab. Show ambiguous photo dates as unverified and keep upload dates separate. | Try a repeated selection, racing retries and missing or conflicting date metadata. |
| A09 | Owner fix-log decision: suggest matching photos and require tenant confirmation, with manual selection available. Proposed implementation: use same-room move-in candidates without AI; ranking and side-by-side default remain open. Pairing is optional. | Test wrong suggestions, manual replacement, no candidate and keyboard operation; confirm candidate ranking before implementation (O04). |
| A10 | Show reviewed property details, dates, room summaries, selected images, dates, notes, marks, protected references and any receipt status. Require at least one saved move-out photo for generation, label incomplete rooms and obtain explicit confirmation of gaps. Distinguish missing matches from incomplete rooms. | Confirm partial report eligibility and archive conditions in O04. |
| A11 | When an image is trashed, retain the affected versions’ identifiers, generation dates and receipt history for the remaining record lifetime. Block further viewing, re-export and sharing. Restoration does not republish them. Review a new version to share. Erase service-held copies of the photo by the deletion deadline. | Decide how much historical information to retain and when to remove it (O05). |
| A12 | Bind attachment references and codes to the issuing link, intended email, version, purpose and file where applicable. Use §4.1 code limits. Let the tenant explicitly review a PDF without protected references if needed. Never reactivate an old reference. | Check forwarding, revocation and replacement links (O05–O06). |
| A13 | For receipt-enabled shares, require a tenant-designated email. Verify that mailbox, record entered name, email, time, version and status. Show identifying receipt details only to the tenant. Limit to one receipt per version. A link without an intended recipient remains viewable without a receipt option. | Decide whether to require a designated mailbox, permit open responses or support multiple recipients (O06). |
| A14 | Use in-app status for creation, incomplete rooms, upload failures and generated reports. Propose email plus in-app notices for receipt and upcoming archive expiry. Propose warnings 30 days before archive expiry and 24 hours before link or Trash expiry. Keep private files and report links out of notification emails. | Confirm the event list, channels, reminders and handling of delivery failures. |
| A15 | Apply 500 MB per property in the free pilot, using decimal MB and GB. Count live originals, cover images and documents. Exclude Trash and generated reports from user quota. Recheck capacity on save and restore. A restore that would exceed quota waits for space until the original Trash deadline. | Review cost, quota races and how a tenant makes space without losing records. |
| A16 | Apply the proposed safeguards in §4.1, including access checks on derivatives, protected transport and storage, limited logs, removal of location metadata from shared copies and content validation. | Test the role matrix, private file access and shared export metadata. |
| A17 | Test on the current and previous major versions of Safari on iOS and macOS, Chrome on Android and desktop, and desktop Edge and Firefox. Use a 10 Mbps down, 5 Mbps up, 100 ms latency mobile profile. The performance, accessibility and concurrency thresholds in §4.1 are proposed. | Confirm supported devices and measure the proposed workload. |
| A18 | Owner fix-log decision: archived content stays read-only, but owners may issue fresh links for available unchanged reports, export available PDFs and revoke links without restoration. Restoration is required for new drafts or record edits. Existing links retain their expiry unless revoked or the record expires sooner. Proposed re-archiving rule: begin a new five-year period; earliest applicable erasure deadline governs. | Confirm repeated archiving, export content and backup handling in O08; test replacement links under E18. |
| A19 | The sample behaviours and tests for F09, F10, premium layout changes and payments illustrate potential later work. | Validate demand, eligibility, pricing and usability after the free pilot. |
| A20 | Proposed exception only. If a tenancy ends without a report, show Archive without report on S03 with a warning and separate confirmation. Cancellation preserves the active home. Confirmation creates a read-only archive without generating or sharing a report. | Owner to approve or reject this exception to the normal Q30 path in O04. |
| A21 | Keep an uploaded original eligible for room completion even when preview creation fails. Prevent export of unseen selected images. Offer preview retry or explicit exclusion followed by review. | Decide whether an image must be viewable before the room counts as complete (O03). |
| A22 | During a code delivery failure keep ordinary viewing available and show a retry option for the blocked action. Preserve private access boundaries. | Confirm retry and notification behaviour during delivery failures (O06–O07). |

### 5.3 Open questions

| ID | Decision still required | Affected area |
| --- | --- | --- |
| O01 | Which participants, devices, survey wording, outcome baseline and follow-up method will the owner approve? What counts as evidence for a disputed deduction? | G1–G7, A01–A04 |
| O02 | Which property fields are mandatory, what room presets apply, and how should occupied rooms, renames or changes between phases be handled? | F02–F05, A05, A07 |
| O03 | Should duplicate copies ever be allowed? How should a closed browser resume, conflicting dates be labelled and unavailable previews be retried? Should a failed preview affect room completion or only publication? | F04, F06, A08, A21 |
| O04 | Which non-AI candidate selection/ranking method and comparison defaults are feasible? What minimum report contents and incomplete inspections are allowed? Can a tenant archive without a report? Archive re-sharing of eligible unchanged versions is decided in the fix log. | F02, F05–F06, A09–A10, A18, A20 |
| O05 | When a photo is removed, what historical content and receipt data may remain visible and for how long? Confirm treatment of service-held PDFs, withdrawn versions and archived links. | F04, F06, A11–A12 |
| O06 | Will documents and receipt ship independently? Should all receipt-enabled links require a designated mailbox? Decide repeat-recipient policy, delivery fallback, final code limits and withdrawal of one shared document. | F06–F08, A12–A13, A22 |
| O07 | Which events use which channels and notice periods? What happens when email fails, a retry is needed or the tenant loses access to a sign-in address? | F01–F02, A06, A14, A22 |
| O08 | What export format, archive restart rules, deadline time zone, backup erasure process and privacy review are required before launch? | F01–F04, F06, A11, A16, A18 |
| O09 | Does the 500 MB limit apply during validation? What counts toward it beyond originals? What monthly budget can be approved after feasibility analysis? | F04, F07, cost limits, A15 |
| O10 | Which versions, processing services, browser matrix, testing thresholds and provider limits are feasible? Who owns delivery and when is the pilot scheduled? | Layer Four, A16–A17 |
| O11 | After validation, what pricing, provider, billing interval, downgrade policy and premium features are justified? | §3.3, A19 |

### 5.4 Edge cases and recovery

Examples are prospective tests for F01–F08. Interface text is proposed under A05. Proposed outcomes remain conditional on their assumptions, particularly A08, A10–A13, A15, A18 and A20–A22.

| Scenario | Trigger | Expected behaviour | What the person sees | Recovery |
| --- | --- | --- | --- | --- |
| E01 · Interrupted batch | Connection drops after six of ten photos save | Preserve six and retry only four on reconnect. Reconcile manual and automatic retries. | “6 saved · 4 waiting for connection” | Retry remaining files. Verify exactly ten saved. |
| E02 · Deliberate duplicate | Tenant picks an already saved file again | Warn before a second save. Keep a retry of the same attempt silent. | Duplicate warning with the existing preview | Skip or explicitly confirm under A08. |
| E03 · Missing date | A gallery photo has no capture metadata | Keep the original and record upload time separately. | “Capture date unavailable” and the upload date | Keep the photo. Add a contextual note if needed. |
| E04 · Last photo shared | Deletion affects a complete room and two linked reports | Warn, revoke both links before deletion, place in Trash and reopen the room. If revocation fails, stop removal. | Affected versions, revised progress and recovery deadline | Restore in time and mark complete again. Review a new version before sharing under A11. |
| E05 · Unmatched move-out | No earlier shot of the same area exists | Allow a standalone photo and never manufacture a comparison. | “No matching move-in photo” | Save current condition and complete the room manually. |
| E06 · Forwarded PDF | A different mailbox opens a protected reference | Verify the intended recipient and the exact issuing link before granting access. | Verification prompt or unavailable | A fresh link requires fresh references. Old codes stay invalid. |
| E07 · Expiry or revocation during verification | Access ends after code delivery | Deny the file or receipt action even for the right code. | “This link is no longer active” | Contact the tenant. The owner may create a fresh share for an eligible available version under A18. See E18. |
| E08 · No acknowledgement | Recipient reads an eligible version without confirming | Do not infer consent. | “Receipt pending” on an eligible share | Reopen a live link. A new share requires eligibility under A13 and A18. |
| E09 · Competing uploads | Two tabs consume the last available allowance | Accept only the files that fit, preserve existing records and identify the blocked file. | Remaining allowance and a file-level explanation | Free space or select a smaller file and retry. |
| E10 · Archive conflict | Tenant tries to restore while another home is active | Keep the earlier home read-only. No active home is replaced. | One-active-property explanation and export option | Leave the archive intact or restore once the active slot becomes free. |
| E11 · Return after years | Owner uses another phone shortly before archive expiry | Authenticate, show the existing archive and offer export in the advance notice. | Date of expiry and export action | Export before the deadline or restore if eligible. |
| E12 · Account deletion | Tenant confirms deletion while active links and archives exist | Deactivate, revoke all links and start the 30-day recovery period. End longer retention if deletion completes. | Recovery deadline and signed-out state | Verify identity before the deadline. Revoked links stay inactive under A06. |
| E13 · Camera or file unavailable | Camera permission denied, unreadable image or file over 10 MB | Explain the specific problem. Retain successful siblings. | File-specific reason and alternative input | Choose a supported gallery file within the limit. |
| E14 · Generation interrupted | Report generation fails after review | Keep selections and avoid publishing an incomplete version. | “Report could not be generated” with Retry | Retry from the reviewed draft and verify one usable version. |
| E15 · A lost confirmation | The phone reports six saves, but seven originals reached storage | Check the prior selections. Transfer only the missing three, including during overlapping retries. | Checking saved photos, then 10 of 10 saved | A new selection of number seven triggers a duplicate warning. |
| E16 · Sharing during deletion | Another device requests a link as deletion starts | Stop new sharing and export of affected versions. If one revocation fails, keep the photo and show remaining access. | Active links that still require attention | Retry revocation. Leave unrelated versions intact. Require a new reviewed version after restore under A11. |
| E17 · Restore after refilling space | Trash 10 MB from a full 500 MB property, then add 6 MB | Under A15, explain that 6 MB must be freed. Keep the original expiry. | Required space and deadline | Free 6 MB, then restore before expiry. Recovering an account later cannot revive expired files. |
| E18 · Replacement link for an archive | Old link expired while a different home is active | Authorised owner can issue a fresh link for an available unchanged version. Keep both properties and receipt history intact; reject a withdrawn or expired record. | Fresh link and expiry, or a clear unavailable message | Share the fresh link; earlier links and protected references remain invalid. No restoration required. |
| E19 · Tenant returned the keys | There are no move-out photos and a new tenancy is starting | Under proposed A20, offer separate confirmation to archive without a report. | Explain missing inspection, read-only effect and absence of a report to share | Cancel keeps the active home. Confirming frees one slot and creates no report or link. |
| E20 · HEIC preview unavailable | Original saved but preview creation failed | Under A21, keep the original, show the affected item and withhold publication of the unseen selection. | “Original saved · preview unavailable” | Retry preview only, or explicitly exclude the item and review again. |
| E21 · Email delay | A code cannot be delivered for an eligible share | Preserve ordinary access. Do not expose documents or record receipt. | Affected action unavailable with retry option (A22) | Ask for a fresh code when delivery resumes. Verify the link is still active. |

## Reliability check · PRD v0.3

**18 checks pass and 2 remain open.** Document review only. The conflict audit resolves the identified ownership issues and two fix-log decisions; unapproved policy details remain open. **Not ready to build.** No app tests have run.

| # | Check | Result | Evidence or remaining work |
| --- | --- | --- | --- |
| 01 | All five layers appear in order | PASS | §§1–5 cover the product, users, features, constraints and exceptions. |
| 02 | Product decisions match discovery | PASS | The Q1 revision, Q35 correction, Q38 platform and Q45 rules are preserved. A13 and A20 remain explicit proposals. The displayed fix log supersedes the archive and matching restrictions. |
| 03 | Every feature has one permitted priority | PASS | F01–F10 in §3.2 and future options in §3.3. |
| 04 | Every feature has a measurable Done when | PASS | §3.2 gives explicit acceptance checks and §3.3 states conditional future checks. |
| 05 | Every goal has a numerical measure and window | PASS | §§1.2–1.3 separate timed tasks, confirmation of correct sharing and outcomes. A03 remains exploratory. |
| 06 | At least three distinct personas are included | PASS | §2.2 includes device, data budget, motivation and frustration for each. |
| 07 | User journey and user flows are separate | PASS | §2.3 contains emotions and friction. §2.4 contains actions, branches and exits. |
| 08 | All proposed MVP destinations have actions and states | PASS | S01–S23 in §3.4 cover the flows, including conditional screens. |
| 09 | The sensitive upload feature has privacy and security requirements | PASS | F04, §3.5 and §4.1 cover ownership, content checks, private previews, dates and removal. |
| 10 | Failure paths include visible feedback and recovery | PASS | E01–E21 cover interruption, expiry, erasure, competing operations, preview and email failures. |
| 11 | Assumptions are labelled and collected | PASS | A01–A22 in §5.2 distinguish draft behaviours and test conditions from owner replies. |
| 12 | No unapproved feature is represented as committed | PASS | §3.1 preserves six Must Have and two Should Have features. §3.3 defers paid access. |
| 13 | No unsupported research or results are asserted | PASS | §§1.2–1.3 state targets. §2.2 labels personas hypothetical. |
| 14 | Every requirement has a settled, testable acceptance boundary | FAIL | O03–O10 leave preview eligibility, release scope, recovery, spend and technical thresholds undecided. The proposed tests do not settle those choices. |
| 15 | No application code | PASS | The document specifies behaviour, flows and checks only. |
| 16 | No database design | PASS | §4.3 lists the approved tools without a schema. |
| 17 | No external website links | PASS | §§1.1 and 4.3 reference only project files. |
| 18 | MVP scope and exclusions are clear | PASS | §§3.1–3.3 separate core, optional and deferred work. |
| 19 | Known unresolved decisions are listed | PASS | O01–O11 include the review’s archive, mailbox, retention, preview and quota decisions. |
| 20 | All cross-feature rules are settled and consistent | FAIL | A10, A11, A13, A15, A18 and A20 supply candidate paths. O04–O06 and O08–O09 still need decisions on matching implementation, report gaps, receipt access, erasure, space and retention. Archive re-sharing eligibility is specified; no unresolved proposal is permission to implement. |
