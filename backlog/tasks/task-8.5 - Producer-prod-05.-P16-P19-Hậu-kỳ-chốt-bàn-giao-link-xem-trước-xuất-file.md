---
id: TASK-8.5
title: '[Producer] prod-05. P16/P19 Hậu kỳ (chốt, bàn giao, link xem trước, xuất file)'
status: Done
assignee:
  - agy
created_date: '2026-11-29T10:25:25Z'
updated_date: '2026-12-05T08:53:25Z'
labels:
  - producer
dependencies: []
references:
  - .agy-briefs/prod-05-postproduction.md
parent_task_id: TASK-8
ordinal: 274000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Giao agy (run id prod-05b), worktree .worktrees/fe-producer-screens, nhánh trungkien-producer-screens, từ e0485d03.
1. Chuyển buildGateRows sang src/roles/producer/lib, giữ nguyên hành vi, hết eslint warning react-refresh.
2. Viết PostProductionTab.test.tsx: chưa tới hậu kỳ, chốt disabled khi canApprove=false, bàn giao gọi handOffChapter, đã phát hành, thu hồi link.
3. tsc, eslint file đã đổi, vitest liên quan. Claude nghiệm thu diff. Không merge, không push.
Giữ nguyên các quyết định ở ghi chú (3) và (4).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
e0485d03 (Claude code, agy hết quota): PostProductionTab theo §3.11.7 — kiểm tra từ lock gate, thumbnail 8 trang + "+n", Chốt (approveChapter), Bàn giao (handOffChapter), Huỷ chốt có lý do (reopenChapter + ReasonForm), link xem trước (PreviewLinksModal để tạo, thu hồi inline), ChapterExportPanel (TanStack Query). isHandedOff → phase published. CheckRow dùng chung với tab Tiền SX. tsc/eslint/i18n PASS, 59 test producer xanh.

CÒN THIẾU trước khi Done: (1) PostProductionTab.test.tsx chưa viết (chưa tới hậu kỳ, chốt disabled khi canApprove=false, bàn giao gọi handOffChapter, đã phát hành, thu hồi link). (2) Chuyển buildGateRows sang src/roles/producer/lib (eslint warning react-refresh). (3) 'Trả về sản xuất' khi chưa chốt không có API riêng → đang ẩn; 'Huỷ chốt' dùng reopenChapter. (4) Link xem trước cần email người nhận (CreatePreviewLinkRequest) nên tạo qua modal, URL chỉ hiện lúc tạo.

29/11 nghiệm thu prod-05b (agy): 6cbe829c chuyển buildGateRows sang src/roles/producer/lib/postProduction.ts, giữ nguyên hành vi; 3d65879c thêm PostProductionTab.test.tsx (8 test đạt theo báo cáo agy). Script verify: typecheck và eslint PASS. Verify báo FAIL vì App.test.tsx, nhưng chạy lại ở e0485d03 và 3d65879c đều hỏng đúng 5 test giống nhau, nên là lỗi có sẵn.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Hoàn tất tab Hậu kỳ P16/P19 trên nhánh trungkien-producer-screens (HEAD 3d65879c): giao diện ở e0485d03, chuyển buildGateRows sang lib (6cbe829c) và thêm 8 test (3d65879c). Typecheck và eslint đạt. 5 test hỏng trong App.test.tsx giống hệt trước lượt này. Chưa kiểm tra trên trình duyệt, chưa merge, chưa push; Kiên kiểm thử nhánh trước khi merge. Còn cần chốt: spec giới hạn link xem trước 72 giờ, brief ghi 7 ngày, backend cho tối đa 720 giờ.
<!-- SECTION:FINAL_SUMMARY:END -->
