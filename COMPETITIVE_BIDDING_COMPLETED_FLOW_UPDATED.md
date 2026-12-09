# COMPETITIVE BIDDING MODULE
## Completed Development Flow, Test Accounts, Routes, and Manual Verification

**System:** Procurement Management System (Laravel 11)  
**Procurement Mode:** 7 — Competitive Bidding  
**Synthetic Project Type:** Goods  
**Synthetic PR:** `TEST-CB-0001`  
**Updated:** December 9, 2026  
**Scope:** Isolated Laravel/SQLite testing and MySQL integration-preparation documentation; **not production authorization**.

---

## 1. Development Flowchart

```mermaid
flowchart TD
    A["Approved PPMP · Existing Procurement"]
    B["PR Creation · Existing Procurement"]
    C["Budget Review and Treasury Certification"]
    D["PR Verification, Approval and Numbering"]
    E["BAC Procurement Mode Review · Mode 7"]
    F["CB-DEV-002 · Publication · Status 81"]
    G["CB-DEV-003 · Eligibility Receipt Register · Status 83"]
    H["CB-DEV-005 · Goods Opening Draft · Versions 1–2"]
    I["CB-DEV-006 · Solicitation and Custody"]
    J["CB-DEV-007 · Readiness · 1 Satisfied / 12 Unresolved"]
    K["CB-DEV-008 · Session Preparation · Version 3"]
    L["CB-DEV-009 · Isolated Goods Opening Simulation"]
    L1["Session → Package Hold → Package Reconciliation"]
    L2["Technical Hold → Technical Reassessment → Financial Exercise"]
    M["Current authoritative fixture · Status 83 / Location 6 / Active History #9"]
    N["Future · Authorized Public Bid Opening / Stage 84"]
    O["Future · Evaluation, Post-Qualification, Award, NOA, PO, NTP"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
    K -. "separate training only" .-> L
    L --> L1 --> L2
    K --> M
    M -. "not yet implemented or authorized" .-> N -.-> O

    classDef upstream fill:#e7edf5,stroke:#7890ac,color:#18283e
    classDef done fill:#dff4e8,stroke:#329668,color:#123b28
    classDef pending fill:#fff0d6,stroke:#d18a22,color:#6a4107
    class A,B,C,D,E upstream
    class F,G,H,I,J,K,L,L1,L2 done
    class M,N,O pending
```

**Legend:** Blue = existing upstream Procurement flow; green = developed/tested isolated components; yellow = held authoritative state or future operational stages. Supporting pages (draft, custody, readiness, preparation) are **not separate official procurement status transitions**. Simulation events are stored separately and **do not advance** the PR.

---

## 2. Synthetic Login Accounts

| Role | Login Email | Synthetic Role ID | Responsibilities in isolated testing |
|---|---|---:|---|
| BAC Secretary | `secretary@bidding.test` | 11 | Publication drafts, receipt registration, preparatory records, and simulation event entry |
| BAC Chairman | `chairman@bidding.test` | 12 | Publication/receipt administrative review; inspection-only in opening preparation and simulation |
| BAC Admin | `admin@bidding.test` | 3 | Authorized synthetic Publication completion; inspection-only in opening preparation and simulation |

**Passwords:** Use the existing synthetic fixture password in `manual-bidding-test/state/test-password.txt`. Never include the password in this document. These are **test identities**, not verified production accounts. Account switching in the training site may involve a new browser/incognito session; the training UI has no Logout button.

---

## 3. Completed Development Milestones

### CB-DEV-002 — Publication

- **Stage:** Status 81 in the isolated modern workflow.
- **Route:** `/bac/publications/1`
- **Secretary:** prepare/update dossier, upload proofs, submit.
- **Chairman:** return for clarification or administratively verify.
- **BAC Admin:** complete the synthetic Publication stage where authorized.
- **Verification:** Publication event sequence completed in fixture; successor entered synthetic status 83.

