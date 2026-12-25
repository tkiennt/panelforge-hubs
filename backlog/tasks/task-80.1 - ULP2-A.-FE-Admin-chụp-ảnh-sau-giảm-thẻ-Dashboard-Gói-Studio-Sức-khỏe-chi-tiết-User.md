---
id: TASK-80.1
title: >-
  ULP2-A. [FE] Admin: chụp ảnh sau, giảm thẻ Dashboard, Gói Studio, Sức khỏe,
  chi tiết User
status: Done
assignee:
  - lane-admin
created_date: '2026-12-10T18:53:51Z'
updated_date: '2026-12-25T07:27:53Z'
labels:
  - ui-loop
  - admin
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 489000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: giảm thẻ 4 màn (`c02e8cbd`) và phân trang 5 danh sách (`186d898b`). Worktree đã xoá.

Còn lại:
- Chụp ảnh "sau". Ảnh "trước" có sẵn ở `admin-ui-shots/`.
- Giảm thẻ ở Dashboard ("Cần xử lý"), Gói Studio (đổi sang bảng), Sức khỏe (danh sách dòng) và chi tiết User.
- Test `AppShell` "menu Admin cho ADMINISTRATOR" fail từ `d48768d6`, cần kiểm lại.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 lane-admin: giảm thẻ 4 màn (Dashboard 'Cần xử lý', Gói Studio thành bảng, Sức khỏe thành dòng, band cho chi tiết User), commit `8e98a4e8` trên `feature/ui-admin-fe`, CHƯA merge. typecheck 0 lỗi, i18n OK, 21/21 test. Test AppShell 'menu Admin' fail do test còn nhãn cũ 'Tổng quan' (nằm trong src/app, ngoài phạm vi làn). Chưa chụp ảnh sau: đang chờ cách đăng nhập Admin.

2026-12-11: Orchestrator đã audit đạt. Đã merge `8e98a4e8` vào trungkien, commit merge `24689118`. **Ảnh chụp sau (1440/375) CÒN THIẾU**, đang chờ Kiên chọn cách đăng nhập Admin. FE của làn chạy ở 127.0.0.1:5173 (worktree `panelforge-agent-ui-admin`, proxy `/api` qua `.vite/ui-admin.config.mts`). Đang giao agy/Codex 4 brief `.agy-briefs/ui-admin-4a..4d.md` để chuyển chữ viết cứng của 7 file Admin sang i18n.

2026-12-11: Đã chụp ảnh sau ở 1440 và 375 px cho Dashboard, Gói Studio, Sức khỏe và Chi tiết User (admin-ui-shots/*-after-*). Khi chụp phát hiện 2 lỗi, đã sửa trên feature/ui-admin-fe, chưa merge: (1) hai bảng Gói Studio lệch cột nhau, sửa bằng table-fixed và độ rộng cột cố định; (2) header Chi tiết User tràn ngang ở 375 px, sửa bằng flex-wrap. Brief agy/Codex 4a–4d (chuyển chuỗi sang i18n) vẫn đang chạy.

2026-12-11 (đợt 2, đã merge): Kiên yêu cầu khôi phục lưới thẻ giá Gói Studio, đã khôi phục (`43e60835`). Header Chi tiết User cho xuống dòng ở 375 px. Gộp 4 brief chuyển chuỗi sang i18n: agy làm 4a `842c369d` và 4c `82e98a39`, Codex làm 4b `28e48b37` và 4d `46fedfca`. Đã merge vào trungkien, commit merge `33be2a40`. Kết quả: tsc 0 lỗi, i18n:check OK, không có key trùng. Ảnh sau đã đủ trong admin-ui-shots/: ảnh Gói Studio 1440 là bản thẻ, bản bảng bị bỏ lưu với tên plans-table-rejected-*. Còn thiếu ảnh plans-after-375 cho bản thẻ.

SAU DEPLOY (việc nhỏ, để phiên sau):
1. BE `AdminRefundWalletCommand` (Hoàn vào Ví): ở Chi tiết User nút này cộng tiền tự do, không gắn đơn và không có trần. Mã đơn tham chiếu không được kiểm tra (đơn có tồn tại không, có thuộc đúng user không, số tiền có vượt đơn không, đã hoàn chưa). Khi hoàn từ ngoại lệ, BE không kiểm tra exception.UserId và AmountVnd. Không có idempotency. DbUpdateConcurrencyException không được bắt, có thể trả 500 thay vì 409. ReferenceOrderCode đang lưu nhờ vào cột bankAccountNo.
2. Test fail có từ trước: ResourcesView (6) và PaymentSettings (1). Trên code gốc `7dfd62ab` fail 8.
3. Lỗi prettier có từ trước ở EmailLogsView, EmailTemplatesCard, ResourcePolicyPanel và UploadLimitsPanel.
4. Test `src/app/AppShell.test.tsx` có nhãn nav cũ: 'Tổng quan' (nay là 'Bảng điều khiển') và breadcrumb của WRITER, ARTIST, LETTERER.
5. Chụp ảnh plans-after-375 cho bản thẻ.

SAU DEPLOY (bổ sung theo audit của Orchestrator): 6. `AdminStorageUsageView` dòng 86 gọi `toLocaleString('vi-VN')` với ngày viết cứng (có từ trước, nay chỉ được truyền vào tham số i18n). Cần định dạng ngày theo ngôn ngữ đang chọn qua `Intl`. Phần rủi ro BE của nút Hoàn vào Ví đã chuyển sang task BE riêng do Orchestrator mở.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn Admin giảm thẻ, phân trang và chuyển chữ sang i18n, merge FE 33be2a40 (2026-12-11). Phần rủi ro của nút Hoàn vào Ví đã tách thành task BE riêng. Ngày viết cứng 'vi-VN' chuyển sang TASK-83. Đóng khi rà plan 2026-12-25.
<!-- SECTION:FINAL_SUMMARY:END -->
