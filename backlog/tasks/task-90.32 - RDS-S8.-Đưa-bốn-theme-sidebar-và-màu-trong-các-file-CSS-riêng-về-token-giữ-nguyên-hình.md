---
id: TASK-90.32
title: >-
  RDS-S8. Đưa bốn theme sidebar và màu trong các file CSS riêng về token, giữ
  nguyên hình
status: Done
assignee: []
created_date: '2026-12-16T05:52:17Z'
updated_date: '2026-12-16T08:33:22Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.31
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 564000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bốn theme sidebar (paper, ink, ocean, plum) có bộ biến --sb-* riêng trong styles/modules/sidebar-theme.css. 51 file CSS riêng (khoảng 5.500 dòng, gồm module Lucian và CSS theo màn như catalog-banner, ranking-board, UserProfileView, WorkspaceListView) ghi cứng màu. Gom giá trị --sb-* vào file bộ (mỗi theme sidebar là một vùng token) và thay màu ghi cứng trong CSS bằng var() khi có token trùng đúng giá trị; chỗ không trùng được ghi lại, không đoán.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Giá trị --sb-* của 4 theme nằm trong file bộ; sidebar-theme.css chỉ còn var(); SIDEBAR_THEMES và onChangeTheme giữ nguyên
- [x] #2 Trong 51 file CSS, màu hex/rgb trùng đúng một token v2 ở cả sáng và tối được thay bằng var()
- [x] #3 Màu không trùng token được liệt kê theo file trong RDS_TOKEN_MAP.md để xử lý khi có bộ v3
- [x] #4 ui:debt đếm thêm màu ghi cứng trong .css và baseline giảm
- [x] #5 Ảnh chụp sidebar 4 theme và các màn có CSS riêng trước/sau giống nhau
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao agy (Orca antigravity, dispatch ctx_f54c62895041), worktree panelforge-agent-rds-s8, nhánh feature/rds-s8-fe từ trungkien 5635f6f1, brief _scratch/.agy-runs/tasks/rds-s8.md. Danh sách màu CSS chưa trùng token ghi ra _scratch/.agy-runs/rds-s8/css-unmatched.md, Claude dán vào RDS_TOKEN_MAP.md sau review.

2026-12-16 Claude review: agy (Orca) commits c4c4b17e, b1eb1e80, 74e92bdf, merge trungkien. 32 màu --sb-* của 4 theme sidebar thành token --studio-sb-<theme>-* trong v2.css (không có bản tối, đúng như cũ), probe.css bổ sung; SIDEBAR_THEMES/onChangeTheme không đổi. 86 literal trùng đúng trong 22 file CSS đổi sang var(); test featureCssTokens.test.ts + sidebarTokens.test.ts so với snapshot 5635f6f1. ui:debt đếm thêm .css (cờ --add-css), hex 700 -> 993 vì cộng 293 literal CSS chưa trùng; không file nào vượt baseline. Lưu ý: nhiều chỗ trùng rơi vào token --studio-legacy-* (tangerine, paper-canvas, ink-black) vì token ngữ nghĩa đổi màu ở chế độ tối; danh sách họ không còn ai dùng ghi ở RDS-S7 cần kiểm lại trước RDS-21. Còn mở: AC#3 (dán danh sách 293 literal chưa trùng vào RDS_TOKEN_MAP.md sau khi S9 ghi lại file), AC#5 (ảnh chụp).

2026-12-16: danh sách 293 màu CSS chưa trùng token (23 file) đã dán vào RDS_TOKEN_MAP.md (hub ffbe08b). Còn mở AC#5 (ảnh chụp).

2026-12-16: AC#5 (ảnh sidebar 4 theme và màn có CSS riêng) chờ ảnh mốc RDS-S5 (TASK-90.29, Codex đang làm). Đợt này đã merge trước khi có ảnh mốc; cần Kiên chốt chấp nhận featureCssTokens.test.ts, sidebarTokens.test.ts làm bằng chứng hay chụp lại từ commit trước đợt.

2026-12-16 Kiên chốt nghiệm thu giữ hình bằng test giá trị; AC#5 đạt theo featureCssTokens.test.ts và sidebarTokens.test.ts (so với snapshot 5635f6f1).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
32 màu --sb-* của 4 theme sidebar thành token --studio-sb-<theme>-* trong v2.css, SIDEBAR_THEMES/onChangeTheme giữ nguyên. 86 literal trùng đúng trong 22 file CSS đổi sang var(); 293 màu chưa trùng (23 file) ghi vào RDS_TOKEN_MAP.md. ui:debt đếm thêm .css. Giữ hình nghiệm thu bằng featureCssTokens.test.ts, sidebarTokens.test.ts (Kiên chốt 2026-12-16).
<!-- SECTION:FINAL_SUMMARY:END -->
