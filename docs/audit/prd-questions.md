# MoveProof · PRD questions and answers

## Round 1 · Product scope and MVP

### Q1. Feature prioritisation

Which features do you want to include in the first version of MoveProof?

The ten features under consideration were login and signup, property dashboard, move-in documentation, room-wise photo uploads, document storage, maintenance history, move-out documentation, security deposit tracker, handover report and landlord acknowledgement.

**Original answer**

> Q1. Must have-Room-wise photo uploads, Should have- login and signup, later- security deposit tracker

**Follow-up on tenant authentication**

Recommendation

> I recommend making tenant authentication a **Must Have**, while keeping landlord access account-free, as you selected. This would also allow tenants to retrieve their private property photographs years later.

Response

> i agree with you.

**Current decision**

Tenant login and signup move from Should Have to **Must Have**. Room-wise photo uploads remain **Must Have**. The security deposit tracker remains **Later**. Landlords can open shared reports without creating an account. Q4 covers when tenants sign in.

### Q2. Photograph uploads

How should tenants upload photographs of their property?

- **A.** Capture photographs directly using their device camera.
- **B.** Upload existing photographs from their gallery.
- **C.** Allow both camera capture and gallery uploads.

**Answer**

> Q2. **C.** Allow both camera capture and gallery uploads.

### Q3. Landlord access

How should landlords access the property handover report?

- **A.** Through a shareable link without creating an account.
- **B.** Through a secure link with email or OTP verification.
- **C.** Through a dedicated landlord account and dashboard.

**Answer**

> Q3. **A.** Through a shareable link without creating an account.

**Follow-up from Q3 · resolved in Q5**

Should the landlord also be able to acknowledge the report, raise a disagreement or both?

## Round 2 · Tenant sign-in, sharing and feature priorities

**Approval for Q4–Q6**

> based on your all recommendation listed above, update this

The decisions below record the recommendations approved in this reply.

### Q4. Tenant sign-in

When should tenants sign in?

- **A.** Mandatory login before creating a property or uploading photographs.
- **B.** Allow users to explore and create a draft, then require login before saving it permanently.

**Approved option A.** Tenants must sign in before they create a property or upload a photo. This applies to both camera capture and gallery uploads.

### Q5. Landlord permissions

What should a landlord be able to do through the link?

- **A.** View the report only.
- **B.** View it and acknowledge receipt.
- **C.** View it, acknowledge receipt and flag specific items they disagree with.

**Approved option B.** A landlord can view a shared report without creating an account. Receipt acknowledgement is a Should Have feature. Q27 defines how the person acknowledging receipt verifies access to their email address. Acknowledging receipt does not imply agreement with the property condition. Item-level disputes are outside the first release.

### Q6. Remaining priorities

Which priority would you give each remaining feature?

**Approved priorities for all ten features**

The table combines the three priorities from Q1 and its follow-up with the seven approved in Q6.

| Feature | Priority | Decision |
| --- | --- | --- |
| Tenant login and signup | Must Have | Q1 follow-up, Q4 |
| Property dashboard | Must Have | Q6 |
| Move-in documentation | Must Have | Q6 |
| Room-wise photo uploads | Must Have | Q1, Q2 |
| Move-out documentation | Must Have | Q6 |
| Handover report | Must Have | Q3, Q6 |
| Document storage | Should Have | Q6 |
| Landlord acknowledgement of receipt | Should Have | Q5, Q6 |
| Maintenance history | Later | Q6 |
| Security deposit tracker | Later | Q1 |

The release plan includes **6 Must Have**, **2 Should Have** and **2 Later** features.

## Round 3 · Authentication, onboarding and property management

### Q7. What authentication methods should MoveProof support?

- **A.** Email and password
- **B.** Google sign-in only
- **C.** Google sign-in and email/password
- **D.** Mobile number with OTP
- **E.** Google sign-in, email/password and mobile OTP

**Answer**

> Q7. Google sign-in and email/password

### Q8. What should happen after a user signs up?

