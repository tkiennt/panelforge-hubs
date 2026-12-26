---
id: TASK-99.5
title: P40-P2-7. [QA] E2E đi qua giao diện từ đăng ký tới Bàn viết
status: Done
assignee: []
created_date: '2026-12-26T07:47:36Z'
updated_date: '2026-12-26T07:48:08Z'
labels:
  - plan-40
  - fe
  - e2e
dependencies: []
parent_task_id: TASK-99
priority: high
type: task
ordinal: 634000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 40 P2-7: spec 13 tạo không gian riêng bằng API với Writer của Studio nên không phủ lỗi "Writer mới đăng ký không có lối viết". Cho E2E đi qua giao diện: đăng ký, /start, Viết truyện ngay, /writer, tạo Series đầu tiên; thêm ca Độc giả vào Bàn viết từ thanh đầu trang, và ca trình soạn ở không gian riêng không có Gửi duyệt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Spec 13 dùng tài khoản mới đăng ký qua giao diện thay cho personalWorkspace() bằng API
- [x] #2 Ca Độc giả chọn Đọc truyện rồi bấm Bàn viết vào /writer
- [x] #3 Ca trình soạn ở không gian riêng không hiện Gửi duyệt
- [x] #4 Chạy các spec vừa sửa trên API thử :5045 (E2E_DATABASE)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien: 162da84a (test(writer)), gộp ở 3082bab9, chưa push.

- e2e/fixtures/col.ts: signUp() điền form /register và bước PIN; createFirstSeries() tạo Series đầu tiên trên /writer; sql() chuyển từ spec 13 sang, đọc SQL qua stdin (argv Windows làm hỏng chữ có dấu).
- Local không có SMTP (không có platform_email_settings, EmailService luôn bật SSL), nên test chỉ trả lời POST /auth/register: ghi user chưa xác thực với PIN biết trước, mượn password hash của writer seed. PIN gửi tới /auth/verify-email thật.
- Spec 13 test 0: tài khoản mới, /start, Viết truyện ngay, /writer, tạo Series. Các bước sau giữ nguyên.
- Spec 15 mới (thêm vào danh sách bỏ qua trên CI): Đọc truyện, Bàn viết, /writer; trình soạn ở không gian riêng không có Gửi duyệt.

Chạy trên API :5045 (database panelforge_e2ecol, bản build hiện có của BE) và FE worktree :5174:
- Spec 15: 2/2 qua.
- Spec 13 cả file: 2 qua, đỏ ở 2-3. Lỗi giao diện có sẵn: dòng trong CollaborationInboxPanel dùng flex-1 (basis 0), nên ở cột hẹp của Tổng quan Producer chữ dồn mỗi ký tự một dòng và nút Chấp nhận rơi khỏi màn hình (WST-7).
- Vá tạm lớp đó (không commit): qua 0, 1, 2-3, 3b, 4, 5, 6, tức mọi bước Writer. 7a đỏ vì Kho kịch bản đã đổi: dòng Chờ Bible hiện chữ "Chờ Editor khoá Canon", không còn nút Bắt đầu sản xuất bị khoá. Assertion của 7a/7b đã cũ, không do task này.
- Chạy riêng 0, 1, 8a, 8b, 9: 5/5 qua.

Việc tiếp: sửa lớp flex của dòng đề nghị hợp tác; cập nhật 7a/7b theo Kho kịch bản mới.
<!-- SECTION:FINAL_SUMMARY:END -->
