# 15 · THỜI KỲ NHÂN VẬT XUYÊN VAI (`ERA`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Spec:** Module 1 (Bible), BR-15, Q18–Q24, Q32, **Q40** (decision log). **Nối tiếp:** `02_BIBLE_PLAN.md` (BIB-09..BIB-19), TASK-28 (Writer chọn bản theo chương/Panel).
> **Backlog:** TASK-41 (cha), TASK-41.1..41.5. **Repo:** `PanelForge_FA26SE251`, `panelforge-fe`. Không có Mobile.
> **Lập ngày:** 2026-12-04 · đọc code nhánh `trungkien` của BE và FE.

## 0. Tóm tắt

- **"Thời kỳ" = biến thể tạo hình** (`BibleEntryRevision.StageName`, BR-15 thay Era Versioning). Không thêm entity, vai hay state machine.
- Trạng thái thời kỳ là `BibleRevisionStatus` sẵn có: **Draft (nháp, chờ Artist vẽ) → ConceptSubmitted (đã vẽ, chờ Editor) → CanonLocked (đã khoá)**, nhánh `ReworkRequired` (vẽ lại).
- Phần lõi đã chạy: gắn bản cho chương + theo Panel, kế thừa về sau, Gate 1 chặn bản chưa khoá. Việc còn lại là **nối đứt gãy giữa các vai** ở 4 màn.

## 1. Bảng khoảng trống (audit 2026-12-04)

| Bước | Đã có (file / endpoint) | Thiếu |
|---|---|---|
| 1. Writer chọn thời kỳ cho chương / Panel | `POST /api/chapters/{id}/cast/{entryId}/revision` + preview (`SetChapterCastRevisionCommand`, `PreviewChapterCastRevisionQuery`); Panel đi trong payload lưu kịch bản (`ScriptStructureRules`, `panel_bible_variants`); FE `ChapterCastEntityCard.tsx`, `chapterCastStage.ts`, `ScriptLineBlockNode.ts` (TASK-28) | Ô chọn chỉ ghi "Đã khóa/Chờ khóa", không rõ chờ ai. Lỗi mở: bỏ giai đoạn cuối của Panel không lưu (`ScreenplayFlowEditor.tsx`, ghi ở TASK-28) |
| 2. Writer tạo nháp thời kỳ, không rời kịch bản | `POST /api/series/{id}/bible/entries/{entryId}/variants` (Writer) — chỉ dùng ở `SeriesBibleView` | Không có lối tạo trong kịch bản; tạo + gắn chương là 2 lệnh rời (nháp mồ côi khi lệnh 2 lỗi) |
| 3. Artist vẽ thời kỳ | `POST .../concept` (Artist), `GET .../design-queue` (mỗi thời kỳ một việc), màn Bible | Artist không được báo; không có lối vào từ màn Artist; badge chỉ đếm "chờ duyệt"; queue bỏ sót thời kỳ chỉ dùng theo Panel |
| 4. Editor chốt | `POST .../revisions/{id}/confirm` (Editor ≠ Artist, BR-06), `BibleEntryReviewPanel.tsx` | Không thiếu |
| 5. Producer xem & mở sản xuất | `ChapterCastGate.EvaluateStartAsync` (chương + Panel), `GetChapterReadinessQuery`, `StartProduction` 409; `GET /api/chapters/{id}/cast`; FE `PreProductionTab.tsx` | Chỉ một dòng "Series Bible" đạt/chưa; không có danh sách thời kỳ + trạng thái |
| 6. Artist biết vẽ thời kỳ nào ở bàn vẽ | `GET /api/panels/{id}/bible` (`GetPanelBibleQuery`, theo Panel rồi binding), `PanelModelSheetBlock.tsx` | Ảnh ưu tiên `entry.referenceImageUrl` (ảnh cấp mục) thay ảnh của đúng bản; nhãn "Flashback" đoán theo tên |
| Đổi thời kỳ sau Gate 1 | Q32 khoá cứng kịch bản; `BibleChangeConsistency` chạy khi đổi bản của chương chưa duyệt | Không thiếu (giữ Q32) |

## 2. Thiết kế