- **A.** Direct dashboard
- **B.** Guided onboarding
- **C.** Hybrid onboarding

**Answer**

> Q8. Hybrid onboarding

**Selected flow**

After signing up, the tenant sees a personalised dashboard with a short introduction and an **Add Your First Property** button. Property setup starts when the tenant selects that button.

### Q9. How many properties should a tenant manage?

- **A.** Only one property per account
- **B.** Multiple active properties simultaneously
- **C.** One active property with multiple archived properties

**Answer**

> Q9. One active property with multiple archived properties

**Selected behaviour**

A tenant can keep up to one property active at a time. Archiving a previous tenancy lets the tenant add a new property while keeping access to earlier records and photographs.

## Round 4 · Property setup and dashboard

### Q10. What information should tenants provide when adding a property?

**Answer**

> Q10. Keep the initial form short and allow tenants to complete additional details later.

**Open detail**

The exact required fields are still open. The proposed initial fields were a property name or nickname, property type, move-in date and city. The proposed optional details were a full address, flat or unit number, landlord name and contact details, and a cover photo.

### Q11. How should tenants add rooms?

- **A.** Manually create and name every room.
- **B.** Automatically generate rooms based on property type, such as 1 BHK, 2 BHK or 3 BHK.
- **C.** Automatically suggest rooms based on property type and allow tenants to add, rename or remove rooms.

**Answer**

> Q11. **C**

**Selected behaviour**

MoveProof suggests rooms based on the property type. The tenant can add, rename or remove rooms to match the apartment.

### Q12. What should the property dashboard display?

**Answer**

> Q12. Make the active property and documentation progress the primary focus of the dashboard. Users should immediately understand what they have completed and what remains.

**Open detail**

Q15 defines when a room counts as complete. The exact dashboard components remain open. The proposed dashboard includes a room list, progress indicator and a way to resume documentation.

## Round 5 · Part 1 · Room photos and damage records

### Q13. How should users document property damage?

- **A.** Upload photographs only.
- **B.** Upload photographs and add text descriptions.
- **C.** Upload photographs, add descriptions and mark damage directly on photographs using annotations.
- **D.** All of the above, including AI-powered damage detection.

**Answer**

> Q13.c

**Selected behaviour**

Tenants can upload photos, describe damage in text and mark the affected area on a photo. The selected option does not include AI damage detection.

### Q14. How should photograph timestamps work?

- **A.** Display only the upload date and time.
- **B.** Display only the original photograph capture date.
- **C.** Display both capture and upload dates whenever available.

**Answer**

> Q14.c

**Selected behaviour**

Show the capture date and upload date separately when both are available. If the capture date is missing, show “Capture date unavailable” alongside the upload date.

### Q15. When should a room be considered complete?

- **A.** Automatically mark complete after one photograph is uploaded.
- **B.** Automatically mark complete after a minimum number of photographs.
- **C.** Allow users to manually mark a room as complete after successfully uploading at least one photograph.
- **D.** Require users to complete a predefined checklist for each room.

**Answer**

> Q15.c

**Selected behaviour**

A tenant can mark a room complete after at least one photo has uploaded successfully. The dashboard counts the room as complete only after the tenant marks it complete. A failed or pending upload alone cannot satisfy the photo requirement.

## Round 5 · Part 2 · Photo uploads and error handling

### Q16. What should the photo upload limitations be?

| Option | Supported formats | Maximum size per photo | Photos per batch |
| --- | --- | --- | --- |
| A | JPG, JPEG, PNG | 5 MB | 5 |
| B | JPG, JPEG, PNG, HEIC | 10 MB | 10 |
| C | JPG, JPEG, PNG, HEIC, WebP | 20 MB | 20 |

**Answer**

> Q16.b

**Selected behaviour**

Tenants can upload up to 10 photos in one batch. Each photo may be up to 10 MB. The supported formats are JPG, JPEG, PNG and HEIC. The batch limit applies to each upload, not to the total number of photos in a room.

