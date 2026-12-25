---
id: TASK-90.3
title: RDS-02. Sửa DESIGN_RULES khớp bản sắc đã chốt
status: Done
assignee: []
created_date: '2026-12-14T07:11:58Z'
updated_date: '2026-12-25T08:24:49Z'
labels:
  - v3
  - RDS
  - docs
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-90
priority: high
type: docs
ordinal: 527000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
DESIGN_RULES còn câu của bản sắc cũ nằm cạnh quyết định mới: §1.1 nói nền giấy #FAF9F5, §1.2 nói nền trắng; AGENTS §3.8 và §7.2 vẫn bắt nền giấy, thẻ trắng có viền. Agent đọc đoạn nào thì làm theo đoạn đó, nên giao diện dễ lệch lại. Sửa thẳng file hiện có, không lập bản V3 riêng. Bản sắc đã chốt nằm ở plan 33 §2B.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 DESIGN_RULES không còn câu nào trái với plan 33 §2B về nền, khung thẻ, bóng, nút và font
- [x] #2 Giá trị token ghi trong DESIGN_RULES khớp v3.css (Studio) và v2.css (độc giả), cả sáng và tối
- [x] #3 Bảng ghi đè quy tắc chống slop ở §10 khớp bản sắc đã chốt
- [x] #4 AGENTS.md §3.8 và §7.2 nói cùng nội dung với DESIGN_RULES
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: Kiên bỏ tạm giữ. Đã rà xong chỗ mâu thuẫn, chưa sửa file nào: chế độ auto chặn lệnh sửa DESIGN_RULES cùng các file luật cho agent, đang chờ Kiên cho phép.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
DESIGN_RULES khớp plan 33 §2B: nền trắng, không khung thẻ, không bóng, nút cam phẳng, Inter. Giá trị màu đã so với v3.css và v2.css, cả sáng và tối. AGENTS §3.8 và §7.2, AI_READING_AND_EDITING_GUIDE, CODEBASE_MAP và frontend-expert.md nói cùng nội dung. PRODUCT.md của FE sửa trên nhánh feature/rds-07, chờ gộp.
<!-- SECTION:FINAL_SUMMARY:END -->
