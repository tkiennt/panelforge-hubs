---
id: TASK-10.1
title: '[Bản dịch] TRN-0. Chốt quyết định: 8 câu hỏi mục 13 + xung đột với BR-34'
status: Done
assignee: []
created_date: '2026-11-30T06:40:23Z'
updated_date: '2026-12-05T08:53:59Z'
labels:
  - translation
  - decision
dependencies: []
parent_task_id: TASK-10
priority: high
type: spike
ordinal: 266000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kien chốt trước khi code. Ghi kết quả vào docs/note/plans (plan module mới, vd 11_TRANSLATION_PLAN.md) và bảng Nhật ký quyết định của spec nếu là nghiệp vụ.

Đề xuất mặc định (giữ code hiện có, giao diện đơn giản):
- Rolling page-level: giữ BR-34 (chỉ dịch khi chương gốc đã duyệt); duyệt theo trang chỉ là bước trong ấn bản, không mở dịch từ Gate 2.
- Publish: Publisher, gate IsMonetizationConfigured (không thêm cờ is_pricing_configured).
- Người làm: giữ D10 (Letterer/Writer/Artist được giao); auto-translate theo người được giao, không theo role cố định.
- Dữ liệu: giữ lớp bản dịch Marten + IsSourceChanged; không tạo element_translations/source_text_hash.
- Quota: ký tự cho Azure/Libre, token cho Gemini; tháng lịch UTC+7; giảm limit giữ usage → Exhausted; thêm loại quota vào hệ Quotas của deploy-b2b.
- Submit: mọi bóng phải có chữ (như hiện tại). Approve: chặn khi còn IsSourceChanged hoặc tràn chữ chưa xác nhận.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 8 câu hỏi mục 13 có câu trả lời ghi trong plan module
- [x] #2 5 xung đột (page-level, ai publish, người làm, mô hình dữ liệu, stale) có quyết định
- [x] #3 Quyết định ghi vào TASK-10.1; plan module ở hub viết khi bắt đầu TRN-B (TASK-10.3)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Quyết định Kien chốt ngày 2026-11-30 (baseline cho TRN)

1. **Đơn vị quota**: Azure + LibreTranslate trừ quota KÝ TỰ (số ký tự đầu vào gửi dịch); Gemini trừ quota TOKEN (prompt + output). Không quy đổi token↔ký tự, không trừ cả hai cho một request. Execution log vẫn ghi cả ký tự và token nếu có. Libre tự host vẫn áp quota ký tự. Admin quản lý 2 hạn mức độc lập.
2. **Chu kỳ**: tháng lịch, reset 00:00 ngày 01 theo Asia/Ho_Chi_Minh, lưu timestamp UTC, theo từng Studio. Không theo ngày mua gói/tạo Workspace. Quota mặc định Admin đặt chỉ áp cho Workspace mới; đổi mặc định không đổi hạn mức đã cấp.
3. **Giảm quota dưới usage**: giữ usage, Remaining = 0 (không âm), trạng thái Exhausted, chặn request dịch mới; tăng lại vượt usage thì dùng tiếp. Request đang chạy xử lý theo reservation/settlement.
4. **Chạy dịch tự động: chỉ LETTERER.** Bỏ quyền Writer/Producer trên endpoint auto-translate. Producer chỉ dùng Test Providers (câu mẫu giới hạn). Admin: provider + quota. Editor: duyệt trang. Publisher: giá + phát hành.
5. **Submit Page**: mọi element phải có TranslationDisposition hợp lệ: Translated (phải có chữ dịch), KeepOriginal (có lý do), NotApplicable (có lý do). Không còn element Pending, không lỗi mapping elementId.
6. **Chặn duyệt**: IsStale, chữ bị cắt khỏi khung, chữ chồng lấn khó đọc → chặn cả Submit và Approve. Gần giới hạn nhưng đọc đủ, provider fallback, human edited → chỉ cảnh báo. Kịch bản gốc đổi → bản dịch liên quan thành Stale, trang Approved không giữ Approved.
7. **Publish**: Publisher cấu hình giá + tiền tệ + số trang xem thử theo từng ngôn ngữ và là người phát hành. is_pricing_configured do Backend suy ra từ cấu hình thương mại hợp lệ, không phải checkbox. Producer chỉ Approve + bàn giao (HandOff) Edition.
8. **Kiến trúc quota**: mở rộng Resource Governance hiện có (AI token, ký tự dịch, storage, request/RPM); thêm meter Character/Token nếu thiếu + Translation Usage Ledger theo provider/Workspace/chu kỳ. Có thể có bảng con cho dịch nhưng không thêm hệ cấp quota thứ hai.
9. **Duyệt**: Editor duyệt TỪNG TRANG (Approved/ReworkRequired), Producer duyệt cả Edition khi 100% trang Approved và chương gốc ChapterApproved. Rolling: trang đã xong là nộp/duyệt được, không chờ cả chương.

