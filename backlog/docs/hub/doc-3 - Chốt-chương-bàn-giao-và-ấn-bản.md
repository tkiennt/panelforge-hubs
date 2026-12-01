---
id: doc-3
title: Chốt chương, bàn giao và ấn bản
type: specification
created_date: '2026-11-29T14:42:37Z'
tags:
  - hub
  - release
  - producer
  - publisher
---
> Bản rút gọn từ hub commit `43ed10f` (2026-11-29). Nguồn: Master Spec Module 5, §5.2, BR-32/34, quyết định D1/D3/D4/D5; `note/plans/06_RELEASE_PLAN.md`. Nếu khác hub thì theo hub.

## Vòng đời chương
- `PreProduction → InProduction → ChapterApproved`. `ChapterApproved` chính là trạng thái khoá chương, không có `Locked` riêng.
- Bàn giao là sự kiện `ChapterHandedOff` (`handed_off_at`, `handed_off_by`), không đổi trạng thái chương.
- Chỉ Producer mở lại chương về `InProduction`, kèm lý do và audit. Ấn bản chưa phát hành về `Draft`. Ấn bản đã phát hành vẫn dùng snapshot cũ.
- Kịch bản `Frozen` là vĩnh viễn, không mở lại hoặc khoá lại (Q32).

## Điều kiện chốt chương (Gate 3, `ChapterLockGate`)
1. Có ít nhất 1 trang.
2. Mọi trang đã `Approved` ở Gate 2.
3. Không còn phiếu sửa chưa đóng.
4. Không còn lỗi nhất quán mức chặn, hoặc `ImpactFlags` chưa giải quyết do Producer mở lại ô tranh đã duyệt.

Thiếu điều kiện thì backend trả 409 kèm danh sách trang còn vướng. Đạt thì chương sang `ChapterApproved` và ấn bản ngôn ngữ gốc sang `Approved`.

## Bàn giao và phát hành
1. Producer chốt chương.
2. Producer bàn giao cho Publisher, ghi `ChapterHandedOff`.
3. Publisher đặt Free hoặc Trả phí. Trả phí: `price_vnd > 0` và `free_preview_pages < total_pages`. Free: `price_vnd = 0`. Chưa cấu hình thì không được phát hành (D4).
4. Publisher phát hành ngay hoặc hẹn giờ theo từng ấn bản: `Approved → Published`.
5. Ấn bản `Published` hiện trên catalog Web và Mobile.

- Publisher không được trả về hoặc từ chối bàn giao, sửa nội dung, nghiệm thu hay mở lại chương. Thao tác nội dung trái quyền trả 403 (BR-32).
- Toàn hệ thống chỉ có một tài khoản Publisher (Q12).

### Khi Kiên chạy TASK-2.4
Cần có bước **cấu hình Free/Trả phí** trước khi Publisher phát hành. Các bước ghi trong TASK-2.4 hiện chưa có bước này.

## Ấn bản dịch
- `Draft → InReview → Reviewed → Approved → Published`.
- Chỉ nộp bản dịch khi chương đã `ChapterApproved`, đủ chữ của ngôn ngữ đó và không còn cảnh báo BR-20 mức chặn.
- Editor duyệt sang `Reviewed` (Producer dự phòng, D5). Người duyệt phải khác người nhập bản dịch. Producer cho phép phát hành sang `Approved`, sinh `EditionSnapshot`.
- Bị trả về hoặc Producer mở lại ấn bản thì về `Draft`. Sửa bản dịch không cần mở lại chương.
- Chữ dịch nhập trong hệ thống ở công đoạn Lettering, không tải ảnh dịch từ ngoài (Q28).

## Link xem trước
Spec: hạn **tối đa 72 giờ**, gắn email người nhận, chọn ấn bản ngôn ngữ và có watermark.

**Cần Kiên chốt:** brief `.agy-briefs/prod-05-postproduction.md` (TASK-8.5) ghi nút "Tạo link xem trước (7 ngày)", khác giới hạn 72 giờ trong spec. Kiểm tra giới hạn ở backend trước khi đổi giao diện.