### Q17. What should happen if an upload fails?

A tenant selects 10 photos. The connection drops after 6 uploads succeed.

- **A.** Restart all 10 uploads.
- **B.** Keep the 6 successful uploads and let the tenant retry the remaining 4 manually.
- **C.** Keep the 6 successful uploads and automatically retry the remaining 4 when the connection returns. Offer a manual retry option and prevent duplicates.

**Answer**

> Q17.c

**Selected behaviour**

Keep completed uploads. When connectivity returns, retry only unfinished uploads. The tenant can also retry manually. If manual and automatic retries overlap, each selected photo should still appear only once. When all uploads succeed in this example, the room has 10 new photos.

### Q18. How should photograph deletion work?

- **A.** Permanently delete photos immediately.
- **B.** Ask for confirmation before permanently deleting photos.
- **C.** Ask for confirmation, move deleted photos to Trash and allow recovery for 30 days.

**Answer**

> Q18.c

**Selected behaviour**

Cancelling leaves the photo in its room. Confirming moves the photo to Trash, where it can be restored for 30 days.

**Follow-up proposals awaiting confirmation**

- Limit deletion to the tenant who owns the record. Keep the landlord’s access within the permissions agreed in Q5.
- Return a completed room to incomplete if its last photo is deleted.
- Warn the tenant before deleting a photo included in a shared report. The effect on previously shared reports still needs a decision.

## Round 6 · Document storage and privacy

Document storage remains a **Should Have** feature under Q6. These decisions define how it should work when available.

### Q19. What documents should tenants be able to store?

- **A.** Rental agreements only.
- **B.** Rental agreements, security deposit receipts and rent receipts.
- **C.** All of the above, including utility bills, maintenance invoices and other supporting documents.

**Answer**

> Q19.b

**Selected behaviour**

Tenants can store rental agreements, security deposit receipts and rent receipts. Saving a deposit receipt is separate from tracking a deposit balance, which remains a later feature.

### Q20. What document upload formats and limits should we support?

| Option | Supported formats | Maximum size per file |
| --- | --- | --- |
| A | PDF | 5 MB |
| B | PDF, JPG, JPEG, PNG, HEIC | 10 MB |
| C | PDF, DOCX, JPG, JPEG, PNG, HEIC | 20 MB |

**Answer**

> Q20.b

**Selected behaviour**

Each document can be up to 10 MB. Supported formats are PDF, JPG, JPEG, PNG and HEIC.

### Q21. Who should have access to uploaded documents?

- **A.** Only the tenant can access documents.
- **B.** Documents remain private by default, and tenants can explicitly select individual documents to share with their landlord.
- **C.** All documents are automatically included in the landlord's shared report.

**Answer**

> Q21.b

**Selected behaviour**

Documents are private by default. Tenants choose individual documents to share with the landlord. Sharing a report does not automatically grant access to the tenant’s other documents.

**Example**

If the tenant shares only the rental agreement, the landlord cannot open rent receipts or deposit receipts through that link.

## Round 7 · Move-out documentation, comparison and handover

### Q22. How should the move-out documentation process work?

- **A.** Tenants manually create all rooms again during move-out.
- **B.** Automatically reuse the existing move-in room structure and allow tenants to upload new photographs.
- **C.** Automatically reuse the move-in room structure, display previous photographs as references and guide tenants to capture similar photographs during move-out.

**Answer**

> Q22.c

**Selected behaviour**

MoveProof brings forward the move-in room list. In each room, tenants can refer to the original photos while taking new ones from similar angles. The move-in photos remain available for comparison.

### Q23. How should users compare move-in and move-out photographs?

- **A.** Side-by-side photographs.
- **B.** Interactive before-and-after slider.
- **C.** Both side-by-side and interactive slider, with a toggle.
- **D.** AI-powered automatic damage detection and comparison.

**Answer**

> Q23.c

**Selected behaviour**

Tenants can switch between a side-by-side view and an interactive slider for the same pair of move-in and move-out photos.

