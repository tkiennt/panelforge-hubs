# UI Route Audit — December 2026

This audit covers `panelforge-fe@trungkien`, read on 2026-12-01. All paths are relative to `panelforge-fe/src/`.

The router is a single file, `app/routes.tsx` (`AppRoutes`, 1894 lines). Guards: `app/RequireWorkspaceRole.tsx`, `app/workspaceRoleGuard.ts`, `PrivateRoute` (`routes.tsx:559`), `ReaderGate` (`:578`), `AdminRoute` (`:591`).

**Path prefixes in the tables:**
- `S` = `/workspaces/:workspaceId/series/:seriesId`
- `W` = `/workspaces/:workspaceId`

## 0. Guard semantics (applies to every route below)

These guards run in the client only. The backend re-checks every action, so the problems here affect UX and information exposure, not authority.

| Fact | Evidence |
|---|---|
| The effective role falls back to **`'PRODUCER'`** when nothing resolves. | `app/workspaceRoleGuard.ts:56` `resolveCurrentWorkspaceRole` |
| The role can be read from `localStorage.workspaceRole`. | `app/workspaceRoleGuard.ts:23` |
| A **Producer passes every guard** that does not list PUBLISHER. | `app/workspaceRoleGuard.ts:90` `isRoleAllowed` |
| `AdminRoute` accepts `localStorage.userRole === 'ADMINISTRATOR'`. | `app/routes.tsx:600-605` |

## 1. Route table

### 1a. Public / reader

| Route | Component | Role | Missing / incorrect | Duplicate | APIs | Verdict |
|---|---|---|---|---|---|---|
| `/`, `/terms`, `/login`, `/register` (725-754) | Landing, Auth | public | — | — | auth | Keep |
| `/review/invite/:token` (768) | `PublicPreviewView` | token | — | `/preview/:token` legacy redirect (769) | previewLinkService | Keep; remove the legacy redirect after links expire |
| `/catalog`, `/catalog/series/:seriesId`, `/catalog/read/:chapterId` (772-811) | `PublicCatalogView`, `SeriesDetailView`, `ReaderChapterView` | public | Language picker present (`ReaderChapterView.tsx:88-125,348-355`). The FE does not filter editions; the BE does (`ChapterReadAccess.cs:67-96`). | — | catalogService, userService.updateReadingLanguage | Keep |
| `/catalog/profile`, `/catalog/wallet`, `/library`, `/notifications`, `/catalog/pricing` (812-869) | reader views | Private | — | `/catalog/profile` vs `/profile` (variant prop) | wallet, library | Keep |

### 1b. Studio (`W/...`)

| Route | Component | Role | Missing / incorrect | Duplicate | APIs | Verdict |
|---|---|---|---|---|---|---|
| `W` index (981) | role switch | — | Renders the same content as `overview` | `W/overview` | — | Refactor (make it a pure redirect) |
| `W/overview` (991) | Editor / Letterer / `StudioOverviewView` | per branch | The fallback branch has **no guard** (`routes.tsx:1024-1026`). Quota appears only as generic meters plus `QuotaIncreaseRequestModal` (`shared/views/StudioOverviewView.tsx:40,370,951`), with no translation quota. | — | workspaceService usage, quotaService.submitRequest | Split (guard the fallback; move quota to its own panel) |
| `W/review-queue` (1029) | `EditorReviewQueueView` | EDITOR | No Pencil queue kind | — | assignmentService.getEditorReviewQueue | Keep |
| `W/schedule`, `W/members`, `W/settings`, `W/revenue` (1046-1124) | studio views | PRODUCER/ADMIN; per-role schedule | — | — | workspace, members | Keep |

### 1c. Series (`S/...`)

