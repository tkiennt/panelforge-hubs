---
id: TASK-87.5
title: F5. Quyết định bật hay gỡ job nháp ảnh AI đang không chạy
status: To Do
assignee: []
created_date: '2026-12-14T07:08:27Z'
updated_date: '2026-12-25T07:28:46Z'
labels:
  - v3
  - v3-fix
  - ai
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/30_V3_MASTER_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-87
priority: medium
type: bug
ordinal: 508000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
AiImageDraftWorker có code (xử lý nháp ảnh AI, dọn file, nháp chờ quá 30 ngày chuyển sang đã bỏ) nhưng không được đăng ký trong Program.cs, nên không chạy. Cần xác định đây là cố ý hay sót. Lưu ý: phần tự bỏ nháp sau 30 ngày là tự đổi dữ liệu, cần đối chiếu nguyên tắc V3-D2 và Q63.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi lý do job không được đăng ký (tra lịch sử git)
- [ ] #2 Job giữ nguyên, không đăng ký, đánh dấu deprecated cùng nhánh DraftPerStep theo spec V3 §6.3; ghi chú trong plan 30 §4 dòng F5
- [ ] #3 Phần tự bỏ nháp sau 30 ngày được xét lại theo Q63 khi làm chế độ AI
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: spec V3 §6.3 (X12, X12a) ẩn DraftPerStep, chế độ AI làm sau, các nhánh liên quan đánh dấu deprecated chưa xoá. Job nháp ảnh AI phục vụ mức này nên không bật ở V3. Sửa AC #2, #3 theo quyết định đó thay cho lựa chọn bật hoặc gỡ.

2026-12-25 (rà plan): lịch sử git của dòng đăng ký job: thêm ở d18637f7 (2026-12-04), gỡ ở fbc03f23 (2026-12-09), đăng ký lại ở 4008cff4 (2026-12-18) khi làm AI vẽ theo công đoạn cho Artist (merge f4a1977f). Hiện job ĐANG chạy trên trungkien, trái tiêu chí 2 và spec V3 §6.3 (X12: ẩn DraftPerStep). Cần Kiên chốt: giữ AI vẽ theo công đoạn (sửa spec) hay tắt job.
<!-- SECTION:NOTES:END -->