**Proposed details**

Manual photo pairing and a side-by-side default were suggested. The handling of photos without a match remains open.

### Q24. How should the handover report be generated?

- **A.** Automatically generate a report containing all property records.
- **B.** Allow tenants to manually select every photograph and section.
- **C.** Automatically prepare a draft report and allow tenants to review, customise and generate the final report.

**Answer**

> Q24.c

**Selected behaviour**

MoveProof prepares a draft. The tenant reviews the contents, makes any changes and generates the final report. Under Q21, supporting documents stay private unless the tenant explicitly selects them for sharing.

**Proposed report contents**

Property details, move-in and move-out dates, room summaries, paired photos, available capture and upload dates, annotations, notes, explicitly selected supporting documents, the report generation date and acknowledgement status when available.

## Round 8 · Report sharing and landlord acknowledgement

### Q25. How should tenants share handover reports?

- **A.** Shareable web link only.
- **B.** Shareable web link and downloadable PDF.
- **C.** Shareable web link, downloadable PDF and direct email sharing.

**Answer**

> Q25.b

**Selected behaviour**

Tenants can share a web link to the final report and download a PDF. Under Q21, supporting documents remain private unless the tenant selects them for sharing. Direct email delivery from MoveProof was outside the chosen option.

### Q26. How should shared report links expire?

- **A.** Never expires unless manually revoked.
- **B.** Automatically expires after 30 days.
- **C.** Tenant selects 7, 15, 30 or 90 days, with the ability to revoke access anytime.

**Answer**

> Q26.c

**Selected behaviour**

Tenants choose a validity period of 7, 15, 30 or 90 days and can revoke the link early. Expired or revoked links no longer open the report. Revoking a link cannot remove PDF copies that someone has already downloaded.

**Proposed default**

Preselect 30 days. The default remains open for confirmation.

### Q27. How should landlord acknowledgement work?

- **A.** A simple Acknowledge Receipt button.
- **B.** Landlord enters their name, checks an acknowledgement checkbox and submits.
- **C.** Landlord enters their name, verifies their email through OTP and acknowledges receipt without creating an account.

**Answer**

> Q27.c

**Selected behaviour**

Viewing a report through a valid link remains account-free under Q3. To acknowledge receipt, the landlord enters their name, verifies their email address with a one-time password (OTP) and confirms receipt. No landlord account is required. Verification establishes access to that email address. It does not independently verify the name, property ownership or agreement with the report. This describes the Should Have feature in Q6.

**Proposed record fields**

Entered name, verified email address, acknowledgement date and time, report version and acknowledgement status.

## Round 9 · Notifications, report history and archiving

### Q28. What notifications should MoveProof provide?

- **A.** In-app notifications only.
- **B.** In-app and email notifications.
- **C.** In-app, email, SMS and browser push notifications.

**Answer**

> Q28.b

**Selected behaviour**

MoveProof supports in-app and email notifications. Q25 still applies to sharing a report. Sending a notification by email does not automatically send the report itself.

**Proposed events**

Property creation, incomplete documentation, upload failure, report generation, acknowledgement of receipt, approaching link expiry and upcoming permanent photo deletion. The event list, channels for each event and reminder schedule remain open.

### Q29. How should report history and version management work?

- **A.** Replace the previous report whenever a new report is generated.
- **B.** Maintain every generated report as a separate version with its creation date and acknowledgement status.
- **C.** Maintain separate report versions and provide a detailed change history highlighting differences between versions.

**Answer**

> Q29.b

**Selected behaviour**

Keep each generated report as a separate version with its own creation date and acknowledgement status. If a landlord acknowledges version 1, generating version 2 preserves version 1 and its acknowledgement. Version 2 starts without an acknowledgement.

### Q30. How should property archiving work?

- **A.** Automatically archive the property immediately after generating the move-out report.
- **B.** Allow tenants to manually archive the property whenever they choose.
- **C.** Suggest archiving after the move-out report is generated, but require tenant confirmation before archiving.