| Route | Component | Role | Missing / incorrect | Duplicate | APIs | Verdict |
|---|---|---|---|---|---|---|
| `S/overview` (1151) | `EditorSeriesOverview` / `SeriesOverviewView` | E / P | Readiness cached under key `['chapter',id,'readiness']` | — | chapterService.getChapterReadiness | Keep |
| `S/production` (1185) | Letterer→`LettererChapterProductionView`; Editor→`EditorChapterProductionView`; Producer→`ChapterProductionView` | per branch | Producer tabs: pre, script, pipeline, grid, read, postproduction, languages (`ChapterProductionView.tsx:282-288`). **No quota tab. Handover is chapter-level only.** | Hub #1 | readiness, lockGate, approve, handOff, editions | **Keep (canonical hub)** |
| `S/chapters` (1229) | `ProducerChapterManagementView` | P,A,L,E | Builds a readiness result on the client (`:239-407`). Start-production permission is checked only in the UI (`:138-140`). | Hub #2 (also mounts `StartProductionModal` :1179) | readiness, startProduction | **Merge** into `production` |
| `S/workspace` (1245) | `WorkspaceView` | P,A,L,E | Hosts `StartProductionModal` (`shared/features/production-workspace/WorkspaceView.tsx:1358`) | Hub #3 | — | **Merge/Remove** |
| `S/bible` (1264) | `EditorSeriesBibleView` / `SeriesBibleView` | P,W,A,L,E | Era selector `?era=` (`EditorSeriesBibleView.tsx:139-162`). Bible lock refreshes only `['chapter-readiness']`. | — | bibleService.confirmRevision/requestReworkRevision | Keep |
| `S/crew`, `S/my-work`, `S/settings`, `S/revenue`, `S/work` | various | per role | — | `/my-work` vs `S/my-work` | — | Keep |
| `S/export` (1353) | `ExportView` | PRODUCER | Duplicates approve/hand-off (`ExportView.tsx:226,273`), which update local state only, with no query invalidation | `PostProductionTab.tsx:101-117` | exportService, approveChapter, handOffChapter | **Refactor** (keep export jobs only) |
| `S/artist` (1392) | `ArtistChapterSelectionView` | A,L,E | Letterer and Editor are allowed in | — | assignmentService | Refactor (restrict to ARTIST) |
| `S/script` (1405), `S/script/editor` (1874) | Script views | W (+E,A,L read) | No approve-script button (correct) | — | chapterService script functions | Keep |
| `S/letterer` (1421) | Letterer→redirect; else `LettererChapterSelectionView` | L,A,E | Artist and Editor reach a Letterer picker (separation leak) | — | — | **Remove** the non-Letterer branch |
| `S/editor/dashboard` (+`/:chapterId`) (1445-1467) | `EditorSeriesDashboardView`, `EditorChapterDashboardView` | E→redirect; P | Producer-only consumers of Editor screens | `SeriesOverviewView` | — | Merge / Remove (legacy) |
| `S/editor/desk` (1501) | `EditorDeskView` | E→redirect; P | Only the Producer reaches it | — | — | Merge/Remove |
| `S/chapters/:chapterId/review/scroll` (1527) | `ChapterScrollReviewView` | E→redirect; P | The only place Pencil is detected (by regex, `scrollReviewUtils.ts:130-136`); **Editors cannot reach it** | Producer `ReadTab` | — | Merge |
| `S/chapters/:chapterId/script/review` (1552) | `ScriptReviewView` | E,P,A,L,W | Comments + consistency + `StartProductionModal` (`:968`) | 4th Start Production entry | addScriptComment | Keep (comments) — remove the Start entry |
| `S/review/:taskId` (1661) and `S/chapters/:chapterId/review/:taskId` (1678) | `ReviewView` | E,P,A,L,W | When requesting edition changes, **the drawn regions are dropped** (`ReviewView.tsx:566-586`) | Same element mounted twice | assignmentService review functions, chapterEditionService.reviewEdition | **Merge** (keep the chapter-scoped path) |
| `S/read`, reader variants (1569-1638) | several readers | per role | — | 5+ chapter readers | — | Keep; merge `ProducerChapterReaderView` into the `read` tab |

### 1d. Global / Publisher / Admin

| Route | Component | Role | Missing / incorrect | Duplicate | APIs | Verdict |
|---|---|---|---|---|---|---|
| `/admin` (1719) | `AdminDashboard` (AI config, resources, email…) | `AdminRoute` | **No translation provider or translation quota settings.** LibreTranslate is hardcoded in `services/translation.service.ts:3,35-49`. | — | adminService, quotaService | Keep; Refactor guard; add translation settings (IMP-5.1) |
| `/publisher/series`, `/publisher/series/:seriesId`, `/publisher/desk` (1741-1749) | Publisher views + `PublishScheduleModal` | PUBLISHER | Publishes the chosen translations in a loop, with a toast on partial failure (`PublishScheduleModal.tsx:153-180`) | — | publisherService, monetizationService | Keep |
| `/publisher/revenue/series/:seriesId/chapters/:chapterId` (1753) | `PublisherChapterManageView` | PUBLISHER | Per-edition price (`:354`) and publish (`:375`). No "send back to Producer" action, because the backend has none. | — | setEditionMonetization, publishLanguageEdition | Keep |
| `/publisher/revenue/payments` and `/publisher/revenue/workspaces/:workspaceId` (1757,1761) | `PublisherBankSettingsView` | PUBLISHER | Hardcoded `'vi-VN'` locale (`:445`) | Same component on two paths | paymentService | Merge |

### 1e. Focus desks (`FocusWorkspaceLayout`)