### 2.1. Giao diện theo vai
- **Writer** (bàn viết kịch bản): ô chọn thời kỳ ở thẻ mục của Danh sách thực thể chương và ở Panel có chip trạng thái và mục cuối **"+ Thời kỳ mới…"** → form tại chỗ: Tên (bắt buộc), Tuổi, Ghi chú cho Artist. Lưu là tạo nháp và chọn luôn.
- **Artist**: màn chọn chương có dòng **"Tạo hình cần vẽ (N)"** mở hàng đợi Bible; badge "cần vẽ" ở mục Bible; nhận thông báo khi có thời kỳ mới. Ở bàn vẽ, Model Sheet mỗi nhân vật hiện **ảnh của đúng thời kỳ**, nhãn "{Thời kỳ} · v{n}" và chip "Theo Panel".
- **Editor**: giữ màn duyệt Bible hiện có (xác nhận = khoá).
- **Producer**: tab Tiền sản xuất có bảng **"Thời kỳ chương cần (đã khoá x/y)"**: Tên · Thời kỳ v{n} · Nguồn · Trạng thái; nút Bắt đầu sản xuất theo `canStartProduction`.

### 2.2. Logic
| Hành động | Ai (server) | Điều kiện |
|---|---|---|
| Chọn / tạo nháp thời kỳ cho chương, Panel | Writer | Kịch bản chưa Frozen (Q18, Q32) |
| Nộp concept | Artist | Bản chưa khoá |
| Khoá (xác nhận) | Editor ≠ Artist đã nộp (BR-06; trừ `AllowSoloCreatorReview`) | Bản đang ConceptSubmitted (Q20) |
| Yêu cầu vẽ lại | Producer, Writer, Editor | (Q22) |
| Bắt đầu sản xuất | Producer | Mọi bản chương dùng (của chương + theo Panel, thực thể hình ảnh, không Quần chúng) CanonLocked (Q21, Q23) |

- **Gate 1 chặn khi có thời kỳ nháp** (Q21/Q23, giữ nguyên `ChapterCastGate`).
- **Sau Gate 1** (Q32, Q40-4): chương đã chạy giữ nguyên bản; tạo/đổi thời kỳ có `chapterId` của chương đó trả 409. Đổi chỉ áp dụng từ chương sau chưa chốt. Editor khoá bản thay thế của cùng thời kỳ → `BibleChangeConsistency` kiểm lại chương chưa duyệt và đánh dấu lỗi ảnh cũ là Stale (đã có).

### 2.3. Hợp đồng API (ERA-BE, TASK-41.1)
1. `POST /api/series/{seriesId}/bible/entries/{entryId}/variants` thêm `chapterId?`, `bindTo?: "chapter" | "panel"`. `chapter`: tạo + gắn chương trong một transaction (như `SetChapterCastRevisionCommand`); `panel`: chỉ tạo, FE đặt vào `castRevisions`. Lỗi: 404 chương khác series, 409 `SCRIPT_FROZEN`, 409 trùng tên thời kỳ, 403 không phải Writer. Trả `BibleEntryRevisionDto` như cũ.
2. Thông báo Artist của series khi tạo biến thể mới (không báo người tạo).
3. `GET .../design-queue`: thêm `panelUsages[{chapterNumber,pageNumber,panelNumber}]`, `waitingChapterNumbers` gộp chương dùng theo Panel.
4. `GET /api/panels/{panelId}/bible`: thêm `isPanelStage`.

## 3. Task & thứ tự

| # | Task | Repo | Người làm | Chờ |
|---|---|---|---|---|
| 1 | TASK-41.1 ERA-BE | BE | Codex | — |
| 1 | TASK-41.4 ERA-FE-P | FE | agy | — (dùng `/cast` có sẵn) |
| 2 | TASK-41.2 ERA-FE-W | FE | Codex | 41.1 |
| 2 | TASK-41.3 ERA-FE-A | FE | agy | 41.1 |
| 3 | TASK-41.5 ERA-QA | BE + FE | Claude session | 41.1–41.4 |

Brief: `D:\FPT-STUDY\10_FALL-2026\SEP490\.agy-briefs\era-<id>.md`. Mỗi người viết làm trong sandbox riêng (`worktree_manager.ps1`), chỉ chạy test module bible / file FE đã sửa, không push; merge vào `trungkien` khi user duyệt.

## 4. Changelog

| Ngày | Mục | Trạng thái | Ghi chú |
|---|---|---|---|
| 2026-12-04 | Q40, TASK-41 | Lập kế hoạch | Audit + thiết kế, chưa sửa code |
