---
id: TASK-40
title: '[Writer] Bộ chuyển kịch bản: bỏ panel rỗng cuối, giữ mô tả panel khi nhập'
status: Done
assignee: []
created_date: '2026-12-03T12:43:03Z'
updated_date: '2026-12-05T09:01:31Z'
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
- [x] #1 Kịch bản kết thúc bằng lời thoại không sinh panel rỗng ở cuối
- [x] #2 Mô tả sau số panel (vd "Cận cảnh Minh") giữ thành góc máy + mô tả, mô tả tự do giữ nguyên chữ
- [x] #3 Có test cho hai trường hợp trên
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien ba02edb6 (merge of 39e5785f): no trailing empty panel; text after the panel number is split into a camera angle and a description, and free text is kept whole. Converter tests 37/37 pass, typecheck passes.
<!-- SECTION:FINAL_SUMMARY:END -->
