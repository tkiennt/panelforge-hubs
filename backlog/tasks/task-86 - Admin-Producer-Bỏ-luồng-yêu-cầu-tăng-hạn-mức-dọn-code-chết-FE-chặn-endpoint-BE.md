---
id: TASK-86
title: >-
  [Admin/Producer] Bỏ luồng yêu cầu tăng hạn mức (dọn code chết FE, chặn
  endpoint BE)
status: Done
assignee: []
created_date: '2026-12-11T08:20:55Z'
updated_date: '2026-12-16T07:43:23Z'
labels:
  - after-deploy
  - frontend
  - be
  - quota
dependencies: []
references:
  - TASK-67
priority: medium
type: chore
ordinal: 498000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ngày 2026-12-11 Kiên chốt bỏ luồng "Producer gửi yêu cầu tăng hạn mức, Admin duyệt". Ai muốn thêm hạn mức thì mua gói tài nguyên trả phí.

Hiện trạng trên trungkien `7b582c13`:
- Producer không còn chỗ nào mở được form. `StudioOverviewView.tsx` vẫn import `QuotaIncreaseRequestModal` và giữ state `quotaRequestOpen`, nhưng không render modal. `StudioGovernanceBar` có prop `onRequestQuotaIncrease` mà không ai truyền vào.
- Phía Admin, `ResourceRequestsPanel` và `ConfigureStudioModal` không được gắn ở màn nào (từ commit `5f07422e`).
- BE vẫn mở endpoint `POST /workspaces/{id}/quota-requests` và các lệnh duyệt, từ chối ở `/Admin/quota-requests`.
- 6 ca trong `ResourcesView.test.tsx` đỏ vì test cho UI đã bị gỡ.

Cần làm:
1. FE: xoá `QuotaIncreaseRequestModal`, `ResourceRequestsPanel`, state và import thừa, prop `onRequestQuotaIncrease`, các hàm request/approve/reject trong `quota.service.ts`, và key i18n không còn dùng.
2. Quyết `ConfigureStudioModal` (Admin chỉnh tay hạn mức Studio): gắn lại hay xoá. Hỏi Kiên.
3. Sửa `ResourcesView.test.tsx` theo UI hiện tại.
4. BE: gỡ hoặc chặn endpoint gửi yêu cầu, giữ dữ liệu cũ chỉ để đọc. Không tạo migration nếu chưa hỏi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Không còn code FE nào gọi gửi, duyệt hay từ chối yêu cầu tăng hạn mức
- [x] #2 ResourcesView.test.tsx xanh theo UI hiện tại
- [x] #3 BE không nhận yêu cầu tăng hạn mức mới (trả 404 hoặc 410)
- [x] #4 typecheck và i18n:check xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 (worktree panelforge-agent-task-86, chưa merge, chưa push):
- BE `feature/task-86-be` 56fb69f0: route POST /workspaces/{id}/quota-requests và /Admin/quota-requests đã bị gỡ khỏi controller từ df81472b (10/12) nên trả 404. Commit này xoá nốt handler Submit/Approve/Reject + body DTO + using thừa + test của handler. Giữ entity, bảng, query đọc (GetQuotaIncreaseRequests, PendingRequestCount) để đọc dữ liệu cũ. Không migration.
- FE `feature/task-86-fe` 7e9214f0: xoá QuotaIncreaseRequestModal, ResourceRequestsPanel, RequestStatusBadge, import/state thừa ở StudioOverviewView, prop onRequestQuotaIncrease, hàm request/approve/reject/getRequests/getWorkspaceRequests và DTO trong quota.service, 66 key i18n mỗi ngôn ngữ (workspace.quota.*, admin.resources.requests/requestStatus/tabs.requests, 2 key validation, 3 key errors.services.quota). Viết lại ResourcesView.test.tsx còn 4 ca theo UI hiện tại; cập nhật roles/admin/README.md.
- ConfigureStudioModal: KHÔNG gắn lại, KHÔNG xoá, vẫn chưa được màn nào dùng. Còn chờ Kiên quyết. 2 ca test của modal trong ResourcesView.test.tsx đã bỏ vì nút Cấu hình không còn trên bảng.
- Kiểm tra: dotnet build (0 lỗi); test BE QuotaGovernanceTests + StudioResourcePoolTests 38/39 (đỏ OnlyPlatformLedger_IncludesStudioPackageAndResourceSales, lỗi có sẵn về lọc PackageType ChapterUnlock, không liên quan); npm run typecheck xanh; npm run i18n:check xanh; vitest resources/* + AdminDetailPages 10/10. StudioOverviewView.test.tsx đỏ 2 ca y hệt trên trungkien 2c4f1c3d (có sẵn).
- Không trùng file với làn RDS s6..s11 (cả commit lẫn thay đổi chưa commit).

2026-12-16 Orchestrator: merged BE d08f5655 (56fb69f0), FE c1ab9957 (7e9214f0). ConfigureStudioModal still pending Kien's decision.

2026-12-16: Kien chose delete. FE 1b1b9115 removes ConfigureStudioModal, quotaService.updateResources, resources.configure.* and 3 unused validation keys, errors.services.quota.saveResourcesFailed. BE PUT /Admin/workspaces/{id}/resources kept. Also FE dc8af70c adds order code field to Admin user refund form (follow-up of TASK-85).

2026-12-16: BE 8fcd2064 removes UpdateWorkspaceResources command, request DTO and 6 tests. The PUT route was already unmapped in AdminController. Quota/StudioResourcePool/PageTranslationReview tests 76/77 (red OnlyPlatformLedger is pre-existing).
<!-- SECTION:NOTES:END -->
