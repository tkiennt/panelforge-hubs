# State Machine Audit — December 2026

This file compares, for each workflow object, the state machine in the code (`trungkien`, read 2026-12-01) with the target state machine. Paths are relative to `PanelForge_FA26SE251/`.

## 1. Script — `ScriptStatus` (`src/PanelForge.Domain/Enums/ScriptStatus.cs:8-13`)

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: SubmitScript (Writer)
    InReview --> InReview: SubmitScript again (resubmit, diff kept)
    InReview --> Draft: RecallScript (Writer)
    InReview --> Frozen: StartProduction (Producer, Gate 1)
    Frozen --> [*]
```

| Aspect | Current | Target | Verdict |
|---|---|---|---|
| States | Draft, InReview, Frozen | Draft, Submitted, Frozen | MATCHED. Only the name differs: InReview is the target's Submitted. |
| Approval or rejection | None | None | MATCHED |
| Reopening after Frozen | Removed by migration `20261128135558` | Not required | MATCHED. The stale "Refreeze" text in `StartChapterProductionCommand.cs:82` and `ScriptStatus.cs:6` should be removed. |
| Guards | `Chapter.SubmitScript` (`Chapter.cs:106-121`), `RecallScript` (`:124-132`), `StartProduction` (`:137-149`) | — | Domain-enforced |

## 2. Canon (Era design) — `BibleRevisionStatus` (`src/PanelForge.Domain/Enums/BibleRevisionStatus.cs:10-16`)

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> ConceptSubmitted: SubmitConcept (Artist*)
    ConceptSubmitted --> ReworkRequired: RequestRework (Writer/Editor/Producer)
    ReworkRequired --> ConceptSubmitted: SubmitConcept again
    ConceptSubmitted --> CanonLocked: ConfirmCanon (Editor*, ≠ submitter)
    CanonLocked --> CanonLocked: supersede creates NEW Draft revision; old stays locked until replacement locks
```

\* The route attributes say Artist and Editor, but `HasSeriesRoleAsync` also lets the Owner or a Producer through (`WorkspaceAuthorizationService.cs:185-186`). See SEC-A.

| Aspect | Current | Target | Verdict |
|---|---|---|---|
| Unit of the lock | Revision, i.e. one version inside an Era (`StageName`) | Era | PARTIAL. Locking per version is stricter; the Era itself has no status of its own. |
| Superseded state | An event (`BibleRevisionEventType.Superseded`) linked by `SupersedesRevisionId`; there is no enum value | Superseded | PARTIAL. Gate 1 still accepts a superseded revision that is locked (`ChapterCastGate.cs:213`). |
| Who may request rework | Writer, Editor, Producer (`ReviewBibleEntryRevisionCommands.cs:43-48`) | Editor (Writer comments are advisory) | MISMATCHED (P2). Business must confirm whether the Writer and Producer may request rework. |
| Who may lock | Editor, plus Producer/Owner through the bypass | Editor only | MISMATCHED (P0) |
| Protection | Every mutator throws on `IsLocked`; there is no unlock | — | MATCHED |

## 3. Chapter — `ChapterStatus` (`src/PanelForge.Domain/Enums/ChapterStatus.cs:9-15`)

```mermaid
stateDiagram-v2
    [*] --> PreProduction
    PreProduction --> InProduction: StartProduction (Gate 1)
    InProduction --> ChapterApproved: Approve (Producer, ChapterLockGate)
    ChapterApproved --> InProduction: Reopen (Producer)
    ChapterApproved --> ChapterApproved: HandOff (IsHandedOff = true)
    ChapterApproved --> HandedOffAndPublished: Publish (requires IsHandedOff)
```

| Aspect | Current | Target | Verdict |
|---|---|---|---|
| Handover | A chapter-level flag `IsHandedOff`, set by `Chapter.HandOff` (`Chapter.cs:162-169`) | Handover per edition | MISMATCHED (P1) |
| Approve concurrency | Not transactional, no lock, no `VersionVector` bump (`ApproveChapterCommand.cs:17`, `Chapter.cs:152-159`) | Serialized | MISMATCHED (P1) |
| Reopen after publish | Blocked (`Chapter.cs:172-180`) | Blocked | MATCHED |

## 4. Work item — V3 `StageTaskStatus` (`src/PanelForge.Domain/Enums/StageTaskStatus.cs:6-13`)

```mermaid
stateDiagram-v2
    [*] --> Unassigned
    Unassigned --> Assigned: AssignTo
    Assigned --> InProgress: Start (prereqs Approved & current)
    InProgress --> Submitted: Submit (gated stage)
    InProgress --> Approved: Submit (un-gated: Ink/Color auto-approve)
    Submitted --> InProgress: Withdraw
    Submitted --> UnderReview: OpenReview
    UnderReview --> Submitted: ReleaseReview
    UnderReview --> Approved: Approve (Editor/Producer, ≠ worker)
    UnderReview --> ReworkRequired: RequestChanges (+ ChangeRequest per item)
    ReworkRequired --> InProgress: Start (attempt n+1 on next Submit)
    Approved --> ReworkRequired: Reopen (reason only)
    Assigned --> Cancelled: Cancel
    Cancelled --> Assigned: Revive
```