## Hệ quả với code hiện tại
- Quyết định 9 (rolling) **thay luật BR-34 hiện tại**: `EditionWorkGuard` đang bắt chương gốc ChapterApproved mới được dịch → đổi thành trang đã qua Gate 2 bản gốc là dịch được; điều kiện ChapterApproved chuyển sang lúc Producer Approve Edition. Cần cập nhật spec BR-34 + Nhật ký quyết định.
- Quyết định 4 **thay D10**: người được giao ấn bản hiện có thể là Letterer/Writer/Artist; nay chỉ Letterer chạy dịch tự động. Cần chốt khi làm TRN-D: người được giao (AssigneeUserId) có bắt buộc là Letterer không.
- Quyết định 6: cơ chế OverflowAckReason hiện cho xác nhận bỏ qua tràn chữ → tràn chữ cứng không còn được xác nhận bỏ qua.
- Quyết định 7: ChapterEdition hiện chỉ có PriceVnd (VNĐ), chưa có currency → TRN-19.

Chốt thêm 2026-11-30: (10) Tiền tệ chỉ VNĐ, không thêm Currency. (11) Người được giao ấn bản bắt buộc là Letterer (thay D10 cho ấn bản dịch).

Chốt thêm 2026-11-30 22:1x (Kiên): (12) Letterer sửa bóng dịch của trang đã duyệt / ấn bản EditorApproved: được phép, trang mất Approved, ấn bản về chờ duyệt; khi Letterer thực hiện thao tác sửa thì gửi thông báo cho cả Producer và Editor của series. (13) Producer tạo (mở) ấn bản ngôn ngữ mới: mặc định mọi trang đều xem được, tranh và bố cục khoá, chỉ mở sửa phần thoại và bóng thoại để dịch — nên trang không gắn việc vẫn dịch được, không chặn theo Gate 2 từng trang. (14) Được mở ấn bản dịch khi chương ngôn ngữ gốc chưa phát hành, miễn là bước hội hoạ (các công đoạn vẽ) đã xong và được Editor duyệt. Producer vẫn chỉ duyệt cả ấn bản khi 100% trang Approved và chương gốc ChapterApproved (giữ quyết định 9).

(15) Kiên 30/11: phần dịch do Producer phân công — Producer mở ấn bản kèm người làm (Letterer của series) và đổi người làm; chỉ người đang được giao mới ghi/nộp/rút trang dịch. Đưa vào trn-e-fix3 mục 4.

(16) Kiên 01/12 (plan 12 SFX Q7): dịch máy (LibreTranslate/Azure/Gemini) và AI đều tạo gợi ý AiSuggestion, người dịch chấp nhận mới ghi vào bóng dịch (gộp TASK-10.7). (17) Q8: mỗi ngôn ngữ có vị trí, góc, kiểu chữ riêng cho bóng dịch — sửa BR-34(2) của đặc tả V2.6 theo code, ghi vào Nhật ký quyết định.

01/12: QĐ bổ sung (Kiên): Admin nền tảng không mở ấn bản, không đổi người dịch, không tác động nội dung bản dịch — Admin chỉ là bên bán dịch vụ cho Producer/Studio.

01/12 Kiên chốt lại (sau review logic dịch/SFX, .agy-out/review-translation-sfx.md): (a) đã vào sản xuất thì Writer không sửa được thoại; (b) bản dịch làm độc lập với bản gốc: có chữ gốc thì bản dịch dùng làm mặc định và sửa vị trí được, gốc chưa làm thoại thì bản dịch bắt đầu được sau khi Pencil được duyệt (thay QĐ 14 cũ: đợi mọi công đoạn vẽ). Code trên trungkien, không push: BE 8332557d (bỏ EditionSourceInvalidation ở thêm/xoá/sửa bóng gốc và sửa kịch bản; bỏ chặn nộp Stale; mở ấn bản khi công đoạn Artist đầu tiên đã duyệt mọi trang; 210/210 test liên quan), FE fd7eee02 (bỏ chặn nộp 'stale', nút Mở ấn bản bật khi chương InProduction, reset khoá 403 khi đổi trang). Giữ nguyên: ReopenChapter vẫn đánh dấu ấn bản cần soát; chỉp 'câu gốc đã đổi' chỉ để thông tin. Chưa làm: phần B theo trang (page.canEdit) nằm trên nhánh trungkien-edition-pages, chưa có trên trungkien.

Quyết định 2026-12-02 · Mở bản dịch theo từng trang (thay mốc cũ đợi Pencil toàn chương trong TASK-10.1). Producer có thể tạo/mở ấn bản ngôn ngữ và phân công Letterer từ đầu. Trang chỉ mở quyền làm bản dịch sau khi Pencil của chính trang đã hoàn tất, được Editor duyệt và trang đã có Letter Original. Letterer có thể lấy bóng thoại Original làm nền trong lớp bản dịch hoặc tạo bóng thoại riêng cho ngôn ngữ dịch; thay đổi bản dịch không sửa bóng Original. Chưa xác định ngưỡng 'đã có Letter Original' là có bản nháp hay Letterer Original đã nộp trang.

Chốt bổ sung 2026-12-02 · Ngưỡng mở quyền dịch từng trang: Pencil của chính trang đã được Editor duyệt VÀ Letterer Original đã nộp trang. Không đợi Editor thực hiện Duyệt trang Original. Ghi chú này giải quyết mục còn mở về ngưỡng 'đã có Letter Original': có bản nháp Letter chưa đủ. Producer vẫn được tạo ấn bản và phân công từ đầu; người dịch có thể dùng bóng Original làm nền hoặc tạo bóng riêng trong lớp bản dịch.
<!-- SECTION:NOTES:END -->