### CB-DEV-003 / 003A / 003B — Eligibility Receipt Register and Evidence Validation

- **Route:** `/bac/eligibility/1`
- **Secretary:** register and submit bidder receipt.
- **Chairman:** return/resubmission review, administrative verification.
- **BAC Admin:** read-only.
- **Fixture receipt:** `TEST-BID-REC-001`; bidder: Northstar ICT Trading (synthetic).
- Administrative verification **does not** mean an official eligibility pass/fail finding.
- Receipt evidence includes SHA-256 verification and nullable historical `uploaded_bytes`.

### CB-DEV-004 — Goods / Infrastructure / Consulting Opening Design

- Design audit and class/method-specific process analysis only; **not** an executable opening approval.

### CB-DEV-005 — Goods Opening Draft Register

- **Route:** `/bac/opening-drafts/1`
- **Secretary:** append draft notes; **Chairman/Admin:** inspect.
- Version 1: general opening note; Version 2: receipt-specific reconciliation note.
- No sealed contents opened and no transition from 83.

### CB-DEV-006 — Solicitation and Sealed-Package Custody

- **Route:** `/bac/goods-custody/1`
- **Secretary:** source revisions and synthetic custody records; **Chairman:** administrative review; **Admin:** inspect.
- Solicitation `TEST-GOODS-SOL-001`, **Revision 2**; planned opening **December 10, 2026, 10:00 AM**, synthetic venue.
- Synthetic lot `LOT-001`, ABC **₱1,300,000.00**.
- Package `TEST-PKG-LOT001-001` linked to receipt `TEST-BID-REC-001`.
- Official clock, real custody chain and bid admission remain unverified.

### CB-DEV-007 — Goods Opening Readiness

- **Route:** `/bac/goods-readiness/1`
- Read-only readiness assessment: **13 prerequisites**, **1 administratively satisfied**, **12 unresolved**.
- The satisfied item is only the administrative provenance of the solicitation revision. **Actual opening remains blocked**.

### CB-DEV-008 — Goods Opening Session Preparation

- **Route:** `/bac/opening-preparation/1`
- **Secretary:** draft proposed session/agenda/attendance/quorum/observer/recusal/checklist/minutes/evidence-gap records; **Chairman/Admin:** read-only.
- Session `TEST-OPEN-SESSION-001` recorded as **Version 3** (continuing opening-draft Versions 1 and 2).
- **Verification:** 28 tests / 304 assertions; 12/12 final read-only checks passed; earlier evidence integrity and historical versions preserved.
- Draft attendance and quorum do **not** establish official BAC authority.

### CB-DEV-009 — Goods Public Bid Opening **Simulation**

- **Register:** `/training/goods/1`
- **Training abstract:** `/training/goods/1/abstract`
- **Port:** `18748`
- **Own disposable event table:** `simulation_opening_events` in `simulation.sqlite`; source fixture read-only.
- **Secretary:** training-session, package, technical checklist/reassessment and fictional financial entries.
- **Chairman/Admin:** view only.
- **CB-DEV-009A:** adapted simulation pages to the GSO Procurement seal, BAC blue sidebar, header, and warning/watermark; 4 integration tests / 77 assertions reported.
- **CB-DEV-009B:** append-only `package_reconciliation` after package hold; 5 isolated tests / 126 assertions reported.
- **CB-DEV-009C:** append-only `technical_reassessment` after technical hold; 7 isolated tests / 188 assertions reported.
- No official opening, stage advance, award or real bidder decision is implemented by this training feature.

---

## 4. Route Directory and Server Startup

