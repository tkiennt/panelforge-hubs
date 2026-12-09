---
id: TASK-74.3
title: GĐ3 [BE+FE] Cổng nộp Pencil xét theo trang, FE chỉ hiện lý do của BE
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T06:42:37Z'
updated_date: '2026-12-09T08:05:50Z'
labels:
  - artwork
  - artist
dependencies:
  - TASK-74.1
parent_task_id: TASK-74
priority: high
type: bug
ordinal: 442000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cổng nộp Pencil đang kiểm phủ thoại cả chương nên Artist trang 1 bị chặn vì trang khác. ArtistDesk còn chặn theo luật riêng FE mà BE không có. Sau GĐ1 cách gắn dòng cố định theo kịch bản nên không cần kiểm phủ thoại nữa.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Nộp Pencil một trang chỉ kiểm khung của trang đó: đủ khung theo kịch bản, có vị trí, có ảnh
- [x] #2 Không còn kiểm phủ thoại toàn chương khi nộp
- [x] #3 ArtistDesk bỏ luật chặn riêng và hiện đúng lý do BE trả về
- [x] #4 Test BE và Vitest cho trường hợp trang khác chưa xong không chặn trang đang nộp
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-scene-gd3 (feature/scene-gd3-*).
BE:
1. StageProgressRules.ArtworkBlockReasonAsync nhận pageId + khung của trang: trang phải có khung (tập khung sau Gate 1 = kịch bản), thứ tự đọc >0 và không trùng (giữ luật cũ), mỗi khung có BoundingBox hợp lệ (PanelOverlap.HasArea), mỗi khung có ảnh ở stage hoặc có ảnh cả trang (giữ như cũ), báo số khung thiếu.
2. Gỡ ScriptCoverageBlockReasonAsync (ART-03) và lệnh gọi trong SubmitStageTasksCommand; sửa comment ART-03 ở DeletePanel.
3. xUnit TaskGridHandlerTests: trang khác chưa xong không chặn; thiếu vị trí; thiếu ảnh khung; trang không khung. Gỡ test ART-03.
FE:
4. ArtistDeskView + component con: bỏ luật chặn nộp riêng FE (số khung khớp kịch bản, ảnh từng khung...), hiện message lỗi BE khi nộp bị chặn.
5. Ẩn nút thêm/xoá trang, thêm/xoá khung cho Artist.
6. Vitest: hiện lý do BE, ẩn nút; i18n vi/en.
Gộp: merge trungkien vào nhánh sandbox, build/test, merge --no-ff vào trungkien; không push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sandbox commits: BE d32aee4b fix(artwork): gate pencil submit per page panels only; FE 3e5bb404 fix(artist): leave pencil submit checks to the backend.

BE: ArtworkBlockReasonAsync(db, stageId, pageId, pagePanels, rejectedAt) — trang không khung → chặn; thứ tự đọc <=0 / trùng → chặn (giữ luật cũ); khung không có BoundingBox hợp lệ (PanelOverlap.HasArea) → 'Khung N chưa có vị trí'; không có ảnh cả trang và có khung thiếu ảnh → 'Khung N chưa có artwork'. Ảnh cả trang vẫn tính là phủ mọi khung (giữ như cũ, export/ghép trang dùng được). Gỡ ScriptCoverageBlockReasonAsync + test ART-03.

FE: gỡ scriptCoverage, so khớp số khung theo kịch bản, getPageMissingPanelInfo (nộp đơn + ngăn nộp nhiều trang, badge 'Thiếu N khung'), xoá 11 key i18n vi/en không còn dùng. Lỗi nộp vẫn hiện nguyên văn message BE (readStageTaskError / toast batch). Gỡ handleAddPage/handleDeletePage/handleDuplicatePage khỏi ArtistDesk; ArtistBottomPageStrip/ArtistCanvaSidebar chỉ hiện nút khi có handler. Không có nút thêm/xoá khung riêng trong ArtistDesk (PanelLayoutControls không gắn vào desk); dựng lại bố cục giữ nguyên số khung do BE kiểm (PanelSetMismatch).

Test 'renumbers remaining pages…' đã gỡ (tính năng xoá trang bị ẩn), thay bằng test ẩn nút. Test 'blocks Submit Pencil below 100%' đổi thành nộp thẳng lên BE. TASK-31 drawer: không còn badge/chặn, hiện lý do 409 của BE, trang 2 chưa xong không chặn nộp trang 1.

Gộp vào trungkien (không push): BE 26039ebf (merge d32aee4b), FE 015926f9 (merge 3e5bb404 + sync trungkien 0bd25970). Sandbox scene-gd3 đã gỡ (rmdir junction node_modules trước), nhánh feature/scene-gd3-* đã xoá.

Kiểm tra: TaskGridHandlerTests + DeletePanel 95/95 pass; bộ lọc artwork+review+script (run_module_tests DryRun, chạy trong sandbox) 1423 pass / 6 fail đều là lỗi có sẵn (4 OTP/đăng nhập, 2 Integration Postgres). FE: tsc --noEmit sạch; Vitest ArtistDeskView + ArtistCanvaSidebar + ArtistBottomPageStrip 52/52 pass; i18n parity 100% (copy-check còn lỗi có sẵn ở writer/editor, gồm production.cast.syncedDrawerChanges). Lỗi prettier có sẵn ở ArtistDeskView (outdatedReason) không đụng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cổng nộp Pencil nay xét theo từng trang. BE `StageProgressRules.ArtworkBlockReasonAsync` chỉ kiểm khung của trang đang nộp: trang phải có khung, thứ tự đọc hợp lệ và không trùng, mỗi khung có vị trí (`PanelOverlap.HasArea`), mỗi khung có ảnh hoặc trang có ảnh cả trang. Đã gỡ kiểm phủ thoại toàn chương (ART-03 `ScriptCoverageBlockReasonAsync`) cùng test của nó. FE ArtistDesk bỏ các luật chặn riêng (phủ kịch bản, số khung theo kịch bản, ảnh từng khung khi nộp một hoặc nhiều trang) và hiện nguyên văn lý do BE trả về. Đã ẩn nút thêm/nhân bản/xoá trang (gỡ handler). Test mới: xUnit (trang khác chưa xong không chặn; thiếu vị trí/ảnh/khung bị chặn) và Vitest (ẩn nút, nộp thẳng lên BE, hiện lý do 409, trang chưa xong không chặn trang khác). Commit merge: BE 26039ebf, FE 015926f9, chưa push. Lưu ý: ảnh cả trang vẫn tính là phủ mọi khung (giữ luật cũ). ArtistDesk không có nút thêm/xoá khung riêng; dựng lại bố cục với số khung khác vẫn do BE chặn bằng `PanelSetMismatch`.
<!-- SECTION:FINAL_SUMMARY:END -->
