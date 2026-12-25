---
id: TASK-2.4
title: '[Producer] B4. Kiểm tra đầu-cuối luồng duyệt và bàn giao chương'
status: To Do
assignee: []
created_date: '2026-11-29T06:47:31Z'
updated_date: '2026-12-25T07:34:03Z'
labels:
  - producer
  - publisher
  - chapter-handoff
  - e2e
dependencies:
  - TASK-2.1
  - TASK-2.2
  - TASK-2.3
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-2
priority: high
ordinal: 12000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chạy BE + FE local và đi trọn luồng từ duyệt trang tới khi Reader đọc được chương, báo cáo từng bước đạt/lỗi. Luồng theo các quyết định mới (cập nhật 2026-12-07 sau rà soát; bản cũ trước Q41/Q42/Q44/BC-10):
1. Mọi trang qua cổng Final (Q41).
2. Editor bấm "Xác nhận duyệt chương" (Q42).
3. Producer Chốt chương rồi Duyệt chương.
4. Bàn giao theo từng ấn bản: bản gốc và ít nhất một bản dịch, qua `editions/{lang}/hand-over` (BC-10).
5. Publisher (vai thành viên Studio, Q44) thấy ấn bản và phát hành.
6. Reader thấy chương ở cổng đọc công khai.
Tuỳ chọn: thử trả về (`editions/{lang}/send-back`) từ Publisher. TASK-5.2 và TASK-9.3 dồn phần kiểm tra trên trình duyệt sang task này.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có báo cáo từng bước đạt/lỗi trong .agy-out/producer-artist.md
- [ ] #2 Nếu không chạy được môi trường thì ghi rõ chưa kiểm tra tay
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chưa làm: báo cáo agy không có kết quả chạy tay luồng duyệt → bàn giao → Publisher phát hành.

29/11: Kiên tự chạy tay luồng này, không giao agy. Chờ kết quả từng bước đạt/lỗi để ghi vào .agy-out/producer-artist.md rồi mới đóng task.

2026-12-25 (rà plan): gộp thêm REL-10 (danh sách kiểm tay của plan 06). Kiên tự chạy.
<!-- SECTION:NOTES:END -->
