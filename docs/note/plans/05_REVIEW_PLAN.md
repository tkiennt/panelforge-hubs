# 05 · GATE 2 — KIỂM DUYỆT TRANG & CÔ LẬP LỖI CẤP PANEL (`REV`)

> **Rà ngày 2026-12-25** (đọc mã `trungkien`: BE `8efd29c1`, FE `f88a1d10`; không chạy test). Khối này đúng hơn các ô trạng thái cũ bên dưới.
> - **Đã xong:** REV-02, 03, 04, 07. Trả sửa theo trang và đánh dấu khung lỗi, thay cho "khung khác giữ Approved".
> - **Bỏ:** REV-08 (đã chọn khung trực tiếp), REV-10 (duyệt theo trang là chủ ý).
> - **Còn làm (PLR-3):** REV-06. `ChapterReviewView.tsx` vẫn mở qua `ReviewView` và lưu danh sách kiểm trong localStorage; gộp vào `ChapterReviewTab`.
> - **Chờ Kiên:** REV-05 so ảnh kiểu trượt hoặc chồng lớp.

> **Spec:** Module 3, §5.2 máy trạng thái 2 và 3, §6.1 mục 1 (chọn Panel đích, bỏ ngưỡng 15% theo Q35), BR-06/26 (4 mắt), BR-27.2, BR-39..41.
> **Thay cho:** plan tổng P2-01..P2-05, P6-01; UI GĐ8 của `ANTI_SLOP_REFACTOR_PLAN.md`; `UI_REFACTOR_CHECKLIST` B4; Lucian #302, #176, #180; `panelforge-fe/docs/implement-plan/ongoing/editor-review-screens.md`.
> **Repo:** `PanelForge_FA26SE251`, `panelforge-fe`.

---

## 1. Đã xong

| Hạng mục | Bằng chứng |
|---|---|
| Hàng đợi Editor | `GetEditorReviewQueueQuery`, FE `ReviewView.tsx`, `EditorDeskView.tsx` |
| **Luật 4 mắt đủ hai vế** (người làm, người từng nộp → 403) | `Assignments/Common/ReviewRules.cs:25-30`; P0-04 bổ sung cho `ReturnWorkFromReviewCommand` (commit `916eda2`) |
| Trả bài kèm mô tả + vùng khoanh (validate vùng) | `ReturnWorkFromReviewCommand`, `ChangeRequest.ValidateRegion` |
| Vòng đời CR `Open → Resolved → Verified` (+ Reopen, Reject) | `ChangeRequest.*`, commands tương ứng |
| Tiến độ theo Panel (`StageProgress.ReopenForRework/RequestChanges`) | `Domain/Entities/Workflow/StageProgress.cs` |
| Consistency findings (AI + luật) | `Features/Consistency/*`, FE `VisualChecksTab.tsx` |
| Bố cục duyệt chung cho mọi cổng Editor (bài nộp ở giữa, tab Notes / Checks, thanh Return / Approve), mảnh dùng chung `review-shared/` (`ReasonForm`, `DecisionBar`, trạng thái CR, nháp theo bài nộp) | FE `roles/editor/views/review-shared/*` |
| Duyệt artwork Page/Panel: bài nộp hiện tại, so sánh side-by-side với bài đã quyết lần trước, khoanh vùng dạng nháp, verify / reopen / drop, triage nhất quán, impact review | FE `ReviewView.tsx` |
| Duyệt kịch bản: ghi chú dòng/scene thành CR có neo (`SceneId`, `ScriptLineId`, `QuotedText`) | FE `ScriptReviewView.tsx` |
| Comic reader review mode cho Editor trong `ScriptReviewView` (UIQ-11o) | FE `ScriptReviewView.tsx` tích hợp chế độ đọc truyện kiểm định |
| Duyệt thiết kế Bible cho Editor (`editor/bible`) | FE `BibleReviewView.tsx` |
| Series Continuous Reader & Ghim nhận xét toạ độ (UIQ-11r) | `/workspaces/:wId/series/:sId/read`, `SeriesReaderView.tsx`, `POST /api/chapters/{chId}/pages/{pageId}/comments`, `ConvertCommentToReworkCommand` |

## 2. Task

