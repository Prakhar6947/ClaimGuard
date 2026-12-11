# ClaimGuard — Technical Design Document (TDD)

**Zero-Deduction Cashless Claims & TPA Tracking Workspace**  
**Brief:** Brief #4 — Company A, Nashik  
**GitHub repository:** https://github.com/Prakhar6947/ClaimGuard  
**Author:** Prakhar Gupta (individual submission)

---

## 1. Executive Summary and Business Case

Company A is a 180-bed multispeciality hospital in Nashik with 520 staff and INR 110–130 crore annual revenue. About 60% of inpatients are cashless insured. A 9-member insurance desk handles 650 cashless admissions a month across 20+ insurers and TPAs. Pre-authorisation forms are typed by hand, doctors' notes are scanned and emailed, statuses live in Excel and doctors are chased on WhatsApp.

**Baseline arithmetic** (all inputs from the brief): 650 admissions × 12 = 7,800 claims/year; × INR 85,000 average bill = **INR 66.3 crore billed per year**.

| Problem | Brief-based math | Annual impact | How ClaimGuard responds |
| :--- | :--- | :--- | :--- |
| **Missing-document deductions** | 0.8% of INR 66.3 Cr lost to omitted mandatory reports | **INR 53.04 lakh** | Checklist rule engine and submission gatekeeper: status moves to `PREAUTH_SENT` or `FINAL_BILL` are rejected with **HTTP 422** until every mandatory slot is verified or waived with an audited reason. |
| **TPA query rework** | 30% of claims (2,340/yr) × 1.5 h × INR 300/h | **INR 10.53 lakh** | Two-pane query inbox: AI summary, flagged checklist slot, drafted reply, and a 30-second mobile doctor sign-off link instead of WhatsApp. |
| **Discharge delay** | Average 4.5 h vs. the 3 h IRDAI expectation | **Target below 2.5 h** | Two separate SLA clocks (hospital prep vs. TPA wait) and a one-click merged PDF packet. |

Total avoidable annual loss addressed: INR 53.04 lakh + INR 10.53 lakh = **INR 63.57 lakh**. These are estimates derived from the brief's own figures, not measurements from a pilot.

> **Core build (the slice that works end to end):**  
> Admit patient → upload documents → AI classifies and extracts → staff confirm or correct → checklist shows gaps → gatekeeper allows submission → merged TPA PDF is compiled → TPA query arrives, is summarised and answered with doctor sign-off.

---

## 2. Labelled Assumptions

Per the project rules, every assumption that goes beyond the text of the brief is listed here.

| ID | Area | Assumption and rationale |
| :--- | :--- | :--- |
| **ASM-01** | Checklist rules | Rules follow **three tiers of specificity**: universal base rules, insurer-wide rules, and procedure-specific overrides (insurer + procedure). The most specific rule for a document type wins. This avoids duplicating universal KYC rules across 20+ insurers and 50+ procedures. |
| **ASM-02** | Turnaround clocks | Each claim carries **two isolated timers**: hospital delay (admission or query arrival until packet sent) and TPA delay (packet sent until decision). This shows whether a late discharge came from the desk or the insurer. |
| **ASM-03** | AI uncertainty | A document classified with confidence below **0.75** (configurable) goes to an "Unsure / Needs Manual Slot" tray and never fills a mandatory slot automatically. |
| **ASM-04** | Field pre-fill | All AI-extracted fields start as `PENDING`. The gatekeeper treats pending fields like missing documents until staff confirm or edit them. |
| **ASM-05** | AI without a key | With a Gemini API key the backend calls a multimodal model with a structured JSON schema. Without one, a deterministic analyzer is used so reviewers can reproduce every case offline. |
| **ASM-06** | TPA emails | Inbound emails are simulated through a webhook endpoint triggered from the demo toolkit. No live IMAP or SMTP is connected. |
| **ASM-07** | Doctor sign-off | Doctors receive a claim-scoped magic-link token that opens a phone-sized screen, with no desktop login. In the demo this is a simulated link, not a delivered SMS or email. |
| **ASM-08** | DPDP Act 2023 | Policy numbers are masked by default. Revealing one writes an append-only audit record with actor and timestamp. India hosting is a deployment recommendation, not something demonstrated here. |
| **ASM-09** | PDF packet | The packet is one cover and checklist-index page generated in code, followed by the verified PDF documents appended in checklist order. Per-TPA ordering is modelled as a single sequence in this version. |
| **ASM-10** | Sample data | All patients, claims, insurers and documents are synthetic. Names, UHIDs and amounts (e.g. claim `CLM-3381`, INR 78,500) are invented for demonstration. |

---

## 3. Architecture

