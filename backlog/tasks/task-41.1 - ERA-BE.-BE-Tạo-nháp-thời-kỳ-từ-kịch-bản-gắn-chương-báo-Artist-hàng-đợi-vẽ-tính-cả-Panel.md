---
id: TASK-41.1
title: >-
  ERA-BE. [BE] Tạo nháp thời kỳ từ kịch bản (gắn chương), báo Artist, hàng đợi
  vẽ tính cả Panel
status: Done
assignee: []
created_date: '2026-12-04T05:08:41Z'
updated_date: '2026-12-05T07:29:18Z'
labels:
  - be
  - bible
  - era
  - executor:codex
dependencies: []
references:
  - PanelForge_FA26SE251/src/PanelForge.API/Controllers/BibleController.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Models/BibleDtos.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Commands/AddBibleEntryRevision
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Commands/SetChapterCastRevision/SetChapterCastRevisionCommand.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Queries/GetBibleDesignQueue/GetBibleDesignQueueQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Queries/GetPanelBible/GetPanelBibleQuery.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Bible/Common/BibleNotifications.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Consistency/Common/BibleChangeConsistency.cs
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-be.md
parent_task_id: TASK-41
priority: high
type: feature
ordinal: 327000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: Codex. Làm trước mọi subtask FE; hợp đồng API dưới đây là chuẩn cho ERA-FE-W và ERA-FE-A.

Vì sao: Writer muốn thêm thời kỳ mới (vd "Lúc nhỏ") ngay lúc viết kịch bản; hiện phải tạo biến thể ở màn Bible rồi quay lại chọn, và nếu gọi 2 lệnh rời thì có thể gắn chương thất bại giữa chừng. Artist không được báo có thời kỳ mới cần vẽ. Hàng đợi vẽ (`GetBibleDesignQueue`) chỉ đếm chương qua `chapter_bible_bindings`, bỏ sót thời kỳ chỉ dùng theo Panel (`panel_bible_variants`). Bàn vẽ không biết bản đang hiện là bản theo Panel hay bản của chương, nên FE đoán theo tên.

HỢP ĐỒNG API (Q40):
1) `POST /api/series/{seriesId}/bible/entries/{entryId}/variants` (Writer, giữ route và kiểu trả `BibleEntryRevisionDto`). Body `CreateBibleVariantRequest` thêm 2 trường tuỳ chọn: `chapterId: Guid?`, `bindTo: "chapter" | "panel" | null`.
   - Không có `chapterId`: hành vi cũ + gửi thông báo Artist (mục 3).
   - Có `chapterId`: chương phải thuộc series (404), kịch bản chương chưa Frozen (409 `SCRIPT_FROZEN`), `stageName` bắt buộc và chưa trùng biến thể có sẵn của mục (409).
   - `bindTo = "chapter"`: trong cùng transaction, gắn bản mới cho chương như `SetChapterCastRevisionCommand` (Writer chọn, tính lại kế thừa chương sau, chạy `BibleChangeConsistency` snapshot/reconcile). Lỗi gắn → không tạo biến thể.
   - `bindTo = "panel"`: chỉ tạo; FE đặt `revisionId` vào `castRevisions` của Panel và lưu cùng kịch bản (Q24 D2).
2) `GET /api/series/{seriesId}/bible/design-queue`: mỗi mục thêm `panelUsages: [{ chapterNumber, pageNumber, panelNumber }]` (Panel của chương chưa Frozen dùng đúng bản đó qua `panel_bible_variants`) và `waitingChapterNumbers` gộp cả chương có Panel dùng bản đó.
3) Thông báo: khi tạo biến thể mới, báo mọi thành viên vai Artist của series (dùng `BibleNotifications`/kênh notification sẵn có). Tiêu đề "Cần vẽ tạo hình: {Tên mục} – {Thời kỳ}", nội dung có "Chương {N}" khi có `chapterId`. Không báo người tạo.
4) `GET /api/panels/{panelId}/bible`: `BibleEntryDto` (hoặc DTO trả về của query này) thêm `isPanelStage: bool` = true khi bản lấy từ `panel_bible_variants` của Panel đó. Thêm trường tuỳ chọn, không phá consumer cũ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tạo biến thể với chapterId và bindTo=chapter gắn bản mới cho chương, chương sau chưa chốt kế thừa theo, trong một transaction
- [x] #2 Kịch bản Frozen trả 409 SCRIPT_FROZEN, chương khác series trả 404, trùng tên thời kỳ trả 409, vai khác Writer trả 403; không có bản nháp mồ côi nào được tạo khi lỗi
- [x] #3 bindTo=panel chỉ tạo biến thể Draft, không đổi binding của chương
- [x] #4 Artist của series nhận một thông báo khi có thời kỳ mới; người tạo không nhận
- [x] #5 Design queue trả panelUsages và đếm cả chương chỉ dùng bản đó theo Panel
- [x] #6 GetPanelBible trả isPanelStage đúng cho bản theo Panel và bản của chương
- [x] #7 Có unit test cho từng điều trên; dotnet build xanh; chỉ chạy test module bible
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05: merged into BE trungkien 47adee3f (Codex + Claude review). Local only, not pushed. Covered end-to-end by EraFlowScenarioTests (TASK-41.5, merged fd866d08).
<!-- SECTION:NOTES:END -->