**Answer**

> Q30.c

**Selected behaviour**

After MoveProof generates a move-out report, it asks the tenant whether to archive the property. The property stays active until the tenant confirms. Under Q9, archiving preserves previous records and makes room for a new active property.

**Proposed archive rules**

Read-only access by default and restoration only when the tenant has no other active property remain proposals.

## Round 10 · Privacy, account deletion and retention

### Q31. How should MoveProof protect sensitive documents?

- **A.** Anyone with a valid report link can view explicitly shared documents.
- **B.** Anyone with a valid link can view the property report, but accessing sensitive supporting documents requires email OTP verification against the intended recipient's email address.
- **C.** Require email OTP verification before viewing any part of the report.

**Answer**

> Q31.b

**Selected behaviour**

A valid link opens the property report without an account. Only supporting documents the tenant explicitly shares under Q21 are eligible for access. Before a recipient opens a sensitive attachment, MoveProof verifies a one-time password sent to the intended recipient’s email address. Acknowledging receipt remains a separate action under Q27.

**Open detail for the PDF in Q25**

How should the downloadable PDF handle protected documents? One option is to omit their contents and provide links that require the same recipient verification.

### Q32. What should happen when a tenant deletes their account?

- **A.** Immediately delete all account data permanently.
- **B.** Provide a 30-day recovery period before permanent deletion.
- **C.** Allow tenants to export their data, confirm their identity, deactivate the account, immediately revoke shared links and provide a 30-day recovery period before permanent deletion.

**Answer**

> Q32.c

**Selected behaviour**

Offer the tenant an export before deletion. After the tenant verifies their identity and confirms deletion, deactivate the account and immediately revoke its shared links. The tenant has 30 days to recover the account. If the tenant does not recover it, permanently delete the account and its data, including archived records. This recovery period is separate from the photo Trash period in Q18.

### Q33. How long should MoveProof retain archived property records?

- **A.** 1 year after archiving.
- **B.** 3 years after archiving.
- **C.** 5 years after archiving.
- **D.** Until the tenant deletes the property or account, subject to the applicable retention policy.

**Answer**

> Q33.c

**Selected behaviour**

The five-year period starts on the date the tenant confirms archiving under Q30. It applies to archived properties. Deleting the account under Q32 can end retention earlier.

**Proposed details**

Advance reminders and a chance to export records before the five-year archive expiry remain proposals.

## Round 11 · Business model and monetisation

### Q34. What business model should MoveProof follow?

- **A.** Completely free.
- **B.** Freemium with optional premium features.
- **C.** One-time payment per property.
- **D.** Monthly or yearly subscription.

**Answer**

> Q34.b

**Selected model**

MoveProof will launch free under Q36. A later release will offer a free plan and an optional premium plan.

### Q35. How should the free and premium features be distributed?

- **A.** Approve the recommended structure.
- **B.** Modify the free and premium feature distribution.
- **C.** Keep everything free for the initial release and decide premium features later.

**Latest answer**

> Q35.as you suggested

**Approved plan structure · Option A**

| Feature | Free | Premium |
| --- | --- | --- |
| Login and signup | Included | Included |
| Active property | 1 | 1 |
| Move-in documentation | Included | Included |
| Move-out documentation | Included | Included |
| Photo annotations | Included | Included |
| Before-and-after comparison | Included | Included |
| Storage per property | 500 MB | 5 GB |
| Standard PDF report | Included | Included |
| Customised report layouts | Excluded | Included |
| Secure report sharing | Included | Included |
| Landlord acknowledgement | Included | Included |
| Document storage | Included | Included |
| Maintenance history | Excluded | Future |
| Security deposit tracker | Excluded | Future |

The table defines access by plan. Q6 still determines release priorities. Document storage and landlord acknowledgement remain Should Have features and will be available on both plans when released. Maintenance history and deposit tracking remain outside the MVP. The 10 MB limits in Q16 and Q20 apply per file. The storage allowances above apply per property.

