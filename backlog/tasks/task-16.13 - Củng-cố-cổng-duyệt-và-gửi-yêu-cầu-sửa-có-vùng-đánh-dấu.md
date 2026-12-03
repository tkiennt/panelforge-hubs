---
id: TASK-16.13
title: Củng cố cổng duyệt và gửi yêu cầu sửa có vùng đánh dấu
status: In Progress
assignee: []
created_date: '2026-12-01T05:51:28Z'
updated_date: '2026-12-03T11:41:42Z'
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
<!-- SECTION:NOTES:END -->