| Route | Component | Role | Missing / incorrect | Duplicate | APIs | Verdict |
|---|---|---|---|---|---|---|
| `S/artist/desk` (1792) | Letterer→`LettererDeskRedirect`; else `ArtistDeskView` | A, L, **E** (+P bypass) | Still contains a lettering tab and dead edition-submit code (see §2) | Shares the lettering engine | assignmentService, artworkService, element mutators, **chapterEditionService.submitEditionTranslation** | **Refactor**: drop EDITOR; strip lettering and edition code |
| `S/letterer/desk` (1819) | `LettererDeskView` | L (+P bypass) | — | — | task grid, elements | Keep |
| `S/chapters/:chapterId/translate/:lang` (1843) | Letterer→`LettererTranslationDeskView`; else shared `TranslationDeskView` | P,W,A,L,E,ADMIN | Two desks for one job. The shared desk shows submit to any role where `ws.canEdit` is true. Approve is gated only by `isProducer` in the UI (`TranslationDeskView.tsx:226,433`). | yes | chapterEditionService | **Split**: the Letterer desk edits; a read-only review view serves Editor and Producer |

## 2. How Lettering is separated from the Artist workspace

| Layer | Separation today (CONFIRMED) | Leak |
|---|---|---|
| Route | Separate routes: `S/artist/desk` (`routes.tsx:1792`) and `S/letterer/desk` (`:1819`). A Letterer who opens the artist desk is redirected (`LettererDeskRedirect`, `routes.tsx:207-217,1799`). | The artist desk guard also allows EDITOR (`:1785`), and the Producer passes every guard. `S/letterer` lets Artist and Editor into the Letterer picker (`:1425,1437`). |
| Hub | The Letterer has their own production hub, `LettererChapterProductionView` (tabs letter, loc, script, pipe; `roles/letterer/views/production/LettererChapterProductionView.tsx:36,367-369`). | — |
| Shell / canvas | `LettererDeskView` uses `LettererDeskShell` and `LettererDeskCanvas` (`roles/letterer/views/LettererDeskView.tsx:25-33`). Translation uses `TranslationDeskCanvas` (`LettererTranslationDeskView.tsx:54`). | — |
| Engine | **Shared on purpose (BR-31, `routes.tsx:1808`):** `useLetteringDesk`, `LetteringBalloonOverlay` and `KeepOutZoneOverlay` are used by both desks (`ArtistDeskView.tsx:80-93,3099`; `LettererDeskCanvas.tsx:8-11`). BR-31 lets an Artist hold the Letter cell (`PipelineStage.cs:28-35`). | — |
| Artist UI | No hand-off or publish calls anywhere in `roles/artist`. | The Artist desk keeps a `'lettering'` tab (`ArtistDeskView.tsx:301-302,1816-1823`), a Letter-stage submit (`:1118-1122`) and an **edition-translation submit** (`:3202-3313`, button `:3710`). The edition submit is dead code because `activeLang` is only ever set to the original language (`:282,854`). |
| Backend | Writes to a Letter cell need the lot assignee (`SubmitStageTasksCommand.cs:51-53`, `WorkScopeGuard.cs:79-116`). Writes to the translation layer need the page translator, who must be a Letterer (`EditionWorkGuard.cs:73-82,126-133`). | — |

**Verdict:** PARTIAL. The backend separation is sound. The FE should delete the Artist desk's edition code and decide under BR-31 whether the Artist desk keeps original lettering at all. Recommendation: send Artists who hold a Letter cell to `letterer/desk` instead (IMP-8.6).

## 3. Editor review kinds

The queue kinds are `'Bible' | 'Script' | 'Layout' | 'Page' | 'Resubmitted' | 'Dispute' | 'Translation'` (`types/editorDashboard.ts:6-7`).

| Target review | UI today | Verdict |
|---|---|---|
| Canon (per Era) | Bible kind → `EditorSeriesBibleView`, with an era selector | MATCHED (eras are a sub-view) |
| Pencil | No dedicated kind. Gate 1 cells show as `'Layout'` (`useEditorQueue.ts:426-427`). Pencil is detected only in `ChapterScrollReviewView`, which Editors cannot reach. | **MISSING as a first-class kind** |
| Original Edition | `review` tab in `EditorChapterProductionView` (`:466,818`) plus `ReviewView` | MATCHED |
| Localized Edition | `translations` tab (`TranslationsTab.tsx:364`) plus `ReviewView?lang=` | MATCHED (regions dropped: REV-07) |
| Script | Comments only (`ScriptReviewView`) | MATCHED (no approval) |

## 4. Producer coverage