### Q36. When should payment integration be introduced?

- **A.** Include payment integration in the MVP.
- **B.** Launch the MVP for free, validate the product with users and introduce payments in a future release.
- **C.** Introduce a free trial followed by mandatory payment.

**Answer**

> Q36.b

**Selected release sequence**

Launch a free MVP for user validation. Keep checkout and payment processing out of the first release. Introduce the premium plan and payments after validation. Pricing, billing frequency and payment provider are undecided.

## Round 12 · Technology stack and technical constraints

### Q37. What technology stack should MoveProof use?

- **A.** Approve the recommended technology stack.
- **B.** Modify specific technologies.
- **C.** Decide the technology stack later.

**Answer**

> Q37.a

**Approved technology choices**

| Category | Technology |
| --- | --- |
| Frontend framework | Next.js and React |
| Programming language | TypeScript in strict mode |
| Styling | Tailwind CSS |
| Component library | shadcn/ui |
| Icons | Lucide React |
| Animations | Motion |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Photograph and document storage | Supabase Storage |
| Form management | React Hook Form |
| Data validation | Zod |
| PDF generation | React PDF |
| Transactional emails | Resend |
| Hosting | Vercel |
| Package manager | pnpm |
| Version control | GitHub |
| Unit testing | Vitest and React Testing Library |
| End-to-end testing | Playwright |
| Code quality | ESLint and Prettier |

Exact versions and compatibility checks are pending for the agent instructions stage. The project remains in the planning phase.

### Q38. What devices should MoveProof prioritise?

- **A.** Desktop-first responsive web application.
- **B.** Mobile-first responsive web application.
- **C.** Desktop-only web application.

**Answer**

> Q38.b

**Selected behaviour**

MoveProof launches as a single responsive web app. Design for phones first, then adapt the layout for tablets, laptops and desktop monitors.

### Q39. How should MoveProof handle photograph storage and optimisation?

- **A.** Store original photographs without compression.
- **B.** Compress all photographs before storage.
- **C.** Preserve original photographs and generate optimised previews for the dashboard and comparison views.

**Answer**

> Q39.c

**Selected behaviour**

Keep each original photograph intact. Generate separate optimised previews for the property dashboard and the move-in and move-out comparison views.

**Open question**

Should generated previews count towards the tenant’s 500 MB free or 5 GB premium allowance per property under Q35? The operating budget will also need to account for preview storage.

## Round 13 · Product goals and measurable success metrics

### Q40. What should be the primary product goal?

- **A.** Help tenants organise rental property documentation.
- **B.** Help tenants prevent and resolve security deposit disputes through organised property records.
- **C.** Become an all-in-one rental property management platform.

**Answer**

> Q40.b

**Selected goal**

Help tenants prevent and resolve security deposit disputes through organised property records. The pilot measures whether tenants can create, retrieve and share records. The effect on actual deposit disputes will need longer-term evaluation.

### Q41. What should our user experience success metrics be?

- **A.** Approve all recommended targets.
- **B.** Modify specific targets.
- **C.** Decide targets after conducting preliminary user research.

**Answer**

> Q41. as suggested

**Approved targets for the first usability test with representative tenants**

| Task or measure | Target |
| --- | --- |
| Create an account | Within 2 minutes |
| Create a property | Within 3 minutes |
| Upload the first photo successfully | Within 1 minute of opening a room |
| Document a five-room apartment | Within 15 minutes |
| Find a previously uploaded photo | Within 30 seconds |
| Generate a handover report | Within 1 minute of completing documentation |
| Share a report | Within 30 seconds |
| Complete core tasks without assistance | At least 90% of attempts |
| User satisfaction | At least 4.5 out of 5 |

### Q42. What should our product success metrics be?

- **A.** Approve these proposed targets.
- **B.** Modify specific targets.
- **C.** Focus only on usability testing metrics for now.

**Answer**

> Q42.a

**Approved targets for the first 90 days after MVP launch**

