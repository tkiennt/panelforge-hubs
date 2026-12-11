---
id: TASK-86
title: >-
  [Admin/Producer] Bỏ luồng yêu cầu tăng hạn mức (dọn code chết FE, chặn
  endpoint BE)
status: To Do
assignee: []
created_date: '2026-12-11T08:20:55Z'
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
- [ ] #1 Không còn code FE nào gọi gửi, duyệt hay từ chối yêu cầu tăng hạn mức
- [ ] #2 ResourcesView.test.tsx xanh theo UI hiện tại
- [ ] #3 BE không nhận yêu cầu tăng hạn mức mới (trả 404 hoặc 410)
- [ ] #4 typecheck và i18n:check xanh
<!-- AC:END -->
