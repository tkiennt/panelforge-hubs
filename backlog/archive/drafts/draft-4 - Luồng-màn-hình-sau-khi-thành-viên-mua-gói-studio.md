---
id: DRAFT-4
title: Luồng màn hình sau khi thành viên mua gói studio
status: Draft
assignee: []
created_date: '2026-12-03T08:00:23Z'
labels:
  - studio
  - billing
dependencies: []
references:
  - panelforge-fe/src/shared/views/WorkspaceListView.tsx
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người đã được thêm vào dự án của studio khác có thể mua gói để mở studio riêng. Hiện chỉ có hộp xác nhận rồi chuyển sang `/catalog/pricing` (`WorkspaceListView.tsx`), sau khi mua không có bước tiếp (tạo studio, quay lại danh sách studio, giữ quyền ở studio cũ). Nguồn: note chung #8. Cần chốt luồng mong muốn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ghi luồng sau khi mua: người dùng được đưa tới đâu và làm gì tiếp
- [ ] #2 Mua xong người dùng tạo được studio riêng mà không mất quyền ở studio đang tham gia
- [ ] #3 Huỷ hoặc thanh toán lỗi thì quay lại đúng màn trước đó với thông báo rõ
<!-- AC:END -->
