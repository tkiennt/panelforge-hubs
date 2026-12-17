---
id: TASK-93
title: '[V3] MIG-P0. Luồng chung từ tạo Series tới Gate 1, kịch bản có liên kết'
status: To Do
assignee: []
created_date: '2026-12-16T08:06:48Z'
labels:
  - v3
  - MIG
  - P0
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
priority: high
type: feature
ordinal: 568000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
V3 chưa chạy được luồng nào từ đầu tới cuối: Writer chưa tạo được chương, chưa có arc hay tuyến truyện, kịch bản chưa nối dây tới Bible và tuyến theo khung như mock, góp ý chưa gắn phiên bản, chưa có Kho kịch bản. Kiên chốt P0 (MIG-Q5, 2026-12-16): Producer tạo Series, thêm Writer; Writer tự dựng arc, chương, tuyến truyện, Series Bible và kịch bản có liên kết; gửi duyệt, góp ý, Kho, Gate 1. Refactor BE, FE ở chỗ luồng đi qua làm cùng đợt (plan 34 §5). Ở P0 chỉ Writer ghi lớp cốt truyện; quyền sửa của Editor, Producer làm ở P1 (STY-05). Thứ tự đợt P0-1 → P0-7 ở plan 34 §4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi task con của MIG-P0 và TASK-89.2 (phần P0), TASK-89.3 ở trạng thái Done
- [ ] #2 E2E P0 (plan 34 §4) chạy xanh
- [ ] #3 Không commit refactor nào đổi route API, data-testid hay hành vi
- [ ] #4 Plan 34 §11 cập nhật trạng thái từng đợt
<!-- AC:END -->
