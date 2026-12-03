---
id: TASK-16.13
title: Củng cố cổng duyệt và gửi yêu cầu sửa có vùng đánh dấu
status: In Progress
assignee: []
created_date: '2026-12-01T05:51:28Z'
updated_date: '2026-12-03T13:13:57Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.5
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 104000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-2.1/3.2/8.5/8.7. IMP-3.3 tùy chọn trong phạm vi cần cho 8.5 và là tiền đề hợp đồng dữ liệu. TASK-12 tiếp tục sở hữu giao diện Editor đang nghiệm thu; TASK-10.9 sở hữu duyệt bản dịch E12.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Hàng chờ Pencil và quyền duyệt theo BC-02; xử lý sửa Original theo BC-03; vùng đánh dấu đi cùng yêu cầu sửa và hiển thị khi mở lại.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-2.1 xong (TaskGridController cho Editor và Producer duyệt/trả sửa/mở lại; một cổng Duyệt trang, 6b55acaf, 67d5fe88). IMP-3.2 làm dở: Letterer bị chặn trên trang đã duyệt tới khi mở lại (đúng BC-03), nhưng Producer sửa trang đã duyệt không bị chặn hay hạ duyệt (`WorkScopeGuard.cs`). IMP-8.5 chưa làm: yêu cầu sửa ấn bản chỉ gửi comment (`ReviewView.tsx:528-531`). IMP-8.7 làm dở: hàng chờ gắn nhãn 'Layout', chưa có loại 'Pencil', `scrollReviewUtils.ts:130` còn regex. BC-02/03 đã chốt (TASK-16.5 Done).

03/12 IMP-3.2 xong (BE, merge vào trungkien 4baf9d18; commit e5bdae71). Theo BC-03 chọn hướng chặn, không hạ duyệt: `WorkScopeGuard.DenyAsync` trả (message, code); vai trò ngoài sản xuất (Producer, Editor, Writer) bị 409 CONFLICT với lời nhắn "mở lại trang" khi mọi ô cấp Trang chưa huỷ đều Approved; mở lại một ô thì hết chặn. Artist/Letterer giữ luật ô lưới (403). 16 handler canvas/panel/khung mẫu/Copilot dùng chung guard; tải artwork lên ô (trang × công đoạn) đã duyệt cũng 409, giống khôi phục bản cũ. Writer gắn dòng kịch bản/scene vào panel trên trang đã duyệt cũng bị 409. Không migration. Test: `WorkScopeGuard_ApprovedPage_BlocksProducerUntilReopen` mới, sửa `Upload_OnGridChapter_FollowsTheCellHolder` (403 → 409); 219/219 test liên quan pass. Chưa làm: FE hiển thị lỗi 409 này (trước luôn là 403); duyệt đề xuất AI Lettering không đi qua guard. Còn lại của task: IMP-8.5, IMP-8.7.

03/12 IMP-8.7 xong (FE, merge vào trungkien 1b797a14; commit 367e3c69). Loại hàng chờ 'Layout' đổi thành 'Pencil': ô thuộc công đoạn Artist đầu tiên của pipeline (theo allowedRole + stageOrder) là Pencil, mọi công đoạn sau (kể cả Color có cổng) là Page; không có pipeline thì Page. Trước đây mọi ô tới cổng đầu tiên bị gắn 'Bố cục', nên với pipeline mặc định (cổng Color, Letter) ô Color bị gắn nhầm. `pickPencilStage` (duyệt cuộn) dùng cùng luật, bỏ regex `scrollReviewUtils.ts`. Đổi theo: bộ lọc, chip, tổng quan series, `countsByKind.layout` → `pencil`, nhãn vi/en. Mục Pencil vẫn mở màn E11 như duyệt trang. Typecheck, i18n:check pass; test editor liên quan pass. Lưu ý: pipeline mặc định Pencil không có cổng (nộp là duyệt) nên hàng chờ chỉ có mục Pencil khi series bật cổng cho công đoạn vẽ đầu tiên; hai dòng BC-02 trong TASK-16.5 còn mâu thuẫn về quyền Producer duyệt Pencil. Còn lại của task: IMP-8.5.

03/12 IMP-8.5 xong (merge vào trungkien: BE 3feff0f4, FE 3bf8916d). Yêu cầu sửa ấn bản theo từng bóng thoại: bảng `edition_balloon_change_requests` (append-only, đóng khi nộp lại trang dịch; migration 20261203200000_AddEditionBalloonChangeRequests). ReviewEdition/ReviewPageTranslation nhận danh sách bóng (≥1 bóng, mỗi bóng một comment, được chọn cả bóng gốc, comment chung tuỳ chọn); GetTranslationWorkspace trả BalloonRequests để Letterer thấy bóng cần sửa. ApproveEdition bỏ điều kiện ChapterApproved (Kiên chốt 03/12). FE: form chọn bóng `TranslationBalloonFixForm`, nút "Chọn bóng cần sửa" ở bàn dịch dẫn sang màn duyệt bản dịch, danh sách ô dịch của Letterer hiện yêu cầu theo bóng. Ba test PageTranslationReview cũ mong 200 khi Producer sửa bóng gốc trên trang đã duyệt, nay đổi thành 409 theo BC-03 (d53b64a1, merge 573ab4e6). Test BE liên quan 177/177 pass; FE typecheck, i18n:check pass. Hai test FE letterer (LettererStudioOverview, LettererLocTab) đã lỗi sẵn trên trungkien, không do thay đổi này. Chưa push. Còn mở trước khi đóng task: FE chưa hiện riêng lỗi 409 "mở lại trang"; duyệt đề xuất AI Lettering chưa qua guard; cần xác nhận phần "vùng đánh dấu hiển thị khi mở lại" của AC #1 cho trang Original.
<!-- SECTION:NOTES:END -->