### 3.1 System overview

```mermaid
flowchart TB
    Client["Client tier — Next.js 15 (App Router, TypeScript, Tailwind)<br/>Claims workbench (table and kanban) · slide-over claim drawer with drag-and-drop slots · AI review panel · two-pane TPA query inbox · mobile doctor sign-off · analytics and audit views"]
    App["Application tier — FastAPI (Python 3.11) + Pydantic v2<br/>Auth and RBAC guard · three-tier checklist engine and gatekeeper · AI service (classify, extract, summarise) · PDF dossier compiler (ReportLab + pypdf) · DPDP audit logger"]
    Data["Data tier — SQLAlchemy 2.0<br/>PostgreSQL 16 via Docker Compose, or SQLite by default · file storage for sample documents · seeded demo claims, rules and users"]

    Client -->|REST JSON, JWT bearer, multipart upload| App
    App -->|ORM queries, document files| Data
```

### 3.2 Technology choices

| Layer | Choice | Alternative | Why it fits this client |
| :--- | :--- | :--- | :--- |
| **Frontend** | Next.js 15, TypeScript, Tailwind | Vite SPA | Typed contracts mirroring backend schemas; responsive drawer layouts for ward doctors on phones. |
| **Backend** | FastAPI, Pydantic v2 | Node / Express | Strong Python libraries for PDF work and LLM clients; request validation and OpenAPI docs come for free. |
| **Database** | SQLAlchemy 2.0 with PostgreSQL 16 or SQLite | MongoDB | Claims need relational integrity across insurers, procedures, rules and audit logs. SQLite fallback lets a reviewer run the app with zero setup. |
| **PDF compiler** | ReportLab + pypdf | Headless Chromium | No browser dependency, small footprint and fast merging. Timings are a design expectation to be measured, not a published benchmark. |
| **AI** | Gemini multimodal API with deterministic fallback | Single hosted model only | The product still works and stays testable when the key is missing or the API is down. |

---

## 4. Data Model

The schema has eleven relational tables (ten core domain tables plus the audit log). The checklist rule table is the heart of the engine.

| Table | Purpose and key relations |
| :--- | :--- |
| `users` | Staff accounts with role `DESK_EXEC`, `DESK_HEAD` or `DOCTOR`; bcrypt password hashes. |
| `insurers` | Insurers and TPAs (20+ in the real hospital; a representative subset is seeded). |
| `procedures` | Planned procedures such as gall bladder removal or dengue admission. |
| `checklist_rules` | Required document types. Nullable `insurer_id` and `procedure_id` encode the three tiers (`ASM-01`). |
| `claims` | One cashless admission: patient, insurer, procedure, status, estimated bill, both SLA timers, doctor token. |
| `claim_checklist_items` | Per-claim resolved slots with state (missing, uploaded, verified, waived), waiver reason, and optional link to a document. |
| `claim_documents` | Uploaded files with AI-assigned type, confidence and `needs_manual_sorting` flag. |
| `claim_extracted_fields` | AI-extracted values with source snippet and state `PENDING`, `CONFIRMED` or `EDITED`. |
| `tpa_queries` | Inbound query text, AI summary, linked checklist slot, drafted reply, doctor sign-off state. |
| `claim_timeline_events` | Human-readable activity feed per claim. |
| `audit_logs` | Append-only record of sensitive actions (e.g. policy number unmasking) with actor and timestamp. |

**Relationships:** An insurer and a procedure each have many checklist rules and many claims. A claim has many checklist items, documents, extracted fields, TPA queries and timeline events. A checklist item points to at most one document. A user is the actor on many audit records.

---

## 5. Main Flows

### 5.1 Checklist resolution and submission gate

1. On admission, the engine selects rules for the claim's insurer and procedure. For each document type it keeps the most specific rule (procedure-specific, then insurer-wide, then universal).
2. Uploaded documents fill slots; the UI shows remaining gaps live.
3. When staff move a claim to `PREAUTH_SENT` or `FINAL_BILL`, the gatekeeper checks that every mandatory slot is verified or waived and that no AI field is still `PENDING`.
4. If not, the API returns **HTTP 422** listing exactly what is missing. Only a `DESK_HEAD` can waive a slot, and a reason is required and logged.

### 5.2 Document upload and AI review

`Upload → AI returns document type, confidence, extracted fields and a source snippet per field → if confidence is at least 0.75 the document fills its slot, otherwise it enters the manual tray → staff confirm, edit, or drag it to the correct slot.`

### 5.3 TPA query handling

`Inbound email (simulated webhook) → AI summary and flagged checklist slot → drafted reply → doctor opens a phone-sized link to approve the clinical justification → reply is sent and the hospital SLA clock stops.`

