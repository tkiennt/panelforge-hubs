---
id: TASK-27
title: '[Writer] Dán kịch bản vào chương mới không đẩy nội dung sang trang 2'
status: Done
assignee: []
created_date: '2026-12-03T07:59:29Z'
updated_date: '2026-12-05T09:01:03Z'
labels:
  - writer
  - fe
dependencies: []
references:
  - >-
    panelforge-fe/src/roles/writer/components/script/flow/ScreenplayFlowEditor.tsx
  - note/KICH_BAN_MAU.txt
priority: high
type: bug
ordinal: 315000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chương mới luôn có sẵn Trang 1 / Panel 1 rỗng. Writer dán kịch bản plain text (nhập kiểu nối thêm hoặc chèn) thì nội dung bắt đầu từ trang 2, để lại trang 1 trống, buộc Writer phải xoá tay. Nguồn: note chung mục #17 (2026-12-03). Hiện trạng: nhập kiểu "append"/"insert" ở `ScreenplayFlowEditor.tsx` không thay khối mặc định rỗng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chương chỉ có Trang 1/Panel 1 rỗng: dán kịch bản (nối thêm hoặc chèn) thì nội dung bắt đầu ở trang 1, không còn trang trống phía trước
- [ ] #2 Chương đã có nội dung: nối thêm và chèn vẫn giữ nguyên nội dung cũ như hiện tại
- [ ] #3 Có test cho chương rỗng và chương đã có nội dung
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12: merged vào FE trungkien (applyImportToDoc lấp Page 1/Panel 1 mặc định; follow-up e56746bc giữ [] khác null ở panelCastUpdate).
<!-- SECTION:NOTES:END -->
