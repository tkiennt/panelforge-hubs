---
id: TASK-22.8
title: >-
  [Phân công] ASG-G1UX. Modal Gate 1: nói rõ vì sao nút tắt, sửa chữ hai ô kế
  hoạch
status: In Progress
assignee: []
created_date: '2026-12-09T07:58:59Z'
updated_date: '2026-12-09T07:59:58Z'
labels:
  - fe
  - producer
  - gate1
dependencies: []
modified_files:
  - panelforge-fe/src/shared/modals/Gate1SplitPlanner.tsx
  - panelforge-fe/src/shared/modals/StartProductionModal.tsx
  - panelforge-fe/src/shared/modals/StartProductionModal.test.tsx
  - panelforge-fe/src/locales/vi/production.json
  - panelforge-fe/src/locales/en/production.json
parent_task_id: TASK-22
priority: medium
type: bug
ordinal: 445000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên báo 2026-12-09 (ảnh Chương 1, 1 trang): cảnh báo vàng ghi "Vẫn bắt đầu được" nhưng nút Bắt đầu sản xuất tắt; mô tả hai ô "Chỉ giao công đoạn đầu" và "Lưu cách chia mặc định" lặp ý và hứa tự giao kể cả khi Studio tắt tự giao công đoạn kế tiếp.

Rà soát: xem trước và cảnh báo phản ánh đúng lựa chọn (trong ảnh chưa ai được chọn, chip Chloe chưa bật). Letter cho phép Artist theo A6 nên "Chloe · Hoạ sĩ" đúng. BE (StartChapterProductionCommand) chỉ tạo lô công đoạn Artist đầu khi FirstStageOnly, vẫn lưu cả kế hoạch; TaskGridAutomation chỉ tự giao theo kế hoạch khi WorkspaceAutomationSettings.AutoNextStage bật, nếu không GetAutoAssignPlan dùng kế hoạch làm gợi ý. Series.DefaultSplitMode được lưu và modal mở lại theo nó.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Công đoạn Artist đầu chưa có người thì hiện cảnh báo đỏ nêu tên công đoạn và cảnh báo vàng không còn ghi vẫn bắt đầu được
- [x] #2 Mô tả Chỉ giao công đoạn đầu nêu tên công đoạn và nói đúng điều kiện tự giao
- [x] #3 Ô lưu cách chia mặc định có mô tả riêng, không lặp ý ô kia
- [x] #4 Test modal xanh, typecheck xanh, namespace production khớp vi/en
- [ ] #5 Đã merge local vào trungkien
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Commit 40295870 trên nhánh FE feature/gate1-fe (tách từ trungkien 22a66dca). Chưa merge: bản chính panelforge-fe đang dở một lần pull origin/trungkien (MERGE_HEAD 207a4b9b, từ 14:41) của phiên khác. Merge sau khi merge kia xong: git -C panelforge-fe merge --no-ff refs/heads/feature/gate1-fe. Test: StartProductionModal.test.tsx 15/15 và gate1SplitPlan.test.ts xanh; typecheck xanh; i18n:check còn 25 lỗi có sẵn ở file Writer/Bible, không thuộc task. Chưa chạy thử trên trình duyệt vì pane đang đăng nhập Admin của người khác.
<!-- SECTION:NOTES:END -->
