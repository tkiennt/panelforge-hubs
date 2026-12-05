---
id: TASK-12
title: '[Editor] Cải thiện giao diện màn Editor theo chuẩn màn Producer'
status: Done
assignee: []
created_date: '2026-11-30T17:39:33Z'
updated_date: '2026-12-05T08:55:51Z'
labels:
  - editor
  - fe
  - ui
dependencies: []
references:
  - layout-html/editor.html
  - .agy-runs/editor-ref/EDITOR_SCREENS_DETAIL.md
  - .agy-runs/editor-ref/PRODUCER_SPEC.md
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
priority: high
ordinal: 82000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 01/12: giao diện Editor (E01–E12, đã merge vào trungkien) còn sơ khai, cần cải thiện, tham khảo màn Producer. Bước 1: Claude đối chiếu Editor ↔ Producer (bố cục, mật độ thông tin, dùng primitive/widget dashboard, header, trạng thái tải/lỗi/rỗng, panel phải, bảng/lưới) + mock layout-html/editor.html, ra danh sách cải thiện cụ thể theo màn. Bước 2: code trong worktree riêng tách từ trungkien (Kiên kiểm thử trước khi merge), code first test later, không i18n:check, không push. Lưu ý: nhánh Letterer đã dời ChapterCardList/ChapterHistoryDrawer/PipelineTab sang src/shared/features/production — sửa các file này sẽ conflict khi merge Letterer, nên làm trên bản ở trungkien và ghi lại để merge.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: lượt 4 (section→Panel, icon Lucide, token) GIAO AGY; lượt 1–3 (khung Sản xuất chương, stepper dùng chung, era Bible) CLAUDE. Phiên Editor điều phối.

01/12 04:4x — Code + test xong, chờ Kiên kiểm thử. Worktree `.worktrees/fe-editor-improve`, nhánh `trungkien-editor-improve` (từ trungkien 0059fe97), HEAD b44a337c, chưa merge/push. Kế hoạch `.agy-runs/editor-ref/EDITOR_IMPROVEMENT_PLAN.md`.
- Lượt 1 số liệu thật hàng chờ/KPI (review-stats, Bản dịch, Nộp lại, Tranh luận): feadfafc..61f6125b.
- Lượt 2 duyệt trang (Giữ yêu cầu sau cờ VITE_FEATURE_CR_KEEP chờ BE keep, ghi chú trang, giữ nháp, phím tắt, drawer lịch sử chung): 0e8bde2b..c1c07015.
- Lượt 4 series/studio (Gantt chung, era Bible, khối lượng theo người, lượt duyệt theo tuần, lọc loại E02, tìm series E01): b200e0f8..a4995cbd, merge ffad5354.
- Lượt 3 đọc chương (ReadTab shared role=editor), kịch bản phiên bản/rút góp ý/Checks, phản hồi xem trước: bf495b93..71530978.
- Lượt 5 (agy) dark mode, i18n Ch., xoá BibleReviewView, ReasonForm thay window.prompt, ?page= tab Bản dịch: 14f07efe..c3a14c88 + Claude sửa 82cccf30.
- Test một lần 03:52: 281/328, 47 hỏng ở 7 file (đều do hành vi đổi có chủ ý) → agy editor-testfix 7aadfb50, 65edc3bc, b44a337c (+5 ca mới); chạy lại 10 file 100/100.
- Chờ Kiên: mở quyền đọc GET api/series/{id}/progress cho Editor (hiện Producer-only; FE ẩn khối khi 403). BE cần: C2b /keep (có ở trungkien-letterer-api), C1 editor-dashboard, C2a lý do CR + throughput tuần.
- Merge Letterer sẽ conflict: ChapterHistoryDrawer (giữ bản Producer), ChapterCardList, GanttTimeline, src/shared/lib/schedule.ts (add/add). Sau merge: ReadTab shared bỏ import roles/producer/lib.

01/12 — Kiên chốt mở quyền đọc tiến độ series cho Editor: BE trungkien 4fbf4ac3 (`GET api/series/{id}/progress` = Producer + Editor; test SeriesProgressEndpointPermissionTests). Build 0 lỗi, 8/8 test liên quan. FE nhánh trungkien-editor-improve giữ xử lý 403 (vẫn đúng với user chỉ là Editor cấp workspace không có vai Editor trong series).

01/12 05:2x — Kiên: mọi vai xem được bảng phân công → BE trungkien f03c1e80 (progress + task-grid/active mở cho 5 vai, plan-template giữ Producer). Lượt 6 FE: tab "Phân công" chỉ xem cho Editor (GridTab dời sang shared/features/production, prop readOnly; taskGridSelection sang shared/lib) 121fb853, e0b85352; Pipeline Editor xuống dòng không cuộn ngang bda42ba1. tsc/eslint 0, 4 file test 55/55. Nhánh trungkien-editor-improve HEAD bda42ba1, chờ Kiên kiểm thử.

IMP-8.5/8.7 phối hợp task review thuộc TASK-16 cho hàng chờ Pencil và vùng yêu cầu sửa. TASK-12 giữ phạm vi nghiệm thu Editor hiện tại; TASK-10.9 sở hữu E12.

02/12: xác minh commit cuối bda42ba1 đã có trên trungkien và origin/trungkien qua merge 2efb46f6; cập nhật ghi chú cũ 'chưa merge'. Đã chạy module review frontend 311/311, chạy riêng EditorChapterProductionView và PipelineTab 40/40. Giữ In Progress vì Backlog yêu cầu Kiên nghiệm thu giao diện; chưa có kết quả UAT thủ công. Không merge hoặc push thêm.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã làm 6 lượt cải thiện màn Editor E01–E12: số liệu thật cho hàng chờ, duyệt trang, Gantt, đọc chương, kịch bản, dark mode và tab Phân công chỉ xem. Tất cả đã merge vào trungkien (2efb46f6, HEAD bda42ba1). Test module review frontend đạt 311/311. Đóng khi dọn backlog ngày 03/12, vì việc cải thiện Editor tiếp theo và phần nghiệm thu UI đã chuyển sang TASK-19 (Editor UI v2).
<!-- SECTION:FINAL_SUMMARY:END -->