| Module | Route | Environment note |
|---|---|---|
| Publication | `/bac/publications/1` | Earlier isolated Laravel fixture |
| Receipt register | `/bac/eligibility/1` | Earlier isolated Laravel fixture |
| Opening draft | `/bac/opening-drafts/1` | Earlier isolated Laravel fixture |
| Solicitation and custody | `/bac/goods-custody/1` | Earlier isolated Laravel fixture |
| Readiness | `/bac/goods-readiness/1` | Earlier isolated Laravel fixture |
| Preparation | `/bac/opening-preparation/1` | CB-DEV-008 isolated fixture |
| **Training register** | `/training/goods/1` | **CB-DEV-009 isolated server, port 18748** |
| **Training abstract** | `/training/goods/1/abstract` | **CB-DEV-009 isolated server, port 18748** |

From the repository root (`C:\Users\marka\Desktop\procurement`):

```powershell
python -B audit-reports/phase-5-bidding-development/simulated-public-opening/manual/environment.py start
```

Open `http://127.0.0.1:18748/training/goods/1`.

To stop:

```powershell
python -B audit-reports/phase-5-bidding-development/simulated-public-opening/manual/environment.py stop
```

If Windows reports port 18748 in use, check whether the server is already running before restarting. Earlier module URLs may not be served from this same port.

---

## 5. CB-DEV-009 — Completed Manual Browser Test Record

**Test session:** `SIM-GOODS-001`  
**Synthetic PR:** `TEST-CB-0001`  
**Manual test period:** December 4–9, 2026  
**Actor for appended training events:** BAC Secretary, User #11

| Event version | Training event | Recorded exercise outcome | Browser result |
|---:|---|---|---|
| 1 | Session exercise | Fictional session, LCRB exercise method | Recorded |
| 2 | Package exercise | Receipt reconciliation `unresolved`; admission `hold` | Recorded; later forms blocked |
| 3 | Package reconciliation | `matched` / `continue`, synthetic explanation | Appended; technical form unlocked |
| 4 | Technical exercise | `TEST-DOC-001` observed `absent`; finding `hold` | Recorded; financial form blocked |
| 5 | Technical reassessment | Same original checklist item updated `present`; finding `continue` | Appended; financial form unlocked |
| 6 | Financial exercise | Fictional **₱1,150,000.00** training amount | Recorded |

The recorded amount is not a real quotation, bid, official opening price, award evaluation or vendor commitment. The two historical holds were **retained**, not overwritten.

### Training Abstract — Browser UI Inspection

Screenshots showed:

- GSO Procurement blue navigation and simulation-only warning.
- Visible **`TRAINING / SIMULATION — NOT FOR PROCUREMENT USE`** notice.
- Synthetic PR/process/round/source/package/receipt identity.
- Readiness: **1 administratively satisfied, 12 unresolved**.
- The complete chronology from Version 1 through Version 6.
- Original package hold and technical hold plus later append-only reconciliation/reassessment.
- Fictional financial amount **₱1,150,000.00**.

**Result:** Abstract content and watermark visually verified. This does not establish legal or operational validity.

### Role-Based Browser UI Inspection

| Role | Evidence seen during manual testing | Result / scope |
|---|---|---|
| **Secretary** (11) | Entered six training events through the forms; viewed training abstract | **PASS — UI sequence** |
| **Chairman** (12) | Header showed BAC Chairman; six historical records visible; no append forms on inspected view | **PASS — UI inspection** |
| **Admin** (3) | Admin-side screenshot showed end of chronology, Versions 5 and 6 and no append form in visible section | **PASS — visible read-only portion; header/full-page role and server-side access not re-verified from this screenshot alone** |

The implementation test suite previously asserted Secretary-only POST authorization and Chairman/Admin read-only restrictions. The manual screenshots alone **do not constitute a direct HTTP POST denial test**.

### Manual Testing Outcome

- **Training workflow: completed through fictional financial exercise.**
- **Secretary: complete browser-entry scenario observed.**
- **Chairman: read-only interface observed.**
- **Admin: read-only section observed; full role/access check can be included in the final automated/read-only audit.**
- **Training abstract: six-event chronology observed.**
- **Final independent read-only database verification: pending** (do not mark it passed until Codex actually performs it).

