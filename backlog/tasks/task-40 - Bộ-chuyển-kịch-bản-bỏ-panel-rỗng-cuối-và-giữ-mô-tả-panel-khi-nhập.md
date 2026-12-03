---
id: TASK-40
title: 'Bộ chuyển kịch bản: bỏ panel rỗng cuối và giữ mô tả panel khi nhập'
status: In Progress
assignee: []
created_date: '2026-12-03T12:43:03Z'
labels:
  - writer
  - fe
dependencies: []
references:
  - >-
    panelforge-fe/src/roles/writer/components/script/flow/converter/scriptConverterAdapter.ts
priority: medium
type: bug
ordinal: 325000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhập kịch bản plain text sinh thêm một panel rỗng ở cuối và làm mất phần mô tả gõ sau số panel (chỉ giữ góc máy). Kiên chốt 03/12 tạo task riêng. Bản sửa: FE 39e5785f (nhánh feature/converter-fix-fe, 37 test pass, Claude đã review), chờ merge vào trungkien.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kịch bản kết thúc bằng lời thoại không sinh panel rỗng ở cuối
- [ ] #2 Mô tả sau số panel (vd "Cận cảnh Minh") giữ thành góc máy + mô tả, mô tả tự do giữ nguyên chữ
- [ ] #3 Có test cho hai trường hợp trên
<!-- AC:END -->
