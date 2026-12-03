---
id: TASK-16.10
title: Tăng cường kiểm tra quyền và phạm vi tài nguyên
status: In Progress
assignee: []
created_date: '2026-12-01T05:51:21Z'
updated_date: '2026-12-03T09:55:45Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 101000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-0.1/0.2/0.4/0.5 và phần SEC của 9.1. Triển khai theo từng luồng phòng thủ; quyền Publisher đợi BC-11, các kiểm tra phạm vi khác có thể làm trước. IMP-0.3 thuộc TASK-10.5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Quyền theo vai và tài nguyên được xác thực ở server; thao tác sai phạm vi bị từ chối; có test kiểm tra policy và không phát sinh ghi dữ liệu.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code, cả 4 mục chưa làm. IMP-0.1: `WorkspaceAuthorizationService.cs:186` vẫn cho Owner/Producer qua mọi danh sách vai. IMP-0.2: `AddBibleEntryRevisionCommand.cs:365-377` không kiểm series và Frozen của ChapterId. IMP-0.4: `RequireWorkspaceRoleAttribute.cs:175-188` cho mọi Publisher hệ thống, chưa kiểm phạm vi Studio (BC-11 đã chốt, hết chờ). IMP-0.5: `UploadArtworkCommand.cs:101-108` còn fallback lấy stage bất kỳ.

03/12 đã làm (BE trungkien, merge a1b284f2): IMP-0.1 `8c23b7e1`: Owner/Producer chỉ được miễn kiểm vai khi endpoint có liệt kê Producer, các trường hợp khác phải có vai Series; duyệt bản dịch thêm Producer (dự phòng §5.1/D5); handler Create/AddRevision/Confirm/SubmitConcept/SetCrowd kiểm lại vai. IMP-0.2 `fb407482`: supersede vào chương khác series hoặc chương không tồn tại → 404, script Frozen → 409, không ghi dữ liệu. IMP-0.5 `33ccc4ac`: Series chưa có pipeline → 409, bỏ việc mượn stage. Test: SeriesRoleGateFilterTests, BibleHandlerRoleAndChapterGuardTests, ArtworkUploadTests.

Còn lại: IMP-0.4. Publisher đang dùng là `SystemRole.Publisher` toàn nền tảng (Q12); liên kết Studio duy nhất là `WorkspaceRole.Publisher` đã [Obsolete]. Theo BC-11 cần làm mô hình cấp quyền Studio→Publisher rồi mới giới hạn được, kèm test 403 cho Publisher ngoài Studio. Nợ phụ: auth service trong handler Bible là tham số tuỳ chọn (DI luôn truyền); route chỉ có workspaceId vẫn để Owner qua toàn bộ. FE cần ẩn các thao tác Producer nay bị 403 (Crowd, soạn Bible, bình luận concept).

03/12 FE `529935e6`: ẩn các thao tác Producer nay bị 403 — tạo mục/biến thể Bible trong ProducerBibleLayout, thay thế bản khoá, bật/tắt Quần chúng, viết/trả lời nhận xét concept và "yêu cầu sửa thông tin" (Producer chỉ xem nhận xét). Còn IMP-0.4 như ghi chú trên.
<!-- SECTION:NOTES:END -->