### Recommended Final Codex Audit

Run an **independent, strictly read-only** verification of the six `simulation_opening_events`, version ordering and references, actor roles, financial amount and synthetic acknowledgment, abstract visibility, source fixture/protected hashes, and absence of actual PR/status/history writes. Confirm authoritative PR stays mode 7/status 83/location 6/active history #9 and readiness remains 1/12. Recheck role authorization from server-side code/tests. Do **not** reset the fixture, submit forms, connect to MySQL, migrate, or run Git operations. Save a final report under `audit-reports/phase-5-bidding-development/simulated-public-opening/`.

---

## 6. Current Authoritative Synthetic Transaction State

| Item | Value |
|---|---|
| PR | `TEST-CB-0001` |
| Classification | Goods |
| Procurement mode | 7 — Competitive Bidding |
| Round | 1 |
| Current authoritative status | **83** — Eligibility Screening in the current test code |
| Location | **6** |
| Only active transaction history | **#9** |
| Publication | Synthetic completed |
| Receipt | Administratively reviewed |
| Solicitation | Revision 2 recorded |
| Sealed package | Administrative custody record only |
| Opening preparation | Version 3 |
| Training simulation | **Six events completed** in separate disposable database |
| Readiness | **1 satisfied / 12 unresolved** |
| Actual public opening / 83 → 84 | **Not implemented or authorized** |

This authoritative state is based on previously reported fixture verification, not a new database query performed for this Markdown update.

---

## 7. MySQL Integration Preparation Status

### Completed Documentation

- **Phase B:** Nine MySQL integration-readiness audit reports.
- **Phase B-01:** Five schema-contract and status-reconciliation preparation reports.

### Still Outstanding

1. Current deployment **schema-only**, authorized sanitized export.
2. Canonical `procurement_process_records` foundation migration/DDL.
3. Dated meaning of status IDs (historical 81–89 labels differ from modern code), including effective cutover and implications for old history.
4. Parent table/FK/index/engine/collation compatibility.
5. Approved default-deny staging authorization and navigation by BAC role.
6. Publication evidence-download SHA-256/length revalidation.
7. Independent InnoDB transaction/concurrency regression tests.
8. Segregated synthetic MySQL staging infrastructure and rollback rehearsal.

**Decision:** Schema discovery/offline comparison may proceed with authorized sanitized metadata; **MySQL migrations, staging writes and production activation remain on hold**.

---

## 8. Future Operational Development (Not Yet Completed)

- Independently approved real Goods public-opening controls, attendance/quorum evidence, custody, authority and official checklist.
- Verified process/status dictionary mapping before safe workflow stage changes.
- Class- and advertised-method-specific opening, evaluation and post-qualification.
- Award, Notice of Award, Purchase Order and Notice to Proceed after appropriate approved workflow.

**The completed training simulation does not resolve any of the twelve actual public-opening prerequisites.**

---

## 9. Safety and Scope Reminder

1. Preserve real PR **#8214** and the operational MySQL `procurement` database.
2. Do not change PPMP, PR creation/approval/numbering, Budget, Treasury, SVP/Negotiated, Direct Acquisition or other upstream workflows to accommodate this isolated training scenario.
3. Never reinterpret administrative review, proposed quorum, synthetic checklist results or a fictional financial amount as official BAC action.
4. Preserve evidence and version/event histories. No deletion or rewriting of held events.
5. Do not advance status 83 to 84, run migrations, or enable production bidding actions without separate approvals and appropriate testing.
6. Keep synthetic training records and protected SQLite fixtures separate.

**Project summary:** Competitive Bidding preparatory components CB-DEV-002 through CB-DEV-008 were implemented/tested in isolation; CB-DEV-009 with hold reconciliation and technical reassessment reached a completed **six-event browser simulation**; MySQL integration remains in the schema-discovery/preparation phase.
