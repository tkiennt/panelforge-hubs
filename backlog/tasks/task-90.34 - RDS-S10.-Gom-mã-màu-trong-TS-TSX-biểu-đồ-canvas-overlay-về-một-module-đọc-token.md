---
id: TASK-90.34
title: >-
  RDS-S10. Gom mã màu trong TS/TSX (biểu đồ, canvas, overlay) về một module đọc
  token
status: Done
assignee: []
created_date: '2026-12-16T05:52:20Z'
updated_date: '2026-12-16T08:33:37Z'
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
ordinal: 566000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khoảng 703 mã hex nằm trong 101 file .ts/.tsx, nhiều nhất ở biểu đồ (Recharts và SVG), overlay và handle của bàn vẽ, bàn chữ. Các chỗ này cần giá trị màu trong JS nên không dùng class được. Gom về một module đọc giá trị token lúc chạy (getComputedStyle trên :root, cập nhật khi đổi data-theme hoặc data-kit) với tên ngữ nghĩa. Màu thuộc dữ liệu truyện (màu bóng thoại, font lettering, ảnh xuất) không thuộc bộ UI và không đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có module đọc token màu cho JS, đổi theo data-theme và data-kit, có test
- [x] #2 Mã hex UI trong biểu đồ, overlay, handle được thay bằng module này; giá trị tính ra như cũ
- [x] #3 Màu thuộc dữ liệu truyện và ảnh xuất được đánh dấu là ngoại lệ, có danh sách
- [x] #4 Ảnh chụp biểu đồ Admin, Producer và bàn vẽ trước/sau giống nhau
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Compare v2 light and dark token values, add a shared root attribute observer with focused tests, migrate exact UI matches by area, and report unmatched colours and story data exceptions.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao Codex (Orca, dispatch ctx_d30fcdac2777), worktree panelforge-agent-rds-s10, nhánh feature/rds-s10-fe từ trungkien 5635f6f1, brief _scratch/.agy-runs/tasks/rds-s10.md. Chỉ thay literal trùng đúng token ở cả sáng và tối; literal cần token mới được liệt kê để thêm sau (không sửa v2.css song song với S8).

2026-12-16 Claude review: Codex (Orca) commits e909a050..98dcd3ba, merge trungkien. Module src/shared/lib/themeColors.ts (readToken, getThemeColor/getThemeColors cho canvas, useThemeColors dùng useSyncExternalStore + một MutationObserver theo data-theme/data-kit), có test. 83 mã hex UI trùng đúng token được thay (biểu đồ 16, bàn vẽ 19, bàn chữ 2, khác 46); hex 700 -> 617 trước khi gộp, sau gộp với S8 còn 910 (đã cộng CSS). 11 file màu dữ liệu truyện chỉ thêm chú thích (balloonRender, textStyle, compositePageRenderer, lettering panels, panelDetection...). Khoảng 90 literal cần token mới đã liệt kê kèm tên đề xuất trong _scratch/.agy-runs/rds-s10-report.md (biểu đồ xanh/hồng, menu radial, ScreenplayFlowEditor, PanelFrameOverlay, chapterReviewStatus...). tsc qua, themeColors + themes 15/15, ui:debt không vượt baseline. 3 test đỏ (ArtistCanvaSidebar x1, StudioOverviewView x2) đã đỏ sẵn trên trungkien trước S10. Lưu ý: mọi màu trong module trỏ vào --studio-legacy-* (tangerine, status-mint, ai-violet, landing-*), nên RDS-21 không được gỡ các họ này trước khi đổi sang token ngữ nghĩa. Còn mở AC#4 (ảnh chụp).

2026-12-16: AC#4 (ảnh biểu đồ Admin, Producer, bàn vẽ) chờ ảnh mốc RDS-S5 (TASK-90.29, Codex đang làm). Đợt này đã merge trước khi có ảnh mốc; cần Kiên chốt cách nghiệm thu như TASK-90.31.

2026-12-16 Kiên chốt nghiệm thu giữ hình bằng test giá trị; AC#4 đạt theo test themeColors (giá trị đọc ra bằng mã hex cũ ở sáng và tối).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Module src/shared/lib/themeColors.ts đọc token màu cho JS, đổi theo data-theme/data-kit, có test. 83 mã hex UI trùng đúng được thay (biểu đồ, bàn vẽ, bàn chữ). 11 file màu dữ liệu truyện đánh dấu ngoại lệ. Khoảng 90 literal cần token mới liệt kê trong _scratch/.agy-runs/rds-s10-report.md. Giữ hình nghiệm thu bằng test giá trị (Kiên chốt 2026-12-16). Mọi màu trong module trỏ --studio-legacy-*, RDS-21 không được gỡ các họ này trước.
<!-- SECTION:FINAL_SUMMARY:END -->
