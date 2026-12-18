---
id: TASK-89.8
title: STY-10. Tab Cốt truyện của Series và cột bối cảnh trong màn soạn kịch bản
status: Done
assignee: []
created_date: '2026-12-14T07:11:53Z'
updated_date: '2026-12-18T09:48:28Z'
labels:
  - v3
  - STY
  - fe
milestone: m-0
dependencies:
  - TASK-89.2
  - TASK-89.3
  - TASK-89.4
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-89
priority: medium
type: feature
ordinal: 524000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dữ liệu của STY-02..05 cần một chỗ nhìn tổng thể và một chỗ dùng ngay khi viết. Writer viết chương mới phải thấy được tóm tắt chương trước, tuyến truyện đang mở, trạng thái nhân vật có mặt, thay vì mở nhiều màn. Bố cục ở plan 32 §5. Dựng trên primitive mới của plan 33 nếu đã có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Thanh tiêu đề Series có tab Cốt truyện cạnh Tổng quan và Kho kịch bản (spec V3 §13, route /series/:id/story từ RDS-V01): dòng thời gian theo thứ tự phát hành và trong truyện, dải arc, danh sách tuyến truyện, lưới nhân vật × chương. Series Bible giữ ở sidebar
- [x] #2 Màn soạn kịch bản có cột bối cảnh với tiền đề, arc, dàn ý, tóm tắt chương trước, tuyến đang mở, trạng thái nhân vật có mặt
- [x] #3 Nút và ô sửa chỉ hiện với vai có quyền theo Q61; Publisher chỉ đọc
- [x] #4 Chuỗi song ngữ, i18n:check xanh, có test view
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: đổi "Bảng cốt truyện" thành tab Cốt truyện trên thanh tiêu đề Series theo spec V3 §13 và UIP-1 (3 tab Tổng quan · Kho kịch bản · Cốt truyện; Series Bible ở sidebar). Phần FE trùng RDS-V22 của plan 33. Bảng Liên kết tầng Toàn Series là một chế độ xem trong tab này (MIG-Q1, plan 34 MIG-14), không thuộc task này.

2026-12-16: ở P1 của plan 34 (§6). Route tab Cốt truyện dựng ở TASK-93.2; bảng Liên kết Toàn Series ở TASK-93.7 (P0). Task này làm phần còn lại của tab và cột bối cảnh.

2026-12-18: tab Cốt truyện đã có Dàn ý (arc + chương + tóm tắt), tuyến truyện, lưới nhân vật × chương, bảng Liên kết. Còn thiếu: chế độ Dòng thời gian (phát hành vs trong truyện) và cột bối cảnh trong màn soạn (tóm tắt chương trước, tuyến mở, trạng thái nhân vật có mặt). Chia: Codex sty-10-ctx (worktree panelforge-agent-sty-10-ctx, ngăn 'Bối cảnh' ScriptContextPanel), agy sty-10-tl (worktree panelforge-agent-sty-10-tl, StoryTimeline). Brief ở _scratch/.agy-runs/tasks/. Claude nghiệm thu rồi merge vào trungkien.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 5f4aede8 + 2de2727a (chưa push).\n- Ngăn 'Bối cảnh' (Codex, d8b4c50d): nút đầu tiên trên thanh ngăn phải của màn soạn, chỉ đọc: tiền đề, arc (kèm mục tiêu), dàn ý, tóm tắt chương trước (báo lỗi thời), tuyến đang mở đến chương này và chương dự kiến trả, dữ kiện StoryFact tại chương cho nhân vật trong cast. Sửa tiền đề và dàn ý vẫn ở ScriptStoryStrip (quyền như cũ). Không đổi API.\n- Chế độ 'Dòng thời gian' (agy, e2c16b77) trong tab Cốt truyện: hai cột thứ tự phát hành và thứ tự trong truyện (chương chưa xếp ở cuối), nhãn thời gian và badge arc. Các phần khác của AC #1 (tuyến, lưới nhân vật × chương, quyền Q61) đã có từ 89.2..89.5.\n- Kiểm: tsc sạch, i18n:check xanh, vitest ScriptContextPanel + ScriptEditorView + useScriptDrawers 57/57, StoryTimeline + StoryOutlineView và test liên quan 150/150. Chưa xem trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
