# Current Workflow (code evidence only) — December 2026

Every diagram here is drawn from code on `trungkien`, read on 2026-12-01. Any node marked *(ASSUMED)* is an inference that was not traced end to end. Paths are relative to `PanelForge_FA26SE251/` unless prefixed with FE.

## 1. End-to-end flow

```mermaid
flowchart TD
    subgraph PRE["Pre-production (ChapterStatus = PreProduction)"]
        W1["Writer saves script<br/>PUT chapters/{id}/script<br/>ChapterScriptSaver"] --> W2["Writer submits<br/>POST chapters/{id}/script/submit<br/>Chapter.SubmitScript: Draft/InReview → InReview"]
        W2 -->|"Editor/Producer comment<br/>(non-blocking, warning only)"| C1["ScriptComment<br/>ScriptCommentFeatures.cs"]
        B1["Writer creates BibleEntry / variant (StageName = 'Era')<br/>BibleController :100, :196"] --> B2["Artist submits concept<br/>BibleEntryRevision.SubmitConcept → ConceptSubmitted"]
        B2 --> B3{"Editor review<br/>[RequireWorkspaceRole(Editor)] but Producer/Owner bypass"}
        B3 -->|request-rework| B4["ReworkRequired<br/>ReworkRound++"] --> B2
        B3 -->|confirm| B5["CanonLocked (per revision)<br/>ConfirmBibleEntryRevisionCommand"]
        CR["Writer/Producer/Editor toggle IsCrowd<br/>SetBibleEntryCrowdCommand"]
    end

    W2 --> G1
    B5 --> G1
    CR --> G1
    G1{"Gate 1: POST chapters/{id}/start-production [Producer]<br/>tx + FOR UPDATE; ScriptStatus InReview; hash == pushed;<br/>manifest hash == submit; ChapterCastGate (visual non-crowd must be locked)"}
    G1 -->|409 + blockers| PRE
    G1 -->|"Freeze script, Status = InProduction,<br/>generate StageTask grid, assign lots"| PROD

    subgraph PROD["Production (InProduction) — V3 task grid, per page"]
        P1["Pencil cell (gated)<br/>Submit → Submitted"] --> P2{"Approve / request-changes<br/>[Editor, Producer], BR-06"}
        P2 -->|ReworkRequired + ChangeRequest per item| P1
        P2 -->|Approved| INK["Ink cell (track A, un-gated → auto-Approved)"]
        P2 -->|Approved| LET["Letter cell (track B, gated)<br/>original balloons in Marten Page stream"]
        INK --> COL["Color cell (track A, disabled if format contains MANGA)"]
        LET --> LG{"Letter approve waits for sibling Ink/Color submitted<br/>TaskGridRules.AwaitingSiblingBranch"}
        COL --> LG
        INK -.->|"if Color disabled"| LG
    end

    LG -->|all cells Approved, no open CR| AC{"POST chapters/{id}/approve [Producer]<br/>ChapterLockGate; NOT transactional"}
    AC --> SNAP["ChapterApproved + ChapterSnapshot (append-only)<br/>Original ChapterEdition → Approved"]
    SNAP --> HO["POST chapters/{id}/hand-off [Producer]<br/>IsHandedOff = true (chapter-level), 409 on repeat"]
    HO --> PUBO["Publisher: publish chapter (Original)<br/>needs IsHandedOff + monetization"]
    PUBO --> READ["Reader: HandedOffAndPublished && PublishedAt <= now"]

    P2 -.->|"Pencil Approved on ALL pages"| OPEN
    subgraph LOC["Localized edition (per language)"]
        OPEN["Producer opens edition + Letterer assignee<br/>POST editions/{lang}/open; branch translation layer"] --> TP["Producer splits pages among Letterers<br/>PUT editions/{lang}/pages/assignee"]
        TP --> TW["Letterer edits translation layer<br/>UpsertTranslationElement (own x,y,rot,style)"]
        MT["POST api/translations/translate [Authorize only]<br/>LibreTranslate en/vi, fallback = source text"] -.->|client copies result| TW
        TW --> TS["Submit page (Letterer)<br/>ValidatePageSubmission (stale NOT blocking)"]
        TS --> TR{"Editor reviews page<br/>four-eyes"}
        TR -->|ReworkRequired| TW
        TR -->|"100% pages Approved"| EA["Edition EditorApproved"]
        EA --> PA["Producer approve edition<br/>needs ChapterApproved; snapshot per language"]
        PA --> PUBT["Publisher publish edition<br/>Approved + monetization; NO IsHandedOff check"]
    end
    SNAP --> PA
    PUBT --> READ
```

