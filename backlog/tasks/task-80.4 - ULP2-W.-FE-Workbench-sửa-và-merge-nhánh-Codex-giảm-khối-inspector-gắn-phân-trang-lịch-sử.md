---
id: TASK-80.4
title: >-
  ULP2-W. [FE] Workbench: sửa và merge nhánh Codex, giảm khối inspector, gắn
  phân trang lịch sử
status: To Do
assignee: []
created_date: '2026-12-10T18:53:55Z'
updated_date: '2026-12-11T04:58:26Z'
labels:
  - ui-loop
  - workbench
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 492000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: bàn vẽ chỉ mở một panel phụ mỗi lần, và breadcrumb dùng i18n (`2c6e8132`).

Chưa merge: nhánh `feature/ui-workbench-cx` (`1a4fbdae`, worktree `panelforge-agent-ui-workbench-cx`). Lượt Codex thứ hai bị chặn. Trước khi merge phải sửa 3 điểm trong `LettererDeskShell.tsx`:
1. `showStatus` đang so sánh nhãn đã dịch.
2. Số bóng đang lấy bằng regex cắt chuỗi `detail`, cần lấy từ dữ liệu.
3. `p.badge` đã bị bỏ, cần xem lại badge này chứa gì.
Writer Bible cũng chưa được xem trên màn hình.

Chưa làm:
- Gộp 2 tầng lọc ở bàn chữ. Việc này đụng component dùng chung `LetteringScriptPanel`, cần Main cho phép.
- Hồ sơ Artist đổi sang danh sách dòng.
- Inspector Artist giảm từ 5 khối còn 2.
- Gộp thanh trên của bàn viết.
- Gộp 2 rail ở bàn vẽ.
- Thêm "Xem thêm" hoặc phân trang cho lịch sử trang, lịch sử chương và phiên bản kịch bản.

Worktree còn giữ: `panelforge-agent-ui-workbench` và `panelforge-agent-ui-workbench-cx`.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã sửa 3 lỗi trong `LettererDeskShell`:
- chip trạng thái chọn theo tone bad/warn thay vì so nhãn đã dịch;
- bỏ regex cắt chuỗi `detail`;
- trả lại nhãn "Của bạn" khi không có chip.
Đã bỏ bảng mã số danh mục Bible mà Codex tự đoán, vì API trả enum dạng chuỗi. Merge vào FE trungkien ở `4bfb26e6`. tsc sạch, test letterer và writer/script 231/231 pass. Các mục "Chưa làm" vẫn còn nguyên.

Ngày 2026-12-11 đã dọn worktree `panelforge-agent-ui-workbench-cx` và xoá nhánh `feature/ui-workbench-cx`. Worktree `panelforge-agent-ui-workbench` (`32e7d096`, đã nằm trong trungkien) vẫn còn, dùng tiếp cho các mục "Chưa làm".
<!-- SECTION:NOTES:END -->
