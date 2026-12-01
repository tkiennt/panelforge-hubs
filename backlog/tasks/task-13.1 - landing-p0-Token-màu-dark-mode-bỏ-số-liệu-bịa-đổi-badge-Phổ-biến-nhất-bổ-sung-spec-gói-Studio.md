---
id: TASK-13.1
title: >-
  landing-p0: Token màu + dark mode, bỏ số liệu bịa, đổi badge Phổ biến nhất, bổ
  sung spec gói Studio
status: In Progress
assignee: []
created_date: '2026-11-30T17:57:00Z'
updated_date: '2026-11-30T18:11:27Z'
labels:
  - fe
  - landing
  - hallmark
  - docs
dependencies: []
parent_task_id: TASK-13
priority: high
type: task
ordinal: 84000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan §4 P0.1–P0.4. Token landing (paper #FAF9F5, ink, line, accent #F97316/#EA580C, surface) + khối [data-theme="dark"]; xoá rating/views/views7d khỏi LANDING_MOCK_SERIES (landingSeries.ts:172-237); "Phổ biến nhất" → "Đề xuất" (StudioPricingSection.tsx:219, locales vi/en); bổ sung gói Studio + chia sẻ doanh thu vào Master Spec V2.6, sửa BR-32(4), ghi Nhật ký quyết định (cần user chốt nội dung chia doanh thu).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 sloplint gate 48 = 0 trong src/roles/guest/landing/**
- [x] #2 Landing đổi màu đúng khi data-theme="dark"
- [x] #3 Truyện source mock không hiện rating/lượt đọc; LandingReaderSections.test.tsx cập nhật
- [x] #4 Badge gói nổi bật không còn tuyên bố độ phổ biến, đủ vi/en
- [ ] #5 Master Spec có mục gói Studio và BR-32 mới về chia doanh thu
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-01 FE commit 9c32d72c (trungkien): landing dùng token studio-* (dark qua data-theme), bỏ rating/lượt đọc truyện mẫu, badge → Đề xuất/Recommended. sloplint landing 0 FAIL. Còn lại AC#5: sửa Master Spec (gói Studio + chia doanh thu BR-32) — chờ user chốt nội dung chia doanh thu.
<!-- SECTION:NOTES:END -->