### 5.4 Packet compilation

Page 1 is a cover sheet and verified-document index drawn with ReportLab. The verified PDFs are then appended in checklist order with `pypdf`. The result is previewed in the drawer and downloadable.

### 5.5 Privacy flow

Policy numbers display masked (for example `XXXX-XXXX-3381`). The *Reveal* action calls an audit endpoint that writes an append-only record before returning the value.

---

## 6. How the AI Works, and What Happens When It Is Wrong

| Task | Behaviour |
| :--- | :--- |
| **Classify document** | Returns a type and a confidence score. Below 0.75 the document is quarantined and never fills a mandatory slot (`ASM-03`). |
| **Extract fields** | Each field carries the exact source snippet from the document so staff can verify it at a glance. All fields start `PENDING` (`ASM-04`). |
| **Summarise TPA query** | Produces a short summary, picks the likely missing checklist slot and drafts a reply. A human still edits and sends. |
| **Model unavailable** | With no key, or on API error or timeout, the deterministic analyzer is used and the UI states which engine produced the result (`ASM-05`). |

**Principle:** the AI proposes, a human disposes. Uncertainty is surfaced, never hidden, and no AI output can alone satisfy the submission gate.

**Known limit:** the confidence score is the model's self-reported value (or a fixed value in the offline analyzer); it is not statistically calibrated. Calibrating it on real labelled hospital documents is a next step.

---

## 7. UI and Design Decisions

The interface follows a dense, calm "Linear-style" clinical look: neutral surface colours, one accent colour, clear status chips, and generous spacing. It has eight screens.

| Screen | Design reasoning |
| :--- | :--- |
| **Sign-in** | One-click demo persona cards so a reviewer can try all three roles quickly, plus a normal email and password form. |
| **Claims workbench** | Table and kanban views of the same data; desk staff scan by status, SLA badge and gap count. A command palette (`Ctrl`/`Cmd+K`) gives fast navigation. |
| **New admission modal** | Short form with validated inputs; creating a claim immediately generates its checklist. |
| **Claim drawer** | Slides over the list so context is not lost. Left: checklist slots with drag-and-drop. Right: document preview, extracted fields with snippets, and the packet preview. |
| **TPA query inbox** | Two panes: list with countdown badges, and detail with AI summary above the verbatim email so nothing is hidden behind the summary. |
| **Doctor mobile sign-off** | Single-column, large tap targets, minimum content: the question, the draft justification and Approve. |
| **Analytics** | Deduction and SLA view for the Desk Head, separating hospital time from TPA time. |
| **Rules and audit** | Rule configuration across the three tiers and a read-only audit trail. |

All screens include loading, empty and error states, and work at phone width. Drag-and-drop uses native HTML5 events and also offers a menu-based "move to slot" alternative for touch and keyboard users.

---

## 8. Security and Testing

- **Authentication:** bcrypt password hashing and signed JWT sessions with an expiry.
- **Access control:** role checks on every protected route (for example, only `DESK_HEAD` may waive slots or edit rules; a doctor token only reaches its own claim). Wrong role returns **HTTP 403**.
- **Input validation:** Pydantic schemas on every request; upload type checks.
- **Secrets:** none in the repository; configuration is read from environment variables (names listed in `deployment.md`).
- **Data:** all demo patients are synthetic.
- **Automated tests:** ten pytest cases covering rule specificity resolution, gatekeeper HTTP 422, AI low-confidence quarantine, pending-field blocking, RBAC 403, PDF merge page count and the DPDP audit record. CI runs them with a frontend build on every push.

---

## 9. What I Cut and What Comes Next

| Cut for this version | Next step |
| :--- | :--- |
| **Live email (IMAP/SMTP) ingestion** | Mailbox integration with thread matching to claims. |
| **Real SMS or WhatsApp delivery of doctor links** | Signed expiring links sent through an approved gateway. |
| **Per-TPA packet format templates** | Configurable ordering and naming per insurer portal. |
| **Hospital information system integration** | Pull admission and billing data instead of typing it. |
| **Calibrated AI confidence** | Evaluate on a labelled document set and tune the threshold per document type. |
| **Production deployment** | Containerised hosting in an Indian cloud region with managed PostgreSQL, backups and monitoring. |

---

## 10. Honest Limitations

- The business-case figures are estimates computed from the brief; they are not measured outcomes.
- The product has not been deployed, load-tested, or reviewed against a real TPA's submission requirements.
- Handwriting extraction quality depends on the model; the offline analyzer only recognises the bundled sample documents.
- Compliance statements describe design intent for the DPDP Act 2023, not a legal certification.