| Measure | Target |
| --- | --- |
| Registered users | 100 |
| Users creating their first property within 24 hours of registration | At least 75% |
| Users uploading at least one photo within 24 hours of registration | At least 70% |
| Users completing move-in documentation within 7 days of property creation | At least 60% |
| Successful photo uploads, including retries | At least 99% |
| Successful report generation attempts | At least 98% |
| Survey respondents who would recommend MoveProof | At least 80% |
| Confirmed incidents of unauthorised data access | 0 |

All values in Q41 and Q42 are proposed targets. No test results or launch data have been recorded.

## Round 14 · Ownership, launch and remaining product rules

### Q43. Product ownership and launch market

Please confirm these details and specify the owner's name.

| Proposed detail | Value presented in the question |
| --- | --- |
| Product name | MoveProof |
| Product owner | Your name — please specify |
| Product type | Consumer PropTech web application |
| Initial target market | India |
| Initial language | English |
| Product version | 0.1 |
| Project type | Personal portfolio project |

**Answer**

> Q43. Owner name: Ananya Bhuyan
>      Other proposed details:fill this

**PRD interpretation**

Ananya Bhuyan is the named owner. The draft uses the proposed details above at the owner's request. India and English define the initial launch scope. The platform remains the mobile-first responsive web application selected in Q38.

### Q44. What should be the initial monthly operating budget?

- **A.** ₹0 — Use free-tier services wherever possible.
- **B.** Up to ₹2,000 per month.
- **C.** Up to ₹5,000 per month.
- **D.** Decide after technical feasibility and cost analysis.

The recommendation was D, with a preference for free-tier services during development and validation.

**Answer**

> Q44.d

**Selected approach**

A monthly cap has yet to be set. Compare storage, processing, delivery, hosting and email costs before choosing one. Free access for tenants under Q36 is separate from the cost of operating MoveProof.

### Q45. Should we approve the following remaining product rules and edge cases?

| Situation | Recommendation presented |
| --- | --- |
| Last photograph deleted from a completed room | Mark the room incomplete. |
| Duplicate photograph uploaded | Warn the user before saving. |
| Original photograph timestamp unavailable | Display “Capture date unavailable”. |
| No matching move-in photograph | Allow independent move-out documentation. |
| Sensitive documents in PDF reports | Include protected links requiring verification. |
| Generated image previews | Exclude them from the user's storage allowance. |
| Storage limit reached | Notify the tenant and prevent additional uploads until space is available. |
| Shared report link expiry | Default to 30 days. |
| Archived property | Make it read-only by default. |
| Restore archived property | Allow only when there is no other active property. |
| Archive retention approaching expiry | Notify the user and offer data export. |
| Photograph included in a shared report deleted | Warn the tenant and revoke affected links before deletion. |
| Unresolved technical decisions | Document them as open questions and assumptions. |

- **A.** Approve all recommendations.
- **B.** Modify specific recommendations.

**Answer**

> Q45.as you suggest

**PRD interpretation**

The recommendation was to approve the listed rules. The draft applies all 13. This resolves the corresponding open points from Q18, Q23, Q26, Q30, Q31, Q33 and Q39. It leaves other proposals, such as the exact property fields and manual photo pairing, subject to review.

**Photo pairing update (Q23 and Q45).** The [fix-log decision](fix-log.md) superseded the original manual-only pairing proposal. [PRD v0.3, F05](../moveproof-prd-v0.3.md) calls for suggested matches that tenants can confirm, change or leave unpaired. Manual selection remains available.

## Reading the decision history

- The quoted responses are the owner's replies. Explanations and option summaries are planning notes.
- Q1's follow-up moves sign-in to Must Have. Q4–Q6 use the owner's combined approval.
- The first reply for Q35 was “Q35.b”. The later “Q35.as you suggested” supersedes it. Q34 and Q36 remained B.
- Q41 and Q42 define targets. There are no measured results yet.
- All 45 discovery questions have a response. Unconfirmed details are tracked separately in Layer Five of the draft PRD.
