---
id: TASK-16.10
title: '[Audit] Tăng cường kiểm tra quyền và phạm vi tài nguyên'
status: Done
assignee: []
created_date: '2026-12-01T05:51:21Z'
updated_date: '2026-12-05T08:58:17Z'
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
- [x] #1 Quyền theo vai và tài nguyên được xác thực ở server; thao tác sai phạm vi bị từ chối; có test kiểm tra policy và không phát sinh ghi dữ liệu.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code, cả 4 mục chưa làm. IMP-0.1: `WorkspaceAuthorizationService.cs:186` vẫn cho Owner/Producer qua mọi danh sách vai. IMP-0.2: `AddBibleEntryRevisionCommand.cs:365-377` không kiểm series và Frozen của ChapterId. IMP-0.4: `RequireWorkspaceRoleAttribute.cs:175-188` cho mọi Publisher hệ thống, chưa kiểm phạm vi Studio (BC-11 đã chốt, hết chờ). IMP-0.5: `UploadArtworkCommand.cs:101-108` còn fallback lấy stage bất kỳ.

03/12 đã làm (BE trungkien, merge a1b284f2): IMP-0.1 `8c23b7e1`: Owner/Producer chỉ được miễn kiểm vai khi endpoint có liệt kê Producer, các trường hợp khác phải có vai Series; duyệt bản dịch thêm Producer (dự phòng §5.1/D5); handler Create/AddRevision/Confirm/SubmitConcept/SetCrowd kiểm lại vai. IMP-0.2 `fb407482`: supersede vào chương khác series hoặc chương không tồn tại → 404, script Frozen → 409, không ghi dữ liệu. IMP-0.5 `33ccc4ac`: Series chưa có pipeline → 409, bỏ việc mượn stage. Test: SeriesRoleGateFilterTests, BibleHandlerRoleAndChapterGuardTests, ArtworkUploadTests.

Còn lại: IMP-0.4. Publisher đang dùng là `SystemRole.Publisher` toàn nền tảng (Q12); liên kết Studio duy nhất là `WorkspaceRole.Publisher` đã [Obsolete]. Theo BC-11 cần làm mô hình cấp quyền Studio→Publisher rồi mới giới hạn được, kèm test 403 cho Publisher ngoài Studio. Nợ phụ: auth service trong handler Bible là tham số tuỳ chọn (DI luôn truyền); route chỉ có workspaceId vẫn để Owner qua toàn bộ. FE cần ẩn các thao tác Producer nay bị 403 (Crowd, soạn Bible, bình luận concept).

03/12 FE `529935e6`: ẩn các thao tác Producer nay bị 403 — tạo mục/biến thể Bible trong ProducerBibleLayout, thay thế bản khoá, bật/tắt Quần chúng, viết/trả lời nhận xét concept và "yêu cầu sửa thông tin" (Producer chỉ xem nhận xét). Còn IMP-0.4 như ghi chú trên.

03/12 IMP-0.4 xong. User chốt: Producer/Owner cấp hoặc thu hồi Publisher (SystemRole.Publisher) cho Studio, cho phép nhiều tài khoản Publisher (sửa Q12), migration cấp sẵn mọi Publisher hiện có trên mọi Studio hiện có; Studio mới tự cấp. BE `7ee1fb4f`: bảng `studio_publisher_grants` (thu hồi giữ dòng, cấp lại tạo dòng mới), migration `20261203190000_AddStudioPublisherGrants` (bỏ index `ux_users_single_active_publisher`, backfill), API `GET/POST/DELETE /api/workspaces/{id}/publishers[/{publisherUserId}]` (Producer/Owner, audit GRANT_PUBLISHER/REVOKE_PUBLISHER). RequireWorkspaceRole + filter mới `[RequirePublisherGrant]` trả 403 cho Publisher chưa được cấp (phát hành/lên lịch ấn bản, monetization, thanh toán Studio, chi tiết series). Danh sách Publisher Portal, doanh thu, timeseries lọc theo Studio đã cấp (Admin không lọc; doanh thu nền tảng không gắn Studio ẩn với Publisher). Đọc miễn phí chương trả phí và thông báo bàn giao theo quyền cấp. Bỏ guard một Publisher ở 4 lệnh Admin. FE `1bd0e5f3`: tab Phát hành trong Cài đặt Studio để cấp/thu hồi. Test: StudioPublisherGrantTests, RequireWorkspaceRoleFilterTests (SEC-04), PaidChapterAccessTests, AdminUserCommandTests; 160/162 test liên quan pass, 1 test Postgres integration lỗi do sai mật khẩu DB cục bộ (môi trường). Chưa chạy migration trên DB. Nằm ngoài phạm vi: PlatformPaymentsController (tài khoản ngân hàng nền tảng) vẫn mọi Publisher; WalletController/GetLandingContext chưa xét.
<!-- SECTION:NOTES:END -->
