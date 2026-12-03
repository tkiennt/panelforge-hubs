# Target Workflow — December 2026

This is the target workflow, including the decisions recorded on 2026-12-02 in `TASK-10.1` and `TASK-16.1`–`TASK-16.5`. The audit records the baseline when it differs from this target.

## 1. Roles

| Role | Does | Never does |
|---|---|---|
| Writer | Writes and submits scripts. Defines Bible entities and Eras. Marks Crowd/Extra. References entity + Era in the script. Leaves advisory comments. | Approve anything. Edit dialogue after Start Production (decision of 01/12(a)). |
| Artist | Era designs, which go to Canon Review. Pencil, with panels. Ink after Pencil approval. Optional Color. Final artwork. Revisions. | Lettering, translation or handover. |
| Letterer | Works in the dedicated Lettering Workspace: on the Original Edition by default, and on localized editions opened by the Producer. Translates manually or automatically (machine translation is Letterer-only, decision 4). Adjusts localized bubble layout. Submits pages and editions. | Open new languages. |
| Editor | Three mandatory gates: (1) Canon Review per Era, (2) Pencil Review, (3) Edition Review, separate for the Original and for each localized edition. Requests targeted revisions. | Approve scripts. |
| Producer | Starts production, assigns work, and can open localized editions and assign their Letterers upfront. May approve Pencil and review Original pages, subject to BR-06. Performs final acceptance and hands over each approved edition. | Approve their own work. |
| Publisher | For every Series within an authorized Studio, receives handed-over editions, returns individual editions, sets per-edition pricing in VND, and publishes per edition. | Act outside authorized Studios. |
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
    PEN --> PR{"Pencil Review (Editor or Producer, per page)"}
    PR -->|Revision| PEN
    PR -->|Approved page| INK["Ink → Color where enabled"]
    PR -->|Approved page| OL["Original lettering (Letterer)"]
    PR -.->|Editor approval on this page| READY{"Editor approved Pencil AND Original Letter submitted"}
    OL -.->|Original Letterer submits this page| READY
    READY --> L1
    INK --> FIN["Shared artwork from the existing pipeline"]
    OL --> OER{"Duyệt trang — Original artwork and lettering together"}
    FIN -.->|Artwork for review| OER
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
   - The Producer can open an edition and assign a Letterer upfront. The assigned Letterer can work on a page once the Editor has approved that page's Pencil and the Original Letterer has submitted that page. Original page approval is not required. The earlier all-pages Pencil gate is superseded.
   - The Letterer can copy Original bubbles into the localized layer or create localized bubbles independently.
3. **Translation.**
   - It references the source dialogue and its version.
   - Ordinary changes to Original bubbles produce a warning. Reopening a chapter can explicitly require a review before handover. Changes to the localized content invalidate approval for the changed version.
   - Each edition is independent. Localized edits never mutate the Original or other editions.
   - Each language has its own balloon position, angle and style (decision 17).
4. **Providers and quota.**
   - Admin configures providers, Producer monitors usage, Letterer uses them.
   - Target providers: Azure (characters), Gemini (tokens), and ChatGPT/OpenAI (model and metering pending). LibreTranslate is retired from the target scope.
   - Reset: calendar month in Asia/Ho_Chi_Minh, per studio (decision 2).
   - Lowering the limit below current usage puts the studio in Exhausted and keeps the usage (decision 3).
   - Reserve before calling a provider. Settle once for a valid suggestion, including successful fallback. Release on failure or source-only fallback. Retries do not double-charge. Limited provider tests do not consume Studio translation quota.
   - Exhaustion never erases translations and never blocks original lettering.
   - Machine-translation and AI output are AiSuggestions that a human must accept (decision 16).
5. **Artwork sharing.**
   - The reader output combines shared artwork from the existing pipeline with edition lettering. A separate Final stage and monochrome flag are out of scope.
   - No stale approval may stay attached to content that has changed.
6. **Revisions.**
   - A mandatory revision request is a different thing from an advisory comment.
   - Lifecycle: Submitted → In Review → Revision Required → In Progress → Resubmitted → Approved.
   - Each request is routed to its target: Era / Pencil / Ink / Color / original bubble / original dialogue (also flags dependent translations) / translation / localized bubble.
   - Invalidation stays scoped: a localized fix never resets the chapter. Published snapshots are never silently overwritten. Several requests can be active at once.
7. **Handover.**
   - Order: page review → Producer final acceptance → hand over the edition to Publisher. A localized edition requires all localized pages approved and the Original chapter at `ChapterApproved`. Original handover is not a prerequisite.
   - It is per edition and idempotent, and the approval must match the current revision.
8. **Publish.**
   - Only an authorized Publisher can publish, and only an edition that has been handed over, with its required configuration (price, preview pages) complete.
   - Pricing and publish state are per edition. Readers see only published editions.
9. **Letterer edits an approved page.** Localized edits and authorized Original edits through page reopening send the changed version back to review and notify the Producer and Editor. Previously published snapshots are preserved.

## 4. Target state machines (summary — see STATE_MACHINE_AUDIT.md)

| Object | Target states |
|---|---|
| Script | Draft → Submitted → Frozen (at Start Production) |
| Era design | Draft → Submitted → InReview → RevisionRequired ↔ Submitted → CanonLocked (→ Superseded by a newer locked version) |
| Work item (Pencil/Ink/Color) | Assigned → InProgress → Submitted → InReview → RevisionRequired → InProgress → Resubmitted → Approved |
| Edition (per language, Original included) | NotOpened (localized only) → Open → InTranslation/Lettering → Submitted → InReview → RevisionRequired → Approved → ReadyForHandover → HandedOver → Published |
| Revision request | Open → InProgress → Resolved → Verified / Rejected (with objection/keep) |
