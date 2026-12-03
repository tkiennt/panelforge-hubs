---
id: TASK-39
title: Chỉ Writer bật/tắt Quần chúng theo Q19
status: To Do
assignee: []
created_date: '2026-12-03T08:23:33Z'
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
- [ ] #1 BE chỉ cho Writer của series bật/tắt Quần chúng; Producer và Editor nhận 403
- [ ] #2 Modal Bắt đầu sản xuất của Producer không còn nút bật/tắt, chỉ hiện nhân vật đang chặn và nhắc chuyển cho Writer
- [ ] #3 Writer vẫn bật/tắt được ở màn kịch bản
- [ ] #4 Test BE cho quyền theo vai
<!-- AC:END -->
