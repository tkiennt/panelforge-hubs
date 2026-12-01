---
id: doc-2
title: Duyệt trang, phiếu sửa và cờ bóng thoại
type: specification
created_date: '2026-11-29T14:42:37Z'
tags:
  - hub
  - review
  - lettering
---
> Bản rút gọn từ hub commit `43ed10f` (2026-11-29). Nguồn: Master Spec Module 3, §5.2, BR-06/11/19/20/27/31/36/39/40; `note/plans/05_REVIEW_PLAN.md`; `note/plans/04_ARTWORK_PLAN.md` (ART-06). Nếu khác hub thì theo hub.

## Điều kiện vào duyệt (BR-19)
- Nộp Pencil xong mới mở Ink và Lettering.
- Ink và Lettering cùng xong mới mở Gate 2. Lettering chỉ cần đủ chữ ở ngôn ngữ gốc.

## Duyệt
- Người duyệt phải khác người được giao và người nộp, sai thì 403 (BR-06).
- Lệnh duyệt phải gửi mã phiên bản đang xem: thiếu thì 400, lệch bản nộp mới nhất thì 409 (BR-36.1).
- Trạng thái `Approved` của trang là giá trị suy ra: mọi Panel đã xong và không còn phiếu chưa đóng (D6).
- Nút Duyệt phải khoá sẵn kèm lý do ngắn khi còn một trong các điều kiện sau (BR-36.5, BR-39.5):
  - đang chờ nhánh song song (ghi tên bước đang chờ);
  - còn cờ Balloon Fit;
  - còn phiếu `Open`;
  - vi phạm luật 4 mắt.
- Nút phải khoá khi đang gửi, lệnh backend xử lý idempotent (BR-36.6).

## Trả sửa (BR-39)
- Mỗi mục là `{ panelId, layer: Artwork | Lettering, comment, region? }`. Ba trường đầu bắt buộc, rỗng thì 400.
- Mỗi Panel được chọn có một phiếu riêng. Các phiếu từ cùng một vùng khoanh chung `group_id`.
- Vùng khoanh chỉ để hiển thị, không dùng để suy ra Panel. Đã bỏ ngưỡng giao thoa 15% (Q35 thay D8).
- Chỉ Panel bị chọn phải sửa, Panel khác giữ `Approved`.
- Lỗi Chữ về ô Letter của trang. Lỗi Tranh về Artist phụ trách Panel.
- Từ vòng trả sửa thứ 3, gửi cảnh báo cho Producer nhưng không chặn (BR-40).

## Vòng đời phiếu
- `Open → Resolved` khi nộp lại. `Resolved → Verified` khi đã sửa đúng. Chưa đạt thì `Resolved → Open`.
- Phản đối phiếu: phiếu vẫn `Open`. Chỉ Editor tạo phiếu hoặc Producer của Series, và phải khác người chịu trách nhiệm, được đóng ở `Rejected` kèm lý do; sai người thì 403. Phiếu `Rejected` không chặn duyệt.
- Xác nhận phiếu và duyệt trang là hai bước trong luồng Module 3: `Approve Page` chỉ mở khi mọi phiếu đã `Verified`.
- Lưu ý: Module 3 yêu cầu 100% `Verified`. BR-39.4 và REV-02 ghi lệnh duyệt tự chuyển `Resolved → Verified`, chỉ chặn khi còn `Open`. Kiểm tra code và hỏi Kiên trước khi đổi hành vi này.

## Cờ kiểm tra lại bóng thoại (ART-06, REV-03, BR-27)
Theo plan hub (chưa đối chiếu lại với code):
- Cờ nằm trên Panel: `panels.balloon_check_requested_at`, DTO `balloonCheckRequired`.
- Cờ bật cho Panel có bóng thoại khi tải ảnh ở công đoạn sau Pencil (Ink/Color), khi Self-Rollback, hoặc khi có phiếu lớp Tranh (REV-03).
- Khi còn cờ, **nộp Lettering** và **duyệt Gate 2** bị 409.
- Gỡ cờ: `POST /api/chapters/{chapterId}/task-grid/pages/{pageId}/balloon-check/ack`, body `{ panelId? }`. Người được gỡ: Artist/Letterer giữ ô của trang, hoặc Producer.
- `ArtistDeskView` có nút "Đã kiểm tra". Plan ghi Letterer dùng chung bàn này.

### Việc cần đối chiếu cho TASK-9
- Plan ghi đã chặn nộp Lettering, nhưng mục "Nộp lại Gate 2 bị chặn khi còn cờ" của REV-03 chưa được đánh dấu xong. TASK-9.1 cần xác định công đoạn nào đang cho nộp khi còn cờ.
- Nếu chặn chính lần nộp của Colorist, cần bảo đảm có người kịp gỡ cờ và không tạo vòng chờ giữa Color và Lettering. Hỏi Kiên nếu phải đổi luồng.
- Letterer đã có quyền gỡ cờ theo plan. TASK-9.2 cần xác định màn nào Letterer thực sự dùng trước khi thêm nút.
- TASK-9.3 phải giữ việc duyệt trang là thao tác riêng và tuân thủ các điều kiện khoá nút ở trên.

## Quyền của Letterer (BR-31)
Artist có quyền vẽ và đặt chữ trên trang được giao. Letterer chỉ được đặt chữ trên trang được giao, sửa Layout hoặc tranh thì 403.

## Mở lại trang đã duyệt (Q27)
- Trước Gate 3: Editor, hoặc Producer dự phòng, được mở lại Panel lỗi kèm nhận xét. Sau Gate 3: Producer phải mở lại chương.
- Ảnh cuối của trang là ảnh ở lần duyệt Gate 2 gần nhất, không phải ảnh vừa tải lên.