| Target state | Code equivalent | Verdict |
|---|---|---|
| Submitted | Submitted | MATCHED |
| In Review | UnderReview | MATCHED (name only) |
| Revision Required | ReworkRequired | MATCHED (name only) |
| In Progress | InProgress | MATCHED |
| Resubmitted | Submitted with `StageTaskSubmission.AttemptNumber > 1` (`SubmitStageTasksCommand.cs:96-115`) | PARTIAL: derived, not a status of its own. Show it in the UI from the attempt number. |
| Approved | Approved | MATCHED |
| Outdated-input flag | `MarkInputOutdated` / `ResolveImpact` (`StageTask.cs:239-274`); called only by Reopen, RollbackToPencil and the migration | PARTIAL: script or Bible changes never mark cells outdated (by design while the script is Frozen) |

**Parallel legacy machines still in code:**
- V2 `AssignmentStatus` (`AssignmentStatus.cs:8-14`).
- `StageProgressStatus`, one per panel (`StageProgressStatus.cs:9-13`).
- An FSM `PipelineDefinition.RebuildDefaultTransitions` with a Producer override (`PipelineDefinition.cs:188-258`). It was not observed in grid use (ASSUMED).

Three machines describe the same work. Recommendation: retire V2 after the grid cutover (IMP-2.4).

## 5. Change request — `ChangeRequestStatus` (`src/PanelForge.Domain/Enums/ChangeRequestStatus.cs:6-9`)

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Resolved: Resolve (V2 explicit / V3 auto on resubmit)
    Resolved --> Verified: Verify (V3 auto on approve)
    Resolved --> Open: Reopen (comment)
    Open --> Rejected: Reject (creator/Producer, reason)
    Open --> Open: Object (responsible) / KeepAfterObjection (creator/Producer)
```

Compared with the target, this machine has no explicit "In Progress" state; the state of the cell carries that meaning instead. The objection and keep flow is preserved (`ChangeRequest.cs:155-183`). Valid targets are the artwork or lettering layer, a region, a panel, an asset version, a scene or line, and a language. Era, bubble and translation page are **not** targets (P2).

## 6. Edition — `EditionStatus` (`src/PanelForge.Domain/Enums/EditionStatus.cs:7-14`) plus `PageTranslationReview`

```mermaid
stateDiagram-v2
    [*] --> Draft: auto-created row (also by GET)
    Draft --> Draft: Open (OpenedAt set, Producer, Pencil approved on all pages)
    Draft --> InReview: first page submitted
    InReview --> Draft: all pages recalled / Editor ReviewReject
    InReview --> EditorApproved: 100% pages Approved (Editor)
    EditorApproved --> InReview: Letterer edits approved page (InvalidateEditorApproval)
    EditorApproved --> Approved: Producer approve (ChapterApproved required, snapshot)
    Approved --> Draft: Reopen (Producer, reason) / ReopenChapter
    Approved --> Published: Publisher publish (monetization gate)
```

Page review states: NotSubmitted / InProgress → Submitted → Approved or ReworkRequired. `DemoteToInProgress` moves a page from Approved back to InProgress (`PageTranslationReview.cs:140-148`).

| Target | Current | Verdict |
|---|---|---|
| NotOpened → Open | The row is created as Draft; opening is the `OpenedAt` flag | PARTIAL: two meanings packed into Draft. The GET creates rows. |
| RevisionRequired | Page ReworkRequired; edition goes back to Draft | MATCHED in meaning |
| ReadyForHandover → HandedOver | **Missing**: Approved leads straight to Published | MISSING (P1) |
| Approval tied to revision | No content hash on the page review; a snapshot is taken at Producer approval | PARTIAL |
| Concurrency | `page_translation_reviews` has xmin; `chapter_editions` has **no token** (`ChapterEditionConfiguration.cs:97-101`) | MISMATCHED (P1) |
| Guarding the previous status | `ReviewApprove` and `Approve` do not check the previous status (ASSUMED from `ChapterEdition.cs:127-129,162-164`, partly read) | UNVERIFIED |

## 7. Summary of state-machine actions

| ID | Action | Priority |
|---|---|---|
| SM-1 | Add `ReadyForHandover` and `HandedOver` to `EditionStatus` (or a separate handover record per edition). Gate publish on it. | P1 |
| SM-2 | Add an xmin concurrency token to `ChapterEdition`. Guard the previous status in every edition transition. | P1 |
| SM-3 | Make the chapter `Approve` transactional, take the chapter lock and bump `VersionVector`. | P1 |
| SM-4 | Gate 1: reject a binding to a superseded revision unless the Writer chose it; ban the fallback to an Era that was not chosen. | P1 |
| SM-5 | Show "Resubmitted" in the UI from the attempt number. Map names in the glossary (UnderReview = In Review, ReworkRequired = Revision Required). | P3 |
| SM-6 | Retire the V2 Assignment, StageProgress and FSM machines once no chapter uses V2. | P2 |
| SM-7 | Separate "row exists" from "opened" (or stop creating rows on GET). | P2 |