#### REV-01 · `FindIntersectingPanelIds` ≥ 15% (Chuẩn hóa công thức D8 mẫu số min-area) — BE + FE · ✅ Hoàn thành trên nhánh `deploy` (commit `f4996dc`)
- Đã hoàn thiện thuật toán Domain thuần `PanelOverlap.OverlapRatio`:
  $$\text{OverlapRatio} = \frac{\text{Area}(\text{ErrorBox} \cap \text{PanelBox})}{\min(\text{Area}(\text{ErrorBox}), \text{Area}(\text{PanelBox}))} \ge 15\%$$
  Khắc phục lỗi chia cho diện tích ErrorBox khiến vùng khoanh lớn phủ trọn panel nhỏ bị tính sai tỷ lệ.
- [x] Tích hợp với `ChangeRequestRules.FindIntersectingPanelIds`: Tự động nhận diện chính xác các Panel bị lỗi khi Editor khoanh vùng.
- [x] Unit test `PanelOverlapTests`: Kiểm tra ca vùng lỗi lớn bao trọn panel nhỏ vẫn nhận diện chính xác panel.

#### REV-02 · Định tuyến theo lớp lỗi Artwork / Lettering — DB + BE + FE · ✅ lưới V3 (2026-11-28) · cũ P2-02
- Lưới V3: lớp Tranh → ô vẽ cuối nhánh tranh của trang; lớp Chữ → ô Lettering cùng trang (đã tự duyệt thì mở lại, Letterer được báo). Nộp lại ô = CR `Resolved`; duyệt ô cổng = `Verified` cho ô cổng + ô cuối nhánh song song cùng trang; còn CR `Open` thì duyệt 409.
- [ ] `ChangeRequest.Layer` (`Artwork | Lettering`) + migration.
- [ ] `Lettering` → Letterer được giao Page (fallback Artist của Page); `Artwork` → Artist giữ Panel (ưu tiên Panel > Page > Chapter).
- [ ] CR Lettering không đổi trạng thái lớp Ink.
- [ ] FE chọn lớp lỗi khi khoanh vùng.

#### REV-03 · Check Balloon Fit khi Panel bị sửa nét — BE · ✅ lưới V3 (2026-11-28) · cũ P2-03
- Lưới V3: CR lớp Tranh trên khung có bóng thoại gọi `BalloonFitRules.FlagAsync`; duyệt bị chặn tới khi xác nhận (ART-06).
- [ ] Dùng chung cơ chế [ART-06](04_ARTWORK_PLAN.md); CR `Artwork` tạo cho Panel X bật cờ.
- [ ] Nộp lại Gate 2 bị chặn khi còn cờ chưa xác nhận (`PanelReworkRequired → CompositeUnderReview`).

#### REV-04 · Cô lập trạng thái Panel khi rework — BE · 🟡 · cũ P2-04
- [ ] Chỉ `StageProgress` của Panel lỗi → `ChangesRequested`; Panel khác giữ `Approved`; việc cấp Page không kéo cả trang về rework.
- [ ] `Approve Page` chỉ khi 100% CR của trang `Verified` (xác minh `ApproveAssignmentCommand` 🔍).
- [ ] Test end-to-end trang 5 panel, lỗi panel 2.

#### REV-05 · Chế độ so sánh trong ReviewView — FE · ❌ · cũ P2-05 · **cần user chốt**
- **Xung đột:** plan Editor cũ (`editor-review-screens.md`) đã **cố ý gỡ** Swipe, Onion-skin, Pixel diff, fullscreen khỏi màn duyệt để giữ "tính năng cơ bản, không rối công cụ". Spec V2.6 Module 3 mục 1 lại yêu cầu 3 chế độ + Pixel Diff. Chốt: làm lại theo spec, hay sửa spec giữ side-by-side?
- [ ] Toggle `Side-by-side | Swipe | Onion-skin` + slider opacity.
- [ ] Pixel diff bằng Canvas offscreen (tô màu pixel lệch + % khác), Web Worker nếu ảnh lớn.
- [ ] Căn giữa viewport composite 1200×1800, danh sách CR + thanh Approve / Request Changes bên phải (UI checklist B4).

