---
id: TASK-39
title: '[Writer] Chỉ Writer bật/tắt Quần chúng theo Q19'
status: Done
assignee: []
created_date: '2026-12-03T08:23:33Z'
updated_date: '2026-12-05T09:01:29Z'
labels:
  - writer
  - bible
  - rbac
dependencies: []
references:
  - panelforge-fe/src/shared/modals/StartProductionModal.tsx
  - TASK-16.4
priority: medium
type: bug
ordinal: 324000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 03/12: Writer bật/tắt Quần chúng (Crowd) vì sở hữu nguyên tác (giữ spec Q19; Master Spec khối "Chốt bổ sung 2026-12-03").

Code đang lệch: Producer bật/tắt được trong modal Bắt đầu sản xuất (`StartProductionModal.tsx`, `togglingCrowdId`), và theo audit workflow-2026-12 BE cho cả Writer, Producer, Editor. Khi Gate 1 bị chặn vì nhân vật chưa gắn Bible, modal của Producer chỉ nêu nhân vật nào cần Writer xử lý. Nguồn: note chung #35, TASK-16.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 BE chỉ cho Writer của series bật/tắt Quần chúng; Producer và Editor nhận 403
- [x] #2 Modal Bắt đầu sản xuất của Producer không còn nút bật/tắt, chỉ hiện nhân vật đang chặn và nhắc chuyển cho Writer
- [x] #3 Writer vẫn bật/tắt được ở màn kịch bản
- [x] #4 Test BE cho quyền theo vai
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 BE xong (8c23b7e1, merge a1b284f2): endpoint crowd chỉ cho Writer, `SetBibleEntryCrowdCommand` trả 403 với vai khác; test ở BibleControllerPermissionTests/SeriesRoleGateFilterTests. Còn AC #2: `StartProductionModal.tsx` vẫn hiện nút bật/tắt cho Producer, giờ bấm sẽ bị 403.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE `8c23b7e1`: chỉ Writer của Series bật/tắt Quần chúng (endpoint và handler trả 403 với vai khác), có test vai. FE `529935e6`: modal Bắt đầu sản xuất bỏ nút "Đánh dấu Quần chúng", mỗi nhân vật đang chặn hiện dòng "Writer gắn Bible hoặc đặt Quần chúng"; nút bật/tắt ở thẻ Bible và trong chi tiết mục chỉ hiện với Writer, vai khác chỉ thấy nhãn Quần chúng. Writer vẫn bật/tắt được như trước (SeriesBibleView test). Test: StartProductionModal, ProducerBibleLayout, BibleEntityDetailModal, SeriesBibleView.
<!-- SECTION:FINAL_SUMMARY:END -->
