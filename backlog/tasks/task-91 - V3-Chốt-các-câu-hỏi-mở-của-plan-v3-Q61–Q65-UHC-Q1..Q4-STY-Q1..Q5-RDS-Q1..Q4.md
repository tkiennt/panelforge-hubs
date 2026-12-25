---
id: TASK-91
title: >-
  [V3] Chốt các câu hỏi mở của plan v3 (Q61–Q65, UHC-Q1..Q4, STY-Q1..Q5,
  RDS-Q1..Q4)
status: To Do
assignee: []
created_date: '2026-12-14T07:07:34Z'
updated_date: '2026-12-25T07:45:17Z'
labels:
  - v3
  - decision
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/30_V3_MASTER_PLAN.md
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
priority: high
type: docs
ordinal: 503000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan v3 đổi một số luật đã chốt ở spec V2.6 (Writer độc quyền sửa, Producer chỉ đọc Bible, kiểm nhất quán chỉ đối chiếu Bible) và còn nhiều lựa chọn chưa chốt về ngưỡng, quyền và phạm vi. Các task code phụ thuộc vào những quyết định này. Quyết định ghi vào Nhật ký quyết định của Master Spec V3 (docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md §2); spec V2.6 giữ nguyên làm mốc so sánh.

Đã chốt:
- 2026-12-14: Q66 và RDS-Q5 (Kiên vẽ bản sắc trên Figma, token nối vào code qua Tokens Studio và Style Dictionary), RDS-Q6 (Menu, Popover, Tooltip, Select bọc thư viện headless).
- 2026-12-15: Q61 (lớp cốt truyện tách riêng, Writer sở hữu, Editor và Producer sửa có ghi revision), STY-Q2 (chỉ Writer đổi trạng thái tuyến, đóng và mở lại arc), STY-Q3 (StoryFact sửa được sau Gate 1).
- 2026-12-16: Q63 một phần (gỡ thành viên tự trả ô dở, UHC-P3, spec V3 §12.1); RDS-Q4 (giữ 4 cấp điều hướng, UIP-1, spec V3 §13); Q64 phần thứ tự (theo plan 34 §2, P0 → P1 → P2 → P3).

Còn chờ: Q62, Q63 (tự giao bước sau, run AI Interrupted), Q64 phần mốc thời gian, Q65, UHC-Q1..Q4, STY-Q1, STY-Q4, STY-Q5, RDS-Q1..Q3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi câu hỏi có câu trả lời của Kiên ghi trong plan tương ứng, kèm ngày
- [ ] #2 Q61–Q63 được thêm vào Nhật ký quyết định của Master Spec V3 §2 (không sửa spec V2.6)
- [ ] #3 Thứ tự và mốc thời gian v3 (Q64) ghi ở plan 30 §6 và plan 34 §2
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, Kiên chốt: bỏ Figma. Q66 đổi thành lấy giao diện đã chốt trên code; RDS-Q5 bỏ (plan 33 §2A.5, §2B).
<!-- SECTION:NOTES:END -->