## 2. Request path for a critical action (example: approve a Pencil cell)

```mermaid
sequenceDiagram
    participant FE as FE assignmentService.approveStageTask
    participant API as TaskGridController :93-97
    participant F as RequireWorkspaceRoleFilter
    participant AZ as WorkspaceAuthorizationService.HasSeriesRoleAsync
    participant H as ApproveStageTaskCommandHandler
    participant DB as PostgreSQL
    FE->>API: POST chapters/{chapterId}/task-grid/tasks/{taskId}/approve
    API->>F: [RequireWorkspaceRole(Editor, Producer)]
    F->>AZ: chapterId → series → role
    AZ-->>F: Owner/Producer → true; else SeriesMember.Role ∈ allowed
    F->>H: MediatR (ITransactionalCommand)
    H->>DB: BEGIN; SELECT … FROM chapters FOR UPDATE
    H->>H: task ∈ route chapter; BR-06 not self; sibling branch submitted; balloon fit ok; 0 open CRs
    H->>DB: StageTask.Approve; submission Approved; CR Resolved→Verified; ready next stages
    H->>DB: COMMIT (xmin on stage_tasks)
    H-->>FE: 200 StageTaskDto
    Note over FE: FE invalidates query keys; see UI_ROUTE_AUDIT §5 for keys that are missed
```

## 3. Translation edit on an approved page

```mermaid
sequenceDiagram
    participant L as Letterer (page translator)
    participant C as ChapterEditionsController :101-112
    participant H as UpsertTranslationElementCommandHandler
    participant M as Marten Page stream
    participant E as EF (PageTranslationReview, ChapterEdition)
    participant N as Notifications
    L->>C: PUT pages/{pageId}/translations/{lang}/elements/{id}
    C->>H: [RequireWorkspaceRole] (series member)
    H->>H: EditionWorkGuard.ForWriteAsync (opened, editable status, translator only)
    H->>M: TranslationElementUpsertedEvent (expectedVersion)
    alt page review was Approved
        H->>E: review.DemoteToInProgress; edition EditorApproved → InReview
        H->>N: PageTranslationDemoted to Producers + Editors (not actor)
    end
    H-->>L: 200 TranslationElementDto (IsSourceChanged informational)
```

## 4. Where state lives

| Concept | Storage (CONFIRMED) |
|---|---|
| Script status | `chapters.script_status` (`Chapter.cs:30`). Versions are kept in `ScriptVersion`; the working copy is `ChapterScriptWorkingCopy`. |
| Canon status | `bible_entry_revisions.review_status` (`BibleEntryRevision.cs:32`). The event history is append-only in `BibleRevisionEvent`. |
| Era | `bible_entry_revisions.stage_name` (`BibleEntryRevision.cs:23-24`) |
| Crowd | `bible_entries.is_crowd` (`BibleEntry.cs:24`). A per-chapter snapshot is kept in `ChapterBibleBinding.IsCrowdAtBind`. |
| Artwork work state | `stage_tasks` (V3, one row per page × stage) plus `stage_task_submissions`. The legacy V2 tables are `assignments`, `submissions` and `stage_progress`. |
| Artwork files | `assets` is content-addressed storage (CAS) keyed by `(workspace, sha256)`. `asset_references` holds the version per page, panel and stage. |
| Original lettering | Marten event stream per Page (`Page._elements`) |
| Translation lettering | Marten event stream per Page (`Page._translationLayers[lang]`) |
| Edition state | `chapter_editions`, with `uq_chapter_edition` on (chapter, language), and `page_translation_reviews`, unique on (edition, page) |
| Approved content | `chapter_snapshots`: append-only, and the canvas stream version is pinned for each page |
| Handover | `chapters.is_handed_off` (chapter-level) |
| Pricing | `chapter_editions` monetization columns (`MonetizationConfiguredAt`, price, preview) |
