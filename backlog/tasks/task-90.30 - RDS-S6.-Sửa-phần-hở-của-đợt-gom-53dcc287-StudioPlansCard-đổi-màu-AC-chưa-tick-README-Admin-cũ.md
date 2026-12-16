---
id: TASK-90.30
title: >-
  RDS-S6. Sửa phần hở của đợt gom 53dcc287: StudioPlansCard đổi màu, AC chưa
  tick, README Admin cũ
status: Done
assignee: []
created_date: '2026-12-16T05:51:24Z'
updated_date: '2026-12-16T08:43:56Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies: []
parent_task_id: TASK-90
priority: high
type: bug
ordinal: 562000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiểm tra ngày 2026-12-16 trên trungkien 53dcc287: commit gộp 5 task đợt gom nhưng làm đổi hình Admin, trái mục tiêu giữ nguyên hình. Nền thẻ --color-admin-card #ffffff được thay bằng --studio-paper-card #fcfbf8, chữ phụ --color-admin-muted #7c6f66 thay bằng --studio-ink-subtle; Badge tone accent đổi thành brand. Test StudioPlansCard 'splits open Studio and top-up plans' hỏng vì AdminCard thành Card (không còn section). 8 test Admin khác (ResourcesView, EmailSettingsView, PaymentSettings) hỏng từ trước commit này. Task 90.25, 90.6, 90.27, 90.28, 87.7 đã Done nhưng chưa tick AC nào.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Vùng token Admin trong themes/v2.css (ví dụ .pf-admin) gán --studio-* đúng bằng giá trị --color-admin-* cũ ở sáng và tối
- [x] #2 Badge, Card, ResourceMeters trong màn Admin cho ra đúng hình như b2a0fc5b; ảnh chụp trước/sau giống nhau ở sáng và tối, 1440px
- [x] #3 Test StudioPlansCard xanh mà không sửa ý nghĩa test; 8 test Admin hỏng từ trước được ghi lại hoặc sửa riêng
- [x] #4 src/roles/admin/README.md và shared/ui README cập nhật theo code mới
- [x] #5 AC của 90.25, 90.6, 90.27, 90.28, 87.7 được đối chiếu với code, tick mục đạt; mục chưa đạt ghi vào task này
- [x] #6 Mỗi task một commit, đi qua Orchestrator trước khi vào trungkien
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao Codex (effort high), worktree panelforge-agent-rds-s6, nhánh feature/rds-s6-fe, brief _scratch/.agy-runs/tasks/rds-s6.md. Claude review diff trước khi merge vào trungkien.

2026-12-16 Claude review: Codex (Orca) commit 4cb4f165, merge trungkien 631d9a50. Vùng .pf-admin trong v2.css gán 14 token --studio-* bằng giá trị --color-admin-* hiệu lực ở b2a0fc5b (sáng và tối). Card as='section' cho StudioPlansCard (test không đổi). SummaryBand thêm layout='anchor', BulletBar thêm trackClassName. tsc qua, 13/13 test themes + StudioPlansCard. 8 test Admin hỏng từ trước: ResourcesView x6, EmailSettingsView x1 (số lỗi 24h hiện 2 chỗ), PaymentSettings x1 (thiếu Router cho useSearchParams). Lưu ý RDS-21: v2.css giờ có luật ghi đè component theo tên class dưới .pf-admin để giữ hình cũ, là lớp tạm. Còn mở: AC#2 (ảnh chụp), AC#5 (tick AC của 90.25, 90.6, 90.27, 90.28, 87.7).

2026-12-16: AC#5 đã đối chiếu một phần: TASK-90.27 tick #1–#4 theo code (CI, quality, --update chỉ hạ). Còn 90.25, 90.6, 90.28, 87.7 chưa đối chiếu. AC#2 (ảnh Admin trước/sau) chờ ảnh mốc RDS-S5 và quyết định của Kiên như TASK-90.31.

2026-12-16 Kiên chốt nghiệm thu giữ hình bằng test giá trị; AC#2 đạt theo test themes (14 token .pf-admin bằng giá trị --color-admin-* ở b2a0fc5b, sáng và tối). Còn mở AC#5.

2026-12-16: AC#5 xong: đã đối chiếu và tick AC của 90.25, 90.6, 90.27 (#1–#4), 90.28, 87.7. Mục chưa đạt: 90.27 #5 chưa đối chiếu commit gốc. Phát hiện mới: contrast.test đỏ 18 test ở bộ probe.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Vùng .pf-admin trong v2.css giữ đúng màu Admin cũ ở sáng và tối; StudioPlansCard xanh lại (Card as='section'); README Admin và shared/ui cập nhật. AC của 90.25, 90.6, 90.27, 90.28, 87.7 đã đối chiếu với code và tick. Giữ hình nghiệm thu bằng test giá trị (Kiên chốt 2026-12-16). Còn tồn: 3 test Admin đỏ có sẵn; contrast.test đỏ ở bộ probe.
<!-- SECTION:FINAL_SUMMARY:END -->
