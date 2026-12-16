---
id: TASK-90.35
title: RDS-S11. Bộ UI dò lỗi và số đo mức sẵn sàng đổi bộ UI
status: In Progress
assignee: []
created_date: '2026-12-16T05:52:22Z'
updated_date: '2026-12-16T08:30:34Z'
labels:
  - v3
  - RDS
  - fe
  - qa
  - sync
milestone: m-1
dependencies:
  - TASK-90.25
  - TASK-90.29
parent_task_id: TASK-90
priority: high
type: task
ordinal: 567000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cần một cách đo khách quan còn bao nhiêu phần giao diện chưa đổi theo bộ UI. Thêm một bộ dò lỗi chỉ ở dev (ví dụ data-kit='probe') gán mọi token --studio-* một màu dễ thấy; chụp các màn bằng Playwright, phần nào vẫn giữ màu cũ là phần chưa đồng bộ. Kèm số đo từ ui:debt: tỉ lệ chỗ tô màu đi qua token so với ghi cứng. Làm sớm để mỗi task gom sau thấy tiến độ, và là phép thử thật cho RDS-22a.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có bộ probe trong styles/themes, chỉ bật ở dev, qua được test hợp đồng
- [ ] #2 Script chụp các màn đại diện ở v2 và probe, xuất ảnh cạnh nhau
- [x] #3 ui:debt --readiness in tỉ lệ token/ghi cứng theo vai và theo thư mục
- [x] #4 Kết quả đo đầu tiên ghi vào plan 33 làm mốc
- [x] #5 Không đổi hình bộ v2
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao agy, worktree panelforge-agent-rds-s11, nhánh feature/rds-s11-fe, brief _scratch/.agy-runs/tasks/rds-s11.md. Phụ thuộc RDS-S5 (gallery, ảnh mốc) chưa làm: script chụp dùng route đại diện thay gallery. AC#4 (ghi mốc vào plan 33) Claude làm sau khi review.

2026-12-16 Claude review: agy commit 533099cf, merge vào trungkien 0150f54f. probe.css (magenta nền, cyan chữ), UI_KITS thêm 'probe' (công tắc vẫn chỉ bật ở dev), ui:debt --readiness, scripts/kit-probe-shots.mjs (npm run ui:probe). tsc qua, vitest src/styles/themes 6/6, ui:debt không vượt baseline. Mốc đo ghi vào plan 33 (hub 793dfc4): TOTAL 8531 token / 8215 ghi cứng = 50.9%. AC#2 chưa tick: script đã viết nhưng chưa chạy thật (cần dev server, màn đăng nhập cần storageState). Readiness chưa đếm .css, RDS-S8 bổ sung.

2026-12-16 đo lại ui:debt --readiness trên trungkien 6d1a26a7 (nay đếm cả src/styles): 9314 token / 8345 ghi cứng = 52,7% (mốc trước 50,9%, chưa tính styles nên chỉ so tương đối). Thấp nhất: shared/ui 26,6%, shared/utils 31,6%, shared/modals 40,0%, roles/editor 40,6%, roles/artist 43,1%. AC#2 (ảnh v2 và probe cạnh nhau) chưa nghiệm thu; sẽ dùng gallery của RDS-S5 khi merge.
<!-- SECTION:NOTES:END -->