#### REV-06 · Tách & dọn màn Editor — FE · ❌ · cũ UI GĐ8
- [ ] Phạm vi: `ReviewView.tsx` (~2.940), `ChapterReviewView.tsx` (~1.990), `ArtworkPanel.tsx` (~1.660), `ChapterProvenanceModal.tsx` (~1.150). (`ScriptReviewView` thuộc [SCR-21](01_SCRIPT_PLAN.md).)
- [ ] Tách khung so sánh, danh sách CR, bảng finding, thanh hành động duyệt.
- [ ] Màu trạng thái: Open rose, Resolved emerald, InReview amber; thay ~97 class lệch bảng ở `ChapterReviewView` và `ArtworkPanel`.
- [ ] Dialog/drawer đóng bằng Esc, có `aria-modal`.
- [ ] `ChapterReviewView` (duyệt cả chương): chuyển sang cùng bố cục (danh sách trang bên trái), trả việc theo từng assignment đích qua tab Notes dùng chung, bỏ checklist chỉ lưu cục bộ và `window.prompt` còn sót (từ `editor-review-screens.md` "Next").

#### REV-07 · (Tuỳ chọn) Ghim nhận xét & dải phiên bản — FE · ❌ · Lucian #302, #176
- [ ] Ghim CR tại toạ độ trên ảnh (dùng `RegionJson` có sẵn).
- [ ] Dải phiên bản v1/v2/v3 của Submission để so sánh/khôi phục (khôi phục = n+1, BR-08).

#### REV-08 · (Tuỳ chọn) PostgreSQL `box` + GiST — DB · ❌ · cũ P6-01
- [ ] Chỉ làm nếu REV-01 có vấn đề hiệu năng: cột `bounding_box box` song song JSON, index GiST, `&&`.

#### REV-09 · Mở lại trang đã duyệt trước Gate 3 (Q27 / REV-09) — BE + FE · ✅ Hoàn thành trên nhánh `deploy` (commit `177d82c`)
- [x] [BE] DB Migration `20261128151901_AddStageTaskFlaggedPanelIds`: Bổ sung `stage_tasks.flagged_panel_ids uuid[] NOT NULL DEFAULT '{}'`.
- [x] [BE] `ReopenStageTaskCommand` & `ConvertPageCommentToReworkCommand`: Cho phép cả Editor và Producer mở lại ô task, ghi nhận chính xác danh sách Panel cần sửa (`flaggedPanelIds`). Sau Gate 3 trả về `409 Conflict`.
- [x] [FE] `ChangeRequestRegionOverlay.tsx` & `ReviewView.tsx`: Hiển thị trực quan vùng khoanh lỗi và các panel bị cắm cờ ngay trên bàn vẽ và màn hình kiểm định của Editor.
- [x] [FE] Tổng quan Series & Drawer duyệt: Tái cấu trúc `EditorSeriesDashboardView`, `EditorChapterDetail`, `ReviewKpiStrip`, `reviewStats.ts`.

#### REV-10 · Phân tách PageReviewStatus và PanelStageProgress (D6) — DB + BE + FE · ❌
- [ ] [DB + BE] Tách biệt tường minh giữa `PageReviewStatus` (cấp Trang: `Draft`, `Reviewing`, `ChangesRequested`, `Approved`) và `PanelStageProgress` (cấp Panel: `InProgress`, `Submitted`, `InReview`, `ChangesRequested`, `Approved`) (Quyết định 2026-11-15 (D6)).
- [ ] [BE] Logic suy diễn: Trang đạt `PageReviewStatus.Approved` khi và chỉ khi 100% Panel thuộc trang đó có `PanelStageProgress == Approved` ở công đoạn tương ứng. Chặn không cho set trực tiếp `PageReviewStatus = Approved` nếu còn bất kỳ Panel nào chưa `Approved`.
- [ ] [FE] Kanban & Review UI: Badge trạng thái duyệt trang suy diễn từ tiến độ các Panel; tooltip hiển thị rõ tiến độ từng panel.

## 3. Changelog

| Ngày | Task | Trạng thái | Nhánh / Commit | Ghi chú |
|---|---|---|---|---|
| 2026-11-14 | REV-09 | Thêm | — (chỉ tài liệu) | Q27: Editor mở lại trang đã duyệt trước Gate 3 |
| 2026-11-12 | Luật 4 mắt | ✅ | BE `916eda2` (merge `f0ebc7c`) | P0-04 |
| 2026-11-12 | — | Lập kế hoạch | — | Gom từ plan tổng P2 + anti-slop GĐ8 |