| Need | Present? | Evidence |
|---|---|---|
| Readiness with blocking reasons | Yes, from the server | `PreProductionTab.tsx:42-45,207-212`; `ActionCenterList.tsx:54-80,188-211` |
| Crowd exemptions | Count only, cannot be managed | `BibleSummaryCard.tsx:52,133` |
| Monitoring: artwork, original lettering | Grid and pipeline tabs, `SeriesWorkBoardView` | `roles/producer/views/chapter-production/PipelineTab.tsx:28` |
| Monitoring: per-edition translation | `LanguagesTab` → `ChapterLanguageEditions` | `shared/features/language-edition/ChapterLanguageEditions.tsx` |
| Monitoring: revisions | `ChapterHistoryDrawer` is a two-line stub that re-exports another component | `chapter-production/ChapterHistoryDrawer.tsx` |
| Editions and translation (open, assign, pages) | Yes | `ChapterLanguageEditions.tsx:117-133`; `EditionPageAssignment.tsx:99` |
| Quota | No dedicated view; no translation quota | `StudioOverviewView.tsx:40,370,951` |
| Handover | Chapter-level only, duplicated in two places | `PostProductionTab.tsx:101-127`; `ExportView.tsx:226,273` |

## 5. Flags

### UI-only permission checks

The backend status of each is noted in brackets.

1. The Producer bypass and the PRODUCER default (§0). [The backend re-checks.]
2. Edition approve is gated by `isProducer` (`TranslationDeskView.tsx:226,433`). [The backend requires Producer: `ChapterEditionsController.cs:210-218`.]
3. Start production is gated by `isProducer` (`ProducerChapterManagementView.tsx:138-140`, `WorkspaceView.tsx:143,1019`). [The backend requires Producer.]
4. Reopen chapter is gated by `isProducer` and also matches the string `'owner'` (`SeriesReaderView.tsx:74,845`). [The backend requires Producer.]
5. Open edition is disabled unless `canOpenEditionFor(chapter.status)` (`ChapterLanguageEditions.tsx:84,249`). [The backend rule is stricter: Pencil must be approved on all pages.]

### Misleading actions

1. When an Editor requests changes on an edition, the drawn regions are dropped (`ReviewView.tsx:566-586`).
2. Readiness is built on the client (`ProducerChapterManagementView.tsx:239-407`).
3. The Start button can be enabled before readiness loads (`PreProductionTab.tsx:211-212`).
4. An "Editor đã duyệt" script chip suggests a script approval that does not exist (`roles/producer/lib/chapterProduction.ts:496-509`).
5. The Artist desk keeps a dead edition submit (§2).

### Mock or hardcoded data

1. Fallback user name `'Tatsuki F.'` (`routes.tsx:712`).
2. Hardcoded placeholder fields: `'Arc 01'`, chapter `1` and `'In Production'` (`routes.tsx:959-971`; `SeriesBibleView.tsx:303,313`).
3. `NewPageCardModal` has fake assignees and is unreachable (`roles/artist/modals/NewPageCardModal.tsx:155-159`; `App.tsx:569`).

### Stale cache

The default `staleTime` is 0 (`main.tsx:8`), so each screen refetches on remount. The problems below therefore show up within a screen that is already mounted.

1. Readiness is cached under three keys: `['chapter',id,'readiness']`, `['chapter-readiness',id]`, and the non-Query hook `useChapterReadiness`. A Bible lock invalidates only `['chapter-readiness']` (`roles/editor/views/production/ScriptBibleSubTab.tsx:222`, `EditorSeriesBibleView.tsx:353`).
2. The task grid is cached under two key families:
   - `['chapter',id,'taskGrid']` (`roles/producer/views/chapter-production/PipelineTab.tsx:28`) vs `['chapters',id,'taskGrid']` (`PostProductionTab.tsx:52`).
   - Approve and hand-off miss the first family (`PostProductionTab.tsx:90-94`); Start Production misses the second (`PreProductionTab.tsx:305-306`).
3. `ExportView` updates local state only after approve or hand-off (`ExportView.tsx:226-240,273-280`).
4. Open, assign and reopen edition, and the shared desk's submit and approve, never invalidate `['chapter-editions',id]` or `['letterer-edition-tasks']` (`ChapterLanguageEditions.tsx:64-133`, `TranslationDeskView.tsx:365-376`).
   - Good examples to copy: `TranslationsTab.tsx:375-378` and `LettererLocTab.tsx:159-161`.

### Dead code and documentation drift

1. `chapterEditionService.publishEdition` (`services/chapter-edition.service.ts:260`) has no callers. It duplicates `monetizationService.publishLanguageEdition` (`services/payment.service.ts:402`).
2. The lazy import `ProducerReaderStatsView` (`routes.tsx:460`) is never routed.
3. `CODEBASE_MAP.md` lists `ProjectDetailView.tsx` and `ProjectMembersView.tsx`, which do not exist.
