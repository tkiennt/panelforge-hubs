# Target Workflow — December 2026

This is the business target from the audit brief, adjusted by Kiên's recorded decisions (backlog `TASK-10.1`). Where the brief and a decision disagree, both are shown and the item is marked **⚠ confirm** (see WORKFLOW_AUDIT §5).

## 1. Roles

| Role | Does | Never does |
|---|---|---|
| Writer | Writes and submits scripts. Defines Bible entities and Eras. Marks Crowd/Extra. References entity + Era in the script. Leaves advisory comments. | Approve anything. Edit dialogue after Start Production (decision of 01/12(a)). |
| Artist | Era designs, which go to Canon Review. Pencil, with panels. Ink after Pencil approval. Optional Color. Final artwork. Revisions. | Lettering, translation or handover. |
| Letterer | Works in the dedicated Lettering Workspace: on the Original Edition by default, and on localized editions opened by the Producer. Translates manually or automatically (machine translation is Letterer-only, decision 4). Adjusts localized bubble layout. Submits pages and editions. | Open new languages. |
| Editor | Three mandatory gates: (1) Canon Review per Era, (2) Pencil Review, (3) Edition Review, separate for the Original and for each localized edition. Requests targeted revisions. | Approve scripts. |
| Producer | Views and comments on scripts (non-blocking). Checks readiness. Starts production. Assigns Artist and Letterer. Opens localized editions and assigns their Letterers. Monitors quota. Hands over each approved edition. | Bypass Editor gates (⚠ confirm: the code lets the Producer approve Pencil/Letter). |
| Publisher | Receives handed-over editions. Sets release metadata and per-edition pricing (VND only, decision 10). Publishes per edition. Sends incomplete handovers back. | Bypass editorial approval. |
| Admin | Configures translation providers and quota. | Studio approvals. Opening editions or changing translators (decision dated 01/12). |

## 2. Flow

```mermaid
flowchart TD
    S1["Writer submits script"] -->|"Producer may view/comment (non-blocking)"| S2["Script requirement satisfied"]
    E1["Artist submits Era design"] --> E2{"Editor Canon Review (per Era)"}
    E2 -->|Revision Required| E1
    E2 -->|Canon Locked| E3["Era locked (new Eras don't affect it)"]
    S2 --> RD{"Readiness (backend):<br/>script submitted AND every non-Crowd entity referenced<br/>in THAT script → valid Era → Canon Locked<br/>(empty set OK; actionable reasons)"}
    E3 --> RD
    RD -->|Start Production| PEN["Pencil (per page)"]
    PEN --> PR{"Editor Pencil Review (per page)"}
    PR -->|Revision| PEN
    PR -->|Approved page| INK["Ink → optional Color (monochrome skips) → Final"]
    PR -->|Approved page| OL["Original lettering (Letterer)"]
    PR -.->|"Pencil approved on all pages (decision of 01/12(b))"| LOC
    INK --> FIN["Final artwork (shared by all editions)"]
    OL --> OER{"Editor Edition Review — Original"}
    FIN --> OER
    OER --> RH1["Ready for Handover (Original)"]
    subgraph LOC["Localized edition (opened by Producer only)"]
        L1["Letterer translates (manual / accept AiSuggestion)"] --> L2["Adjust per-language bubble layout"]
        L2 --> L3["Submit"] --> LER{"Editor Edition Review — this language"}
        LER -->|Revision| L1
        LER --> RH2["Ready for Handover (this edition)"]
    end
    RH1 --> HC{"Producer completeness check → Hand over (idempotent, per edition)"}
    RH2 --> HC
    HC --> PB{"Publisher: metadata + per-edition price → Publish (per edition)"}
    PB -->|incomplete| HC
    PB --> RDR["Reader: only published editions"]
```

## 3. Rules

1. **Original Edition.** It exists by default. Lettering starts after Pencil approval and syncs with Final Artwork. It consumes no translation quota. An artwork update must never destroy lettering. It is reviewable on its own, with no translation needed.
2. **Localized editions.**
   - Only the Producer can open one, and the API enforces it.
   - At most one active edition per chapter and language. Nothing is auto-created.
   - Editions can be opened early: once Pencil is approved on every page (decision of 01/12(b), ⚠ the brief said "all art stages").
3. **Translation.**
   - It references the source dialogue and its version.
   - A change to the source flags dependent translations as stale. **⚠ confirm:**
     - Brief: stale translations must be resolved before approval or handover.
     - Decision of 01/12: stale is informational only, because translations are independent.
   - Each edition is independent. Localized edits never mutate the Original or other editions.
   - Each language has its own balloon position, angle and style (decision 17).
4. **Providers and quota.**
   - Admin configures providers, Producer monitors usage, Letterer uses them.
   - Unit: characters for Azure and LibreTranslate, tokens for Gemini (decision 1).
   - Reset: calendar month in Asia/Ho_Chi_Minh, per studio (decision 2).
   - Lowering the limit below current usage puts the studio in Exhausted and keeps the usage (decision 3).
   - Requests are reserved, then settled.
   - Exhaustion never erases translations and never blocks original lettering.
   - Machine-translation and AI output are AiSuggestions that a human must accept (decision 16).
5. **Artwork sharing.**
   - Final page = shared Final Artwork + edition lettering.
   - No stale approval may stay attached to content that has changed.
6. **Revisions.**
   - A mandatory revision request is a different thing from an advisory comment.
   - Lifecycle: Submitted → In Review → Revision Required → In Progress → Resubmitted → Approved.
   - Each request is routed to its target: Era / Pencil / Ink / Color / original bubble / original dialogue (also flags dependent translations) / translation / localized bubble.
   - Invalidation stays scoped: a localized fix never resets the chapter. Published snapshots are never silently overwritten. Several requests can be active at once.
7. **Handover.**
   - Order: Editor approval → Ready for Handover → Producer completeness check → hand over to Publisher.
   - It is per edition and idempotent, and the approval must match the current revision.
8. **Publish.**
   - Only an authorized Publisher can publish, and only an edition that has been handed over, with its required configuration (price, preview pages) complete.
   - Pricing and publish state are per edition. Readers see only published editions.
9. **Letterer edits an approved page** (decision 12). Allowed: the page goes back to review, and Producer + Editor are notified. ⚠ confirm whether this also applies to the Original edition.

## 4. Target state machines (summary — see STATE_MACHINE_AUDIT.md)

| Object | Target states |
|---|---|
| Script | Draft → Submitted → Frozen (at Start Production) |
| Era design | Draft → Submitted → InReview → RevisionRequired ↔ Submitted → CanonLocked (→ Superseded by a newer locked version) |
| Work item (Pencil/Ink/Color/Final) | Assigned → InProgress → Submitted → InReview → RevisionRequired → InProgress → Resubmitted → Approved |
| Edition (per language, Original included) | NotOpened (localized only) → Open → InTranslation/Lettering → Submitted → InReview → RevisionRequired → Approved → ReadyForHandover → HandedOver → Published |
| Revision request | Open → InProgress → Resolved → Verified / Rejected (with objection/keep) |
