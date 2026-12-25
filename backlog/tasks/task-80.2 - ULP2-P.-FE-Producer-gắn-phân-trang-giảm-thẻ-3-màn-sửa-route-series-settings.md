---
id: TASK-80.2
title: >-
  ULP2-P. [FE] Producer: gắn phân trang, giảm thẻ 3 màn, sửa route series
  settings
status: Done
assignee: []
created_date: '2026-12-10T18:53:52Z'
updated_date: '2026-12-25T07:27:59Z'
labels:
  - ui-loop
  - producer
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 490000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: vòng 2 (`554f13fb`) và vòng 3 (`6b1f65e7`, gồm sửa màu skeleton dùng chung).

Worktree `panelforge-agent-producer-ui` đang sạch.

Còn lại:
1. Gắn phân trang: chạy lại brief `.agy-briefs/ui-producer-2.md`, đọc diff, kiểm tra rồi merge.
2. Giảm thẻ:
   - Tổng quan Series: từ 16 xuống 9 thẻ.
   - Tổng quan Studio: bỏ lưới thẻ chương.
   - Doanh thu Studio: gỡ 4 thẻ lồng.
3. Route `/series/{id}/settings` đang hiện màn tổng quan, cần sửa.
4. Dọn worktree.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Sau khi dừng, làn Producer làm thêm ở `b05b4c4c` (đã merge vào trungkien, chưa push):
- Bảng điều khiển chi tiết có ô lọc Series áp dụng cho cả 3 tab.
- Doanh thu có phân trang.
- Thanh dưới bỏ các chip mức dùng bị lặp.
47/47 test pass, đã kiểm tra ở 1440 và 375 px.
Khi làm tiếp, đối chiếu lại mục 1 (phân trang) trước khi chạy lại brief `ui-producer-2`.

2026-12-11 vòng 4 (lane-producer), worktree panelforge-agent-producer-ui, nhánh feature/producer-ui-fe, CHƯA merge. Commit FE: 652ec017 (phân trang Doanh thu Series theo chương, Nhân sự, Doanh thu Studio theo series, tiến độ thành viên), 459e6d83 (Tổng quan Series từ dải 4 + 10 panel còn dải 4 + 5 panel: tab tiến độ, panel Bible gộp, panel Số liệu sản xuất có tab), b8b9e8ed (Tổng quan Studio: kệ series mặc định dạng hàng, header Tiến độ không vỡ chữ ở 375; Doanh thu Studio bỏ 4 thẻ lồng trong Lượt đọc). Kiểm: tsc 0 lỗi, i18n:check đạt, badge:check không có lỗi mới ở producer, vitest 7 file 49/49. Ảnh trước/sau: side-session-notes/local_afff247e…/producer-ui-shots/r4-*. Route Cài đặt Series: gỡ có chủ đích ở 008934da (quyết định 2026-12-10), đang chờ Orchestrator chốt có dựng lại trang tối giản + nav hay không.

Vòng 5 (2026-12-11): bỏ đầu trang Tổng quan Series theo yêu cầu Kiên (bìa, tên, dòng định dạng); 2 nút Bảng việc / + Chương vào panel Việc cần làm (commit 52a08adc + sửa xuống dòng 375 px qua prop tuỳ chọn headerClassName của NeedsYouPanel). Rà route Cài đặt Series: route đã đúng, không cần sửa (không link/nút/menu nào trỏ /series/:id/settings). badge:check: 0 lỗi cứng trong roles/producer. Chi tiết: side-session-notes/local_afff247e…/ui-loop-producer.md mục Vòng 5.

Việc nhỏ còn lại cho phiên sau (Kiên chuyển ưu tiên sang chuẩn bị deploy, 2026-12-11):
- 6 lỗi prettier (chỉ định dạng) ở `roles/producer/views/chapter-production/PreProductionTab.tsx:281` và `PreProductionTab.test.tsx:121-125`. Sửa bằng `npx prettier --write` cho 2 file.
- `AppShellSidebar.tsx:762` còn `'settings'` trong danh sách màn series cần giữ khi đổi series. Không gây hại vì route đã redirect, có thể bỏ.
- badge:check còn 2 lỗi cứng ngoài làn Producer: `writer/components/script/PanelStageModal.tsx` (handRolled) và `shared/features/my-todos/RoleCountChips.tsx` (literal).
- Sau vòng audit có 3 commit mới: 52a08adc (bỏ đầu trang Tổng quan Series theo yêu cầu Kiên), 8e13e0a2 (`NeedsYouPanel` thêm prop tuỳ chọn `headerClassName`), 0d6035ef (lint ink-faint, VHC-08). Đã gửi Orchestrator audit trước khi merge. Đã đồng bộ trungkien 2e96d9c3 vào làn ở 3c993e7a.

Đã merge 2026-12-11: `9ab51997` trên trungkien (merge --no-ff từ feature/producer-ui-fe `34a4d97a`, chưa push). Orchestrator đã duyệt cả 52a08adc, 8e13e0a2 (NeedsYouPanel.headerClassName, có ghi vào UI_LOOP_PROTOCOL › Thay đổi primitive dùng chung) và 0d6035ef. Kiểm trên 3c993e7a: tsc 0 lỗi, i18n:check đạt, 11 file test 108/108. Lần đồng bộ cuối (34a4d97a) chỉ kéo thêm commit admin, không trùng file nào với làn này, nên chỉ chạy lại i18n:check. Đã xoá worktree panelforge-agent-producer-ui: gỡ junction trước, rồi `git worktree remove`, rồi xoá nhánh. Lỗi prettier ở PreProductionTab để lại tới sau deploy.

2026-12-11 (gom nhánh): phần Reader đọc từng chương + mục lục phân trang (eb131b61, nhánh ui-workbench-fe) đã vào trungkien FE ở `3f506d54` (chưa push). Test SeriesReaderView xanh.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn Producer có phân trang và giảm thẻ, merge FE 9ab51997 (2026-12-11), 108/108 test lúc merge. Đóng khi rà plan 2026-12-25.
<!-- SECTION:FINAL_SUMMARY:END -->
