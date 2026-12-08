---
id: TASK-16.5
title: '[Audit] Xác nhận các cổng duyệt và chỉnh sửa Original'
status: Done
assignee: []
created_date: '2026-12-01T05:51:08Z'
updated_date: '2026-12-05T08:57:54Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: spike
ordinal: 96000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-02, BC-03, BC-12. Cần chốt Letter Review có thuộc Original Edition Review, quyền duyệt của Producer, cách xử lý sửa Original đã duyệt, Final stage và monochrome.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi quyết định cho Editor/Producer và hành vi sau khi nội dung đã duyệt thay đổi.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-03: Letterer được giao có thể sửa Original đã duyệt qua luồng mở lại trang. Khi lưu thay đổi, đưa phiên bản mới về luồng duyệt, báo Editor và Producer, giữ snapshot đã bàn giao/phát hành cho đến khi phiên bản mới được duyệt và phát hành. BC-02 và BC-12 còn mở, người dùng yêu cầu giải thích thêm.

Chốt bổ sung 2026-12-02 · BC-02: chỉ mở công việc Letter của một trang sau khi Pencil của chính trang đó được duyệt. Producer chỉ nghiệm thu cuối, không duyệt các bước Pencil hoặc Letter. Mốc mở ấn bản dịch còn chờ quyết định. Chưa xác nhận duyệt Letter có đồng thời là duyệt trang Original hay không. BC-12: stage Final và cờ monochrome riêng nằm ngoài phạm vi đợt này; giữ pipeline hiện hành.

Chốt bổ sung 2026-12-02 · BC-02: Editor nghiệm thu Letter đúng một lần trong cùng lượt nghiệm thu trang Original (kiểm tra tranh và chữ trên trang). Giao diện hiển thị hành động “Duyệt trang”; không có nút hoặc lượt “Duyệt Letter” riêng. Khi các trang đã được Editor duyệt, Producer thực hiện nghiệm thu cuối. Mốc mở ấn bản dịch vẫn chờ chốt riêng.

Quyết định 2026-12-02 · Mở bản dịch theo từng trang (thay mốc cũ đợi Pencil toàn chương trong TASK-10.1). Producer có thể tạo/mở ấn bản ngôn ngữ và phân công Letterer từ đầu. Trang chỉ mở quyền làm bản dịch sau khi Pencil của chính trang đã hoàn tất, được Editor duyệt và trang đã có Letter Original. Letterer có thể lấy bóng thoại Original làm nền trong lớp bản dịch hoặc tạo bóng thoại riêng cho ngôn ngữ dịch; thay đổi bản dịch không sửa bóng Original. Chưa xác định ngưỡng 'đã có Letter Original' là có bản nháp hay Letterer Original đã nộp trang.

Chốt bổ sung 2026-12-02 · Ngưỡng mở quyền dịch từng trang: Pencil của chính trang đã được Editor duyệt VÀ Letterer Original đã nộp trang. Không đợi Editor thực hiện Duyệt trang Original. Ghi chú này giải quyết mục còn mở về ngưỡng 'đã có Letter Original': có bản nháp Letter chưa đủ. Producer vẫn được tạo ấn bản và phân công từ đầu; người dịch có thể dùng bóng Original làm nền hoặc tạo bóng riêng trong lớp bản dịch.

Chốt lại 2026-12-02: giữ quyền Producer duyệt Pencil và duyệt trang Original (bao gồm Letter), thay phần ghi chú trước về Producer chỉ nghiệm thu cuối. Producer vẫn thực hiện nghiệm thu cuối. Giữ BR-06 khác người làm và nhãn “Duyệt trang”. Quyền mở dịch theo trang vẫn theo chốt trước: Editor duyệt Pencil và Letterer Original đã nộp trang; cần phân biệt lượt Pencil do Producer duyệt với điều kiện mở quyền dịch.

03/12 đối chiếu tài liệu: quyết định đã ghi trong khối chốt 2026-12-02 của Master Spec (dòng 70-76) và plan 11 dòng 6 (nguồn đổi chỉ cảnh báo, BC-01). Có thể đóng khi Kiên xác nhận.

03/12 khi đóng: BC-03 chưa có trong khối chốt 2026-12-02 của Master Spec (Q27 chỉ nói Editor mở lại trang trước Gate 3), nên đã ghi BC-03 vào khối "Chốt bổ sung 2026-12-03".
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Các quyết định BC-02, BC-03 và BC-12 đã chốt và ghi vào Master Spec, khối 2026-12-02:
- BC-02: Producer được duyệt Pencil và duyệt trang Original. Duyệt trang nghiệm thu cả tranh và Letter trong một lượt. Producer vẫn nghiệm thu cuối.
- Quyền dịch mở theo từng trang, khi Editor đã duyệt Pencil và Letterer Original đã nộp trang.
- BC-03: sửa Original đã duyệt phải qua luồng mở lại trang.
- BC-12: phần Color được mở lại ngày 03/12 (TASK-36); stage Final vẫn nằm ngoài phạm vi.

Kiên đóng ngày 03/12; phần code ở TASK-16.13.
<!-- SECTION:FINAL_SUMMARY:END -->
