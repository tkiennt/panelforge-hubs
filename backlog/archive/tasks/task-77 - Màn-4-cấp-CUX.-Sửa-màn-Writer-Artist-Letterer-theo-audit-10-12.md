---
id: TASK-77
title: '[Màn 4 cấp] CUX. Sửa màn Writer, Artist, Letterer theo audit 10/12'
status: In Progress
assignee: []
created_date: '2026-12-10T09:07:50Z'
updated_date: '2026-12-25T07:28:20Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies: []
references:
  - TASK-42
  - TASK-58.3
  - TASK-26
  - >-
    C:/Users/ASUS/AppData/Local/Claude-Data/anthropicpbc.claude_fnn82j28hfe8t/side-session-notes/local_071ba8e2-df9d-488f-a643-45c4071a04a1/contributor-ux-audit-2026-12-10.md
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/architecture/core-flows-sequence-diagrams.md
  - docs/spec/DESIGN_RULES.md
priority: high
type: enhancement
ordinal: 468000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu audit các màn của người đóng góp trước đợt sửa UI tiếp theo (10/12). Audit đọc code nhánh trungkien và mở app thật bằng ba tài khoản seed writer/artist/letterer@panelforge.com. Đường đi có 5 màn: /my-work → Tổng quan studio → Tổng quan series → Khung chương → Bàn làm việc.

Kết quả: TASK-42 (màn 4 cấp) đã Done nhưng còn lỗi làm sai việc. Có nút "Bắt đầu" trên ô chưa làm được. Link mở bàn vẽ mất công đoạn. Writer bị báo "Chưa có việc". Số đếm lệch giữa các cấp. Ngoài ra còn nhãn không thống nhất và khối thông tin lặp.

Task cha gom các sửa theo ba mức: chặn việc (CUX-01..06), gây nhầm (CUX-07), làm gọn (CUX-08..09), cộng một việc seed (CUX-10). Phần chữ và khối trùng ở Tổng quan người đóng góp đang làm ở TASK-58.3; các task CUX không làm lại phần đó.

Sở hữu: màn người đóng góp thuộc phiên "Share UI" (CTR/TASK-42), component dùng chung thuộc phiên "Shared component" (SUI/TASK-26). Người điều phối giao task con cho đúng phiên.

Báo cáo đầy đủ và 11 ảnh chụp nằm ở thư mục ghi chú dùng chung của phiên điều phối: contributor-ux-audit-2026-12-10.md và contributor-ux-audit-shots/.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi task con CUX-01..10 ở trạng thái Done hoặc được Kiên chuyển đi có ghi lý do
- [ ] #2 Với ba vai seed, số việc và nút chính của cùng một việc khớp nhau ở /my-work, Tổng quan studio, Tổng quan series và Khung chương
- [ ] #3 Ảnh trước/sau ở 1440 px cho cả 5 màn của ba vai được đính vào task
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 (gom nhánh): `trungkien-cux-p1` đã nằm hết trong trungkien (rev-list = 0). Đã gỡ junction node_modules, xoá worktree `.worktrees/panelforge-fe-cux-p1` và nhánh.

2026-12-25 (rà plan): 11 task con đã Done. Tiêu chí 2 và 3 (số việc khớp giữa các màn, ảnh trước/sau) chưa ai nghiệm thu; các màn đã làm lại nhiều lần sau 12/2026 nên ảnh trước/sau không còn ý nghĩa. Lưu trữ thay vì đánh Done. Việc đối chiếu số việc giữa các màn đưa vào đợt nghiệm thu giao diện.
<!-- SECTION:NOTES:END -->
